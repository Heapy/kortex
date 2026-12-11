# Known Issues

Get issue status: https://youtrack.jetbrains.com/issue/KTC-XXXX

Issues use the `KTC` tracker project. This snapshot covers 0.15.0.

## Fixed in 0.15.0

- KTC-5893 — an explicit module/platform build selection with no compatible target now returns an error.
- KTC-6163 — republishing an AAR to Maven Local refreshes the extracted artifact.
- KTC-4788 — JS and Wasm-JS builds handle the affected klib format.
- KTC-6178 — interrupting a build with Ctrl+C no longer reports the internal coroutine cancellation error.

For discrepancies between the tagged docs and the CLI, see the [migration source notes](migrating-0.14-to-0.15.md#corrections-to-the-tagged-markdown).
The [release notes](https://github.com/JetBrains/kotlin-toolchain/releases/tag/v0.15.0) list the corresponding upstream issues.

## Issue List

### KTC-4871 Plugins publication

Kotlin Toolchain supports only local build plugins. A plugin cannot be packaged, published, and then consumed as a
published dependency. Keep the plugin as a `jvm/amper-plugin` module in the project (or vendor its sources into the
project), register it in `project.yaml`, and enable it locally. There is no workaround for consuming a published
plugin.
