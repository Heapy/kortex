# Kotlin Toolchain Skill Generation

This file records the current `v0.15.0` snapshot and how to regenerate it. The skill ships one release snapshot;
Git history retains previous generations.

## Sources

Generated on 2026-12-11 from the release published on 2026-12-09.

- Repository: `https://github.com/JetBrains/kotlin-toolchain`
- Tag: `v0.15.0`
- SHA: `cfb9126615ffd3adedafb203fb58ed9edfd70a6f`
- Upstream `main` observed at `a879037d97f124026d76ab285f97fedf72ea588b`
- [Release notes](https://github.com/JetBrains/kotlin-toolchain/releases/tag/v0.15.0)

## Reproduce The Aggregate

```shell
git clone --depth 1 --branch v0.15.0 --filter=blob:none --sparse \
  https://github.com/JetBrains/kotlin-toolchain.git <scratch>/upstream
git -C <scratch>/upstream sparse-checkout set --skip-checks docs examples sources README.md
bash plugins/kortex/skills/kotlin-toolchain/scripts/aggregate-upstream-docs.sh \
  <scratch>/upstream v0.15.0 cfb9126615ffd3adedafb203fb58ed9edfd70a6f \
  plugins/kortex/skills/kotlin-toolchain/generation/upstream-docs-v0.15.0.md
```

The generator aggregates Markdown files under `docs/src`, sorted by source path. It normalizes CR line endings,
trailing horizontal whitespace, and final blank lines. Each document carries a source permalink.

The aggregate contains **9,778 lines over 53 Markdown documents**. Compared with 0.14.1, the provisioning
guide and module reference changed. The observed upstream main also changes the module and Ktor references.

## Maintained Guidance

- The [migration guide](../references/migrating-0.14-to-0.15.md) covers Kotlin 2.5.0, Android SDK 37.2, Apple
  platform validation, and differences between the tagged Markdown and the shipped defaults.
- The [local plugin catalog](../references/ktc-plugins.md) covers installer 0.4.0, producer metadata, and the
  plugin release tags. Heapy integrations and runner details have independent release schedules.

## Update For A Future Release

1. Resolve the release tag and SHA, read its release notes, and clone its docs, examples, and sources.
2. Generate its aggregate with `scripts/aggregate-upstream-docs.sh`.
3. Compare the new tag with the current snapshot and with upstream `main`. Read affected docs and tagged source.
4. Update `SKILL.md`, its trigger description, affected topic references, defaults, and known issues.
5. Refresh the migration guide for the transition into the new release. Remove superseded snapshots and historical
   guidance; retain source provenance and current documentation corrections.
6. Preserve independently maintained integration guidance, then update repository readmes and these generation notes.
7. Validate frontmatter, local reference links, aggregate reproducibility, and `git diff --check`. Run focused CLI
   fixtures for changed behavior; do not upload or publish artifacts merely to validate documentation.
8. When preparing a repository release, set its single version with `./scripts/release.main.kts <version>` so all
   host manifests stay synchronized. A skill snapshot update does not itself require a repository release.
