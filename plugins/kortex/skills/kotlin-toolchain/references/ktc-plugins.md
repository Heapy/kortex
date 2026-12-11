# Local Plugin Distribution and Catalog

[Heapy/ktc-plugins](https://github.com/Heapy/ktc-plugins) installs Kotlin Toolchain build plugins from GitHub as
local source modules. Each plugin below has its own repository, dependency pins, examples, and verification.
The catalog below lists the source releases for Kotlin Toolchain 0.15.0. Check each release's
`testedKtcVersions` before updating the project wrapper.

Toolchain still loads local `jvm/amper-plugin` modules. The installer downloads sources at an explicit Git ref,
records their resolved commit and hashes, registers the module in `project.yaml`, and optionally enables it in a
consumer module. It does not add support for Maven-published build plugins. See [plugin authoring](plugins.md)
for the Toolchain API itself.

## Install and Enable

Download both generated launchers, `ktc-plugins` and `ktc-plugins.bat`, from the
[0.4.0 release](https://github.com/Heapy/ktc-plugins/releases/tag/v0.4.0) into the consumer root, make the Unix
launcher executable, and commit them. They download the matching native executable and verify its pinned SHA-256
on every invocation. Repository checkout launchers are development templates without release pins; use the release
assets for consumers and CI. The native installer needs Git and curl, but no JVM; subsequent builds use the
consumer's Kotlin Toolchain wrapper. See the [local build instructions](https://github.com/Heapy/ktc-plugins#build-and-run-locally)
only when developing the installer (`KTC_PLUGINS_BINARY` bypasses release checksum verification).

For an existing JVM module named `library`:

```sh
./ktc-plugins add Heapy/ktc-bcv --tag v0.3.3 --enable-in library
./kotlin do apiDump -m library
./kotlin check apiCheck -m library
```

Review and commit the initial `library/api/library.api` baseline. Later checks fail on any API snapshot difference;
run `apiDump` only after reviewing an intended change.

`--branch main` is an explicit moving update source; the generated lockfile pins the exact installed commit. For an
immutable declaration use `--commit` with a verified full 40-character SHA, or select a published tag with `--tag`.
`--enable-in` takes a module directory relative to the project root. Without it, enable the plugin manually after
installation. The effective registration and activation for this example are:

```yaml
# project.yaml (merge with existing entries)
modules:
  - library
  - plugins/bcv
plugins:
  - //plugins/bcv
```

```yaml
# library/module.yaml
plugins:
  bcv: enabled
```

The installer performs that registration; do not add duplicate entries. Each plugin's README documents its settings.
Optional repository-level `templates/*.module-template.yaml` files can be copied and reviewed separately; installing
the plugin module does not install those sibling templates. Registration still belongs in `project.yaml`.

## Producer Descriptor and Consumer Lock

Each catalog repository contains a root **`ktc-plugin.yaml`**. For example:

```yaml
schemaVersion: 1
plugins:
  bcv:
    module: plugins/bcv
    testedKtcVersions: ["0.14.1", "0.15.0"]
    licenseFiles: [LICENSE]
```

This is installer metadata: the map key is a producer selector, `module` identifies the self-contained source
module, and `licenseFiles` identifies repository-relative files to preserve. A single entry is selected
automatically; use `--plugin SELECTOR` when a producer offers several. Only declare files that exist.

Installer 0.4.0 reads the optional `testedKtcVersions` list per plugin and records it in the lockfile.
Use distinct, exact versions. Omit the field for undeclared coverage. A wrapper version outside the
list triggers a warning during `add`, `update`, `sync`, `status`, and `verify`. The operation continues. Check the relevant tasks on the consumer's KTC version
before relying on the plugin. Actual errors such as an unreadable compilation state still fail the task.

Upgrade both installer launchers to 0.4.0 or later before using these releases. Older installers reject
the new descriptor and lockfile fields. Keep `schemaVersion: 1`.

The producer descriptor is distinct from the module's **`plugin.yaml`**, which registers Toolchain tasks, checks,
and commands. It is also distinct from the consumer's **`ktc-plugins.yaml`** declarations and generated
**`ktc-plugins.lock.yaml`**, which record the source/ref and resolved installation. `--name` changes the consumer
entry's alias, not the Toolchain plugin ID. Keep the source directory basename for plugins whose ID is inferred.

Installation defaults to `vendored`: commit the installed source, preserved licenses, manifests, lockfile, and
project/module changes. `--mode downloaded` instead keeps the plugin source ignored; commit the manifests, lockfile,
registration, launcher, and parent `plugins/.gitignore`, then restore sources before invoking Toolchain:

```sh
./ktc-plugins sync
./ktc-plugins verify
./kotlin check
```

`sync` restores the locked commit and does not advance a branch. `update bcv --dry-run` previews an update;
`update bcv` resolves the declared ref and advances the lock. Both refuse to overwrite locally modified installed
files. `status` and `verify` are read-only. `sync --offline` needs a cached source archive if sources are missing.
The installer does not commit changes or execute plugin code; subsequent builds execute the installed plugin.

In GitHub Actions, [setup-ktc-plugins](github-actions.md#restore-locked-source-plugins) restores and verifies the
locked sources before Toolchain loads the project, with separate binary/archive caching.

Use `diff <name>` or `update <name> --dry-run` to review changes. `outdated` compares the lock with declared refs;
it does not search for newer release tags. Upgrade the installer independently of plugin sources:

```sh
./ktc-plugins wrapper update --version 0.4.0 --dry-run
./ktc-plugins wrapper update --version 0.4.0
```

Choose an exact published stable release, review both launcher changes, and commit them. The updater verifies
release digests and native binary pins and refuses locally modified launchers or development templates.

Installer 0.2.0 introduced opt-in producer catalogs through `catalog.file` and `catalog.export` in the producer
descriptor. Declared producer `$libs.*` dependencies resolve to pinned coordinates; explicitly exported libraries
become managed consumer catalog entries. External local helper modules/templates remain unsupported. A source
module can also be installed without a descriptor by supplying `--path` and `--license-file`; consult the installer
README for the full contract.

Installer **0.3.0** also preserves producer `version.ref` aliases as shared managed consumer version entries.
Existing lockfiles still restore with `sync`; an explicit `update` adopts version references. New lockfiles containing
`catalog.versionRefs` require installer 0.3.0 or newer, so upgrade consumer launchers before adopting that format.

## Available Plugins

Choose a release with `--tag`. Each selector also names the activation key and the directory under
`plugins/`, except for `detekt`, which uses `heapy-detekt` for both.

| Repository | Release | Selector | Engine | Checks and explicit commands | Scope |
|---|---|---|---|---|---|
| [Heapy/ktc-ktlint](https://github.com/Heapy/ktc-ktlint) | `v0.1.1` | `ktlint` | ktlint 1.8.0 | `check ktlintCheck`; `do ktlintFormat` | Kotlin lint and formatting; includes module source/test roots |
| [Heapy/ktc-ktfmt](https://github.com/Heapy/ktc-ktfmt) | `v0.2.1` | `ktfmt` | ktfmt 0.65 | `check ktfmtCheck`; `do ktfmtFormat` | Kotlin formatting with an isolated worker; needs a full JDK 17+ |
| [Heapy/ktc-bcv](https://github.com/Heapy/ktc-bcv) | `v0.3.3` | `bcv` | binary-compatibility-validator 0.18.2 | `check apiCheck klibApiCheck`, `do apiDump`, `do klibApiDump` | Public JVM and KLib API snapshots |
| [Heapy/ktc-kover](https://github.com/Heapy/ktc-kover) | `v0.2.2` | `kover` | Kover 0.9.11 | `check koverCheck`; `do koverReport` | Per-module JVM line coverage, HTML/XML reports, minimum threshold |
| [Heapy/ktc-dokka](https://github.com/Heapy/ktc-dokka) | `v0.7.0` | `dokka` | Dokka 2.3.1 | `do dokkaHtml`; `do dokkaJar` | Per-module JVM, Android and KMP HTML API sites and Javadoc archives |
| [Heapy/ktc-jib](https://github.com/Heapy/ktc-jib) | `v0.1.2` | `jib` | Jib Core 0.28.2 | `do jibTar`; `do jibPublish` | JVM application JARs packaged as Linux container images |
| [Heapy/ktc-application](https://github.com/Heapy/ktc-application) | `v0.2.2` | `application` | Commons Compress 1.28.0 | `do installDist`; `do distTar`; `do distZip` | JVM distributions with runtime JARs, Unix/Windows scripts, reproducible archives |
| [Heapy/ktc-benchmark](https://github.com/Heapy/ktc-benchmark) | `v0.4.0` | `benchmark` | kotlinx-benchmark 0.5.0, JMH 1.37 | `do benchmarkSmoke`; `do benchmark` | JVM, desktop Native, JS, Wasm-JS, and Wasm-WASI benchmarks |
| [Heapy/ktc-kotest](https://github.com/Heapy/ktc-kotest) | `v0.1.1` | `kotest` | Kotest 6.2.6, Playwright 1.64.0 | `test --platform <jvm-or-native-target>`; `check kotestJs kotestWasm` | Kotest tests on JVM/Native and Node/Chromium web runtimes |
| [Heapy/ktc-spotless](https://github.com/Heapy/ktc-spotless) | `v0.1.1` | `spotless` | Spotless library 4.11.0 | `check spotlessCheck`; `do spotlessApply` | Whitespace, line endings, and license headers for configured file groups |
| [Heapy/ktc-sqldelight](https://github.com/Heapy/ktc-sqldelight) | `v0.2.1` | `sqldelight` | SQLDelight 2.4.1, SQLite dialect 3.38 | Generation participates in `build` | Typed SQL sources and managed runtime/driver catalog exports |
| [Heapy/ktc-quarkus](https://github.com/Heapy/ktc-quarkus) | `v0.1.2` | `quarkus` | Quarkus 3.40.1.1 | `do quarkusBuild`, `do quarkusDev`, `do quarkusNative` | Fast-jar, development mode and native packaging |
| [Heapy/detekt-config](https://github.com/Heapy/detekt-config) | `v0.2.2` | `detekt` | detekt 2.0.0-alpha.6 | `check detekt` | Heapy rules and shared configuration, including ktlint rules |

Run these through `./kotlin`, selecting a consumer with `-m <module>`. Checks join ordinary `./kotlin check`;
formatting, baseline updates, documentation, distributions, benchmarks, and image publication require explicit commands.

### Setup for the additional integrations

- **Dokka:** install with `./ktc-plugins add Heapy/ktc-dokka --tag v0.7.0 --enable-in library`, or update an
  existing installation with `./ktc-plugins update dokka --tag v0.7.0`, then review the manifest and lockfile.
  `dokkaHtml` generates one site per main module; `dokkaJar` first generates HTML, then packages the full site
  into a reproducible `<module>-javadoc.jar`. KMP modules require `settings.publishing.enabled: true`, `group`
  and `version` for metadata assembly; documentation generation does not publish artifacts. Common, shared/alias
  and leaf source sets retain their hierarchy, with distinct Wasm JS and Wasm WASI analysis. Platform-specific
  sources require their SDKs and supported compilation host; Android analysis uses the release compile classpath.
  Set `plugins.dokka.suppressAnnotatedWith` to fully qualified annotation names to hide annotated declarations
  across source sets; it defaults to an empty list and affects documentation only. With Dokka 2.3.1, review new
  KDoc link diagnostics when using `failOnWarning`.
- **Application:** enable on a `jvm/app` module, set `settings.jvm.mainClass` explicitly, and retain
  `settings.jvm.runtimeClasspathMode: jars`. Distributions contain runtime JARs and launch scripts; they do not
  bundle a JRE, native executable, or OS installer. Generated launchers need Java 9+ and the application's own
  JVM release requirement. Archive reproducibility assumes identical input JARs.
- **Benchmark:** apply `//plugins/benchmark/benchmark.module-template.yaml` to a benchmark library; enable the
  plugin on separate executable runners with a required `platform` and a forwarding entry point, following the
  repository example. The template ships inside the installed plugin. Native runners need matching hosts;
  web runners need Node.js 24. `benchmarkSmoke` checks integration, not performance. Benchmarks run explicitly;
  each invocation replaces that command's previous report. After a KTC upgrade, verify non-JVM artifact discovery and the generated WASI launcher.
- **Kotest:** apply `//plugins/kotest/kotest.module-template.yaml` to test modules; it supplies activation,
  test dependencies, and KSP discovery. Enabling the plugin alone is insufficient. Web checks need Node.js 24+
  and Chromium installed separately with the pinned Playwright version (`npx --yes playwright@1.64.0 install chromium`,
  or `install --with-deps chromium` on Linux). Both runtimes run by default; `browser: false` selects Node-only.
  JVM/Native use ordinary Toolchain tests. Android variants and Wasm-WASI are outside this adapter's scope.
  Web reports live under `build/tasks/`, so do not assume actions collecting only `build/reports/` include them.
- **Spotless:** configure a nonempty `formats` map with module-relative `includes`. This adapter exposes generic
  whitespace and license steps, not ktlint/ktfmt/Prettier engines or the full Spotless DSL. It does not read
  `.editorconfig` or `.gitignore`; use explicit exclusions and disjoint file groups. License delimiters must
  preserve the intended declarations, especially for package-less files and languages other than Kotlin.
- **SQLDelight:** exports shared `version.ref` entries. Enable `sqldelight` with
  `packageName`; `className` defaults to `Database`, and `sourceDirectory` to module-relative `sqldelight`.
  Declare `$libs.ktc.sqldelight.runtime` and the target's driver explicitly; exports only add catalog entries.
  Available aliases also include `.native.driver`, `.sqlite.driver`, and `.coroutines.extensions` under
  `$libs.ktc.sqldelight`. It generates one synchronous database per module from `.sq` files; `.sqm` migrations
  are neither generated nor verified. Review database upgrades separately. Update managed sources/catalogs
  through the installer instead of editing them in place.

### Compatibility Boundaries

- **Formatting.** ktlint 1.8.0 rejects bracket destructuring such as `val [a, b] = value`. ktfmt 0.65
  supports this syntax. Check parser support independently of the project's compiler version. A multi-module
  format can finish compatible modules before another module fails parsing.
- **API.** BCV checks snapshot equality, including compatible additions. Review the diff before approving a new
  baseline. KLib checks compare compiled targets. Updating their baseline preserves entries for other targets.
- **Coverage.** On macOS and Linux, use `kotlinr plugins/kover/coverage.main.kts -m app` for one instrumented
  JVM test run in the normal build directory. Select remaining checks by name. Running an unfiltered `check`
  or a separate `koverCheck` afterward repeats the tests.
- **Documentation:** Dokka uses its CLI and K2 symbols engine directly. Dokkatoo is a Gradle integration and is not
  required. Revalidate compiler state and publication metadata after Toolchain upgrades. There is no aggregated multi-module site, cross-site navigation or custom
  Dokka plugin support; Native SDK/cinterop documentation is outside the maintained tests. Offline mode is enabled
  by default, so external API links may be unavailable. `dokkaJar` is not attached automatically to `kotlin publish`
  or `kotlin package`: a separate publication integration must attach it as `javadoc` before signing and checksum
  generation. Kotlin Toolchain 0.15.0 otherwise supplies its own empty Javadoc archive.
- **Containers:** Jib requires a JVM application, an explicit `mainClass`, and an image reference. Use a JRE base
  compatible with the application's JVM release; the repository's `scratch` example is an archive fixture and
  cannot run Java. Pin production base images by digest. Registry publication requires explicit enablement,
  credential environment variable names, and `do jibPublish`; neither an ordinary build nor `jibTar` publishes.
  Kotlin/Native executables are outside this adapter's scope.

The 2026-10-05 trials used isolated [Kotgent](https://github.com/Heapy/kotgent) worktrees at
`ac1f35a21af210c0579b3536f326da96dace0ebb`. BCV, Kover, and Dokka passed on existing JVM build-plugin modules;
Kover measured 58/87 executable lines with 10 existing tests. Jib packaged a temporary JVM adapter using unchanged
Kotgent code and its runtime dependencies. The extracted application classpath ran on the host JVM, but container
execution and registry publication were not verified. Kotgent's daemon is Native-only. Each plugin README records
the full trial results and limitations.
