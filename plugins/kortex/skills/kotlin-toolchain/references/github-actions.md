# GitHub Actions

Heapy maintains the following Apache-2.0 actions. Their action versions are independent of the Kotlin Toolchain
and plugin installer versions. Read the linked README and `action.yml` at the selected release for the full contract.

| Action | Release commit | Use it for |
|---|---|---|
| [`Heapy/setup-ktc-plugins`](https://github.com/Heapy/setup-ktc-plugins) [v1.0.1](https://github.com/Heapy/setup-ktc-plugins/releases/tag/v1.0.1) | `4893aa20ba97c212e9b9bdad99a3cac861b8c611` | Restore and verify locked source plugins with the project's checksum-pinned installer; cache native binaries and source archives |
| [`Heapy/setup-ktc`](https://github.com/Heapy/setup-ktc) [v1.1.2](https://github.com/Heapy/setup-ktc/releases/tag/v1.1.2) | `3ff82d156e51f2a9a5f6d64efe12c3edb7640127` | Install a checksum-verified CLI wrapper and cache toolchain downloads, dependencies, JDKs, and Kotlin/Native data |
| [`Heapy/update-ktc`](https://github.com/Heapy/update-ktc) [v1.0.2](https://github.com/Heapy/update-ktc/releases/tag/v1.0.2) | `c2758ca5e1ebcc855404211e63c2d826efaec5a0` | Update both wrappers, validate with build/check, and open or maintain an upgrade PR |
| [`Heapy/ktc-check`](https://github.com/Heapy/ktc-check) [v1.1.3](https://github.com/Heapy/ktc-check/releases/tag/v1.1.3) | `d6d2391888da727096f7c894ca22582cd5b934e0` | Build and test selected platforms, run plugin checks, summarize JUnit results, annotate failures, and upload reports even on failure |
| [`Heapy/ktc-publish`](https://github.com/Heapy/ktc-publish) [v1.0.2](https://github.com/Heapy/ktc-publish/releases/tag/v1.0.2) | `d68cc135a9a8eb581e3f585fcf0243d6e54c883c` | Run checks and prepare a Maven Central bundle or explicitly publish to a configured Maven repository |

## Setup and checks

Check out the project before setup. `version: auto` detects the committed wrapper pin; without wrappers, setup
[v1.1.2](https://github.com/Heapy/setup-ktc/releases/tag/v1.1.2) falls back to 0.15.0. Use an explicit version when
there is no project pin rather than relying on an action's fallback to track this skill.
The actions require Node.js 22+ and Bash, available on the supported GitHub-hosted Linux, macOS, and Windows runners.
Run setup before `ktc-check` or `ktc-publish`; use the same `working-directory` for each action in a nested project.

```yaml
name: Kotlin CI
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-24.04 # Select a host compatible with the project's targets.
    steps:
      - uses: actions/checkout@v7
      - uses: Heapy/setup-ktc@3ff82d156e51f2a9a5f6d64efe12c3edb7640127 # v1.1.2
        with:
          version: auto
      - uses: Heapy/ktc-check@d6d2391888da727096f7c894ca22582cd5b934e0 # v1.1.3
```

The examples pin Heapy actions to release commits. Let
Dependabot update them. `ktc-check` builds first by default and needs no `checks: write` permission. Set a unique
`artifact-name` when multiple matrix entries share the same OS, architecture, and job ID.

Since [ktc-check v1.1.1](https://github.com/Heapy/ktc-check/releases/tag/v1.1.1), `command-timeout-minutes`
configures each CLI command's timeout (default **20** minutes).
Increase it for long builds or tests; the workflow job's `timeout-minutes` independently limits the whole job
and does not override this action input.

### Platform selection

Read [Native platform support](native-platform-support.md) before selecting Native runners. It covers macOS 27 /
Xcode 27 host restrictions, Apple target deprecations, and Linux ARM64 compilation on x64 followed by execution
in a separate ARM64 job. An ARM64 runner or a successful setup action does not imply a supported K/N compiler host.

Since [ktc-check v1.1.0](https://github.com/Heapy/ktc-check/releases/tag/v1.1.0), the `platforms` input accepts comma-
or whitespace-separated target names. Select targets declared by your modules that can build and run on the runner;
cross-compiling an executable does not make that runner able to test it. For example, on a Linux x64 runner:

```yaml
- uses: Heapy/ktc-check@d6d2391888da727096f7c894ca22582cd5b934e0 # v1.1.3
  with:
    checks: tests
    platforms: linuxX64, jvm
    artifact-name: kotlin-reports-linuxX64-jvm
```

With `platforms` set, the action selects platforms for `kotlin build` and runs built-in tests through
`kotlin test --platform ...`. Kotlin Toolchain 0.15.0's `kotlin check` does not accept platform selection, so plugin
checks run separately with the selected modules and their normal platform behavior, without repeating built-in
tests. An empty `platforms` input preserves the existing build/check commands.

`modules`, `checks`, `skip`, and `build: false` still apply. Selecting only plugin checks does not run built-in
tests. Use `build: false` when an earlier step has already built the required executables. See the
[v1.1.3 target table](https://github.com/Heapy/ktc-check/blob/v1.1.3/README.md#platform-selection) for Kotlin Toolchain
0.15.0 target identifiers and deprecated targets; actual support also depends on product type and runner.

### Caching

Setup cache keys omit branch names so feature branches can reuse eligible default-branch caches. With
`cache-read-only: auto`, all PRs, including forks, restore only; push, scheduled, and manual runs may save.
GitHub enforces branch/repository access: fork PRs in the parent can restore eligible base caches, while pushes
inside a fork use the fork's own cache. Project build outputs are not cached. Use
`cache-key-suffix` to invalidate a namespace and never execute untrusted fork code under `pull_request_target`.

Since setup v1.1.0, Kotlin/Native data is cached by default in a separate namespace, alongside the toolchain caches.
The native path is `~/.konan`, or an existing `KONAN_DATA_DIR`; a custom path must be absolute and contain no line
breaks. Setup preserves that environment setting and existing contents. Native cache keys use the same OS,
architecture, toolchain, configuration, and `cache-key-suffix` boundaries, with the same `cache-read-only` policy.
No project-model detection is needed; if the native directory does not exist, there is no native cache to save.

Set `cache-konan: false` to disable only native caching, or `cache: false` to disable both toolchain and native
caching. The `konan-cache-hit` output reports whether the exact native cache key was restored and is empty when
native caching is disabled.

```yaml
- uses: Heapy/setup-ktc@3ff82d156e51f2a9a5f6d64efe12c3edb7640127 # v1.1.2
  with:
    cache-konan: false
```

## Restore locked source plugins

For projects using [ktc-plugins](ktc-plugins.md), run `setup-ktc-plugins` after checkout and before Toolchain loads
the project, including checks, publication, and wrapper-upgrade validation:

```yaml
- uses: actions/checkout@v7
- uses: Heapy/setup-ktc-plugins@4893aa20ba97c212e9b9bdad99a3cac861b8c611 # v1.0.1
- uses: Heapy/setup-ktc@3ff82d156e51f2a9a5f6d64efe12c3edb7640127 # v1.1.2
- uses: Heapy/ktc-check@d6d2391888da727096f7c894ca22582cd5b934e0 # v1.1.3
```

The action requires an existing installation with at least one plugin. Commit the release launchers `ktc-plugins`
and `ktc-plugins.bat`, `ktc-plugins.yaml`, `ktc-plugins.lock.yaml`, project configuration, and managed ignore files.
Use the same `working-directory` for all actions in a nested project. It uses the launcher's pinned installer;
it does not rewrite wrappers or advance plugin refs. Upgrade the installer separately with `wrapper update`.

Both `sync` and `verify` default to `true`: restore missing sources from the lock, then check contents, declarations,
and Git tracking/ignore state. Set `sync: false` for verification-only use with vendored sources; disabling both
only bootstraps the executable. Missing/stale lock entries, modified sources, and corrupt binaries fail the job.
Development launchers without release pins and `KTC_PLUGINS_BINARY` overrides are rejected.

Binary/archive caches live outside the checkout and include OS/architecture, launcher, manifest, and lock hashes
in their keys. `cache-read-only: auto` restores without saving on PRs; push, scheduled, and manual runs may save.
Use `cache: false` to disable caching or `cache-key-suffix` to invalidate it. Project source trees and locks are
not cached. The action exports `KTC_PLUGINS_BINARY_CACHE` and `KTC_PLUGINS_CACHE_DIR`; invoke the project launcher
in later steps. Outputs are `version`, `wrapper-path`, and `cache-hit`.

`token` defaults to the workflow token. Private plugin repositories generally require a GitHub App token or
fine-grained PAT with read access to those repositories. Disable caching if the workflow's cache readers should
not have access to private source archives. Use ordinary `pull_request` workflows for contributions, since the
action executes the checked-out launcher.

Use installer launchers 0.4.0 or later for plugins that declare `testedKtcVersions` and their lockfiles.

[v1.0.1](https://github.com/Heapy/setup-ktc-plugins/releases/tag/v1.0.1) tests installer **0.4.0** with a BCV v0.3.3 lockfile, including offline restore.
The action supports Linux x64/ARM64 (glibc), macOS ARM64, and Windows x64. It requires Node.js 22+, Bash, Git, and curl;
Windows launchers also use Windows PowerShell. The installer needs no JVM. Intel macOS, Windows ARM64, and
Alpine/musl are unsupported. These runner limits are narrower than those of the other Toolchain actions.

For verification scripts written as `.main.kts`, [Heapy/setup-main-kts](https://github.com/Heapy/setup-main-kts)
installs the separate Kotlin script runner (`kotlinr`) and caches its dependencies. It does not replace
`setup-ktc`: the Toolchain's `kotlin` CLI cannot run those scripts.

## Wrapper upgrades and publication

Run `update-ktc` on a trusted scheduled or manual workflow with `contents: write` and `pull-requests: write`.
It defaults to the latest stable toolchain and validates the changed wrappers before opening a PR.
The v1.0.2 fixture upgrades 0.14.1 to 0.15.0 and verifies that a second run produces no changes. Set
`create-pull-request: false` for a local-only update. PRs created with `GITHUB_TOKEN` do not trigger ordinary
downstream PR workflows; use an appropriately scoped GitHub App token if those checks must run automatically.

`ktc-publish` defaults to `mode: bundle`, `repository: mavenCentral`, and `check: true`. Actual publication requires
`mode: publish` and the project's [publishing configuration](publishing.md). Pass Central credentials through
`central-username`/`central-password` and PGP secrets through `signing-key`/`signing-passphrase`, using GitHub secrets.
The action preserves the project's Central `publishingMode`: `published: true` means the CLI publish command
succeeded, and a manual Central release may still be pending.

Use platform-appropriate test jobs followed by one publishing job to avoid duplicate Maven coordinates. macOS is
a practical publishing host for libraries with Apple targets, but not a guarantee that every target can be built
or tested there: verify cinterop dependencies, SDKs, and the selected toolchain's host support. See Kotlin's
[host requirements](https://kotlinlang.org/docs/multiplatform/multiplatform-publish-lib-setup.html#host-requirements)
for the underlying constraints; Gradle-specific instructions there do not configure Kotlin Toolchain.
The `ktc-publish` v1.0.2 fixtures cover JVM Maven Local publication and a signed Central bundle with Kotlin Toolchain 0.15.0.
