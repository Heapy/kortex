# Upgrade from KTC 0.14.x to 0.15.0

Run `./kotlin update --target-version 0.15.0` from the project root. Keep both updated wrappers
(`kotlin` and `kotlin.bat`) together. Confirm the pin with `./kotlin --version` and inspect each affected
module with `./kotlin show settings -m <module>`. Explicit version pins in modules and templates still apply.

## Update installed plugins

For [Heapy source plugins](ktc-plugins.md), update the installer launchers to 0.4.0 or later before
selecting the new producer tags. Use `./ktc-plugins verify` to check locked sources against the project.
The installer warns when a wrapper falls outside a plugin’s declared test coverage. Run the plugin’s
own checks to verify the upgrade.

## Check the compiler and library defaults

The default Kotlin compiler moves from 2.4.20 to 2.5.0. Projects that inherit language and API versions
also move to 2.5. Check compiler plugins, KSP processors, and libraries against the effective compiler.
The shipped Compose default is 1.13.0. The release notes also list an intermediate bump to 1.12.2.
See the [settings table](settings.md) for all shipped versions, including Hot Reload, Ktor, serialization,
DataFrame, and KSP. [Tagged defaults](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/sources/frontend-api/src/org/jetbrains/amper/frontend/schema/DefaultVersions.kt)

For projects moving directly from 0.14.0 that use provisioned JDKs, run `./kotlin clean` in the project
to refresh its cached JDK selection. [0.14.1 JDK advisory](https://github.com/JetBrains/kotlin-toolchain/releases/tag/v0.14.1)

## Check the Android SDK on build machines

An omitted `settings.android.compileSdk` now requires Android SDK 37.2. An explicit `compileSdk: 37`
continues to use 37.0. To pin 37.2, use the following module or template setting.

```yaml
settings:
  android:
    compileSdk: { apiLevel: 37, minorApiLevel: 2 }
```

The inferred `targetSdk` is the major API level (37 in both cases). Build Tools still default to 37.0.0
and `minSdk` to 24. [Android settings schema](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/sources/frontend-api/src/org/jetbrains/amper/frontend/schema/androidSettings.kt)

## Check Apple targets and CI selections

KTC checks `product.platforms` against each module’s effective Kotlin compiler. With the default 2.5.0,
`macosX64`, `tvosX64`, and `watchosArm32` fail model validation. If consumers still need one of these
targets, retain a compatible compiler pin and verify its dependencies. Otherwise update the platform list,
platform-qualified sources, publication coverage, and CI jobs together. [Tagged Apple target diagnostics](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/sources/frontend/schema/src/org/jetbrains/amper/frontend/diagnostics/ApplePlatformsKotlinSupportFactory.kt)

Build and test each platform the project ships. CI jobs with an explicit module/platform selection now fail
when there is no compatible build target. For KMP consumers, use normal dependency coordinates for libraries
distributed in KAR format. See [dependencies](dependencies.md) and [CLI changes](cli.md).

## Corrections to the tagged Markdown

- The module reference lists Kotlin 2.4.10. The released CLI and tagged defaults use 2.5.0.
  Use quoted strings such as `"2.5"` for explicit language or API versions. [Kotlin settings schema](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/sources/frontend-api/src/org/jetbrains/amper/frontend/schema/kotlin/kotlinSettings.kt)
- The Wasm-JS product page describes browser tests as unsupported. The release registers a Playwright/Chromium
  test task for Wasm-JS. Wasm-WASI has no corresponding runner. [Wasm-JS task registration](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/sources/amper-cli/src/org/jetbrains/amper/tasks/wasm/taskBuilderWasmJs.kt)
