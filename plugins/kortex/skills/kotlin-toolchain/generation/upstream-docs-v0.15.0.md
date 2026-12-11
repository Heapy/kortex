# Kotlin Toolchain upstream docs aggregate (v0.15.0)

- Source repository: https://github.com/JetBrains/kotlin-toolchain
- Ref: v0.15.0
- SHA: cfb9126615ffd3adedafb203fb58ed9edfd70a6f
- Scope: all Markdown files under docs/src at this ref, sorted by path

## Source file list

- docs/src/cli/index.md
- docs/src/cli/provisioning.md
- docs/src/faq.md
- docs/src/getting-started/ide-setup.md
- docs/src/getting-started/index.md
- docs/src/getting-started/migrating-from-gradle.md
- docs/src/getting-started/migrating-from-maven.md
- docs/src/getting-started/tutorial.md
- docs/src/index.md
- docs/src/reference/module.md
- docs/src/reference/project.md
- docs/src/user-guide/advanced/java-annotation-processing.md
- docs/src/user-guide/advanced/jdk-provisioning.md
- docs/src/user-guide/advanced/kotlin-compiler-plugins.md
- docs/src/user-guide/advanced/maven-like-layout.md
- docs/src/user-guide/advanced/maven-plugins.md
- docs/src/user-guide/advanced/native-interop.md
- docs/src/user-guide/basics.md
- docs/src/user-guide/builtin-tech/compose-multiplatform.md
- docs/src/user-guide/builtin-tech/kotlinx-rpc.md
- docs/src/user-guide/builtin-tech/kotlinx-serialization.md
- docs/src/user-guide/builtin-tech/ksp/index.md
- docs/src/user-guide/builtin-tech/ksp/room.md
- docs/src/user-guide/builtin-tech/ktor.md
- docs/src/user-guide/builtin-tech/lombok.md
- docs/src/user-guide/builtin-tech/spring.md
- docs/src/user-guide/dependencies.md
- docs/src/user-guide/index.md
- docs/src/user-guide/multiplatform.md
- docs/src/user-guide/plugins/overview.md
- docs/src/user-guide/plugins/quick-start.md
- docs/src/user-guide/plugins/topics/checks.md
- docs/src/user-guide/plugins/topics/configuration.md
- docs/src/user-guide/plugins/topics/custom-commands.md
- docs/src/user-guide/plugins/topics/references.md
- docs/src/user-guide/plugins/topics/structure.md
- docs/src/user-guide/plugins/topics/tasks.md
- docs/src/user-guide/product-types/android-app.md
- docs/src/user-guide/product-types/ios-app.md
- docs/src/user-guide/product-types/js-app.md
- docs/src/user-guide/product-types/jvm-app.md
- docs/src/user-guide/product-types/jvm-lib.md
- docs/src/user-guide/product-types/kmp-lib.md
- docs/src/user-guide/product-types/native-app.md
- docs/src/user-guide/product-types/overview.md
- docs/src/user-guide/product-types/wasm-js-app.md
- docs/src/user-guide/product-types/wasm-wasi-app.md
- docs/src/user-guide/publishing/android-application.md
- docs/src/user-guide/publishing/ios-application.md
- docs/src/user-guide/publishing/libraries.md
- docs/src/user-guide/templates.md
- docs/src/user-guide/testing.md
- docs/src/user-guide/yaml-primer.md

## Documents

### docs/src/cli/index.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/cli/index.md
- HTML: https://kotlin-toolchain.org/dev/cli/index/

---
description: The Kotlin CLI is a command-line tool to build, run, test, and package your project without an IDE.
---
# :octicons-terminal-16: Kotlin CLI

The Kotlin CLI is a command-line tool to build, run, test, package, and publish your projects without an IDE.
It is useful both locally and in CI/CD pipelines.

## Installation


--8<-- "includes/cli-install.md"

!!! note

    The first time you run the Kotlin CLI, it will take some time to download the Kotlin Toolchain distribution.
    Subsequent runs will be faster, as the downloaded files will be cached locally.

### Alternative: use SDKMAN

If you already have SDKMAN installed, you can use it to install the CLI:

```shell
sdk selfupdate
sdk update
sdk install kotlintoolchain
```

## Exploring Kotlin CLI commands

The root `kotlin` command and all subcommands support the `-h` (or `--help`) option to explore what is possible:

```shell
kotlin --help       # shows the available commands and general options
kotlin build --help # shows the options for the 'build' command specifically
```

Here are the most commonly used commands:

- `kotlin new` to create a new Kotlin project
- `kotlin build` to compile and link all code in the project
- `kotlin run` to run your application
- `kotlin test` to run tests in the project
- `kotlin show (modules|settings|dependencies|checks|commands)` to introspect the project's configuration
- `kotlin clean` to remove the project's build output and caches
- `kotlin publish` to publish modules to a repository

!!! example "Try it out!"

    Create a new project using the `kotlin new` command and select the *JVM console application* template.

    Then build and run the application using `kotlin run`.


## Tab-completion

If you’re using `bash`, `zsh`, or `fish`, you can generate a completion script to source as part of your shell’s
configuration, to get tab completion for Kotlin CLI commands.

First, generate the completion script using the `generate-completion` command, specifying the shell you use:

=== "bash"

    ```shell
    kotlin generate-completion bash > ~/kotlin-completion.sh
    ```

=== "zsh"

    ```shell
    kotlin generate-completion zsh > ~/kotlin-completion.sh
    ```

=== "fish"

    ```shell
    kotlin generate-completion fish > ~/kotlin-completion.sh
    ```

Then load the script in your shell (this can be added to `.bashrc`, `.zshrc`, or similar configuration files to load it
automatically):

```shell
source ~/kotlin-completion.sh
```

You should now have tab completion available for Kotlin CLI subcommands, options, and option values.

## Updating the Kotlin Toolchain to a newer version

Run `kotlin update` to update the Kotlin CLI scripts and the toolchain distribution to the latest released version.
Use the `--dev` option if you want to try the bleeding edge dev build of the Kotlin Toolchain (no guarantees are made on these builds).

See `kotlin update -h` for more information about the available options.

!!! tip "Don't forget to regenerate your tab-completion script, if you have one."


### docs/src/cli/provisioning.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/cli/provisioning.md
- HTML: https://kotlin-toolchain.org/dev/cli/provisioning/

---
description: |
  Part of our philosophy is to avoid the hassle of setting up toolchains, including the JDK and the Kotlin Toolchain
  itself. This is why we recommend checking the Kotlin wrapper script into your project's root folder.
---
# Wrapper script & provisioning

Part of our philosophy is to avoid the hassle of setting up toolchains, including the JDK and the Kotlin Toolchain
itself.

The recommended way to use the Kotlin Toolchain is to check the Kotlin wrapper script into your project's root folder,
so that anyone cloning your project can just run `./kotlin build` and start working right away — that's it.
No installation needed, no matter their OS.

## What's the wrapper script?

The **Kotlin wrapper script** is a small file (`kotlin` or `kotlin.bat`) that downloads and runs the actual Kotlin CLI
application[^1], and serves as an entry point for all Kotlin CLI commands.

Of course, the Kotlin CLI application is only downloaded once (per version) and subsequent calls to the wrapper
immediately delegate to it.

[^1]: The Kotlin CLI is, at the moment, a JVM application. The Kotlin Toolchain distribution is therefore a bunch of JAR
      files, and they need a Java Runtime Environment (JRE) to run. This is an implementation detail and may change in
      the future, so you should not rely on it.

## Project-local version detection

The wrapper script is the source of truth for the version of the Kotlin Toolchain used in your project.
A globally installed Kotlin CLI (for instance, installed [via SDKMAN or the installer script](index.md#installation))
doesn't blindly use its own version. When run, it searches the current directory and its ancestors for a project
(a directory with a `project.yaml` or `module.yaml` file) containing its own `kotlin` wrapper script.
If it finds one, it reads the Kotlin Toolchain version and distribution checksum from that wrapper and uses them
instead of its own, so the project is built with the version it declares.

## Concurrency

The provisioning mechanism and all relevant behaviors in the Kotlin Toolchain are designed to be safe to use concurrently.
This means you can run as many Kotlin CLI commands as you want in parallel, and they won't disturb each other.

## Bootstrap cache location

By default, when downloading the Kotlin Toolchain distribution, the wrapper script places it in a cache directory that is suitable
for the current OS:

| OS                                   | Cache directory                             |
|--------------------------------------|---------------------------------------------|
| :material-apple: macOS               | `$HOME/Library/Caches/JetBrains/Kotlin/cli` |
| :material-linux: Linux               | `$HOME/.cache/JetBrains/Kotlin/cli`[^2]     |
| :material-microsoft-windows: Windows | `%LOCALAPPDATA%\JetBrains\Kotlin\cli`       |

[^2]: The XDG convention is not supported at the moment for the bootstrap cache.
      It is, however, respected for the regular Kotlin cache.

This location can be customized by setting the `KOTLIN_CLI_BOOTSTRAP_CACHE_DIR` environment variable.

## Shared cache location

Once running, the Kotlin CLI itself uses another cache directory, shared between all Kotlin projects (for downloaded
dependencies, JDKs, and other tools).
This location can be customized by setting the `KOTLIN_SHARED_CACHE_DIR` environment variable, or by using the
`--shared-cache-dir` command line option (which takes precedence over the environment variable).

## Cleaning old data

If you often update the Kotlin CLI, old distribution versions pile up in the machine-wide caches over time.
The same happens with old telemetry and downloaded tools.

Use `kotlin clean --old --shared` to remove such old data.
The distributions that the current command runs from are never removed.

Data counts as old when it was created or last used more than the given number of days ago:
logs and telemetry are judged by when they were created, and other cached data by when it was
last read or modified. The default is 30 days. Change it with the `--older-than-days` option:

```bash
kotlin clean --old --shared --older-than-days 60
```

Use `--dry-run` to only print the data that would be removed, without removing it.
Without `--shared`, the same idea applies to the current project: `kotlin clean --old` removes the old
project logs. Use `--all` to clean both the project and the shared caches.

## Disabling the welcome banner

When the wrapper script downloads a distribution for the first time, it displays a welcome message to the user.
This might be too much output if you're running Kotlin CLI in a CI environment, and provisioning the distribution on every
build.

You can disable the welcome banner by setting the `KOTLIN_CLI_NO_WELCOME_BANNER` environment variable to a non-empty value.
For instance, `KOTLIN_CLI_NO_WELCOME_BANNER=1`.

## Customizing download URLs

The Kotlin Toolchain downloads tools and internal dependencies from external locations.
Each location can be overridden with an environment variable, for instance, to use a mirror or a proxy repository.
Blank values are ignored.

!!! warning "Subject to change"

    The environment variables below, their names, and their defaults are subject to change in future versions of the Kotlin Toolchain.
    They may be replaced with a more appropriate way to customize download locations,
    such as project settings, machine-wide settings, or another mechanism.

### Repositories

The table below lists environment variables that customize the URLs of built-in repositories the Kotlin Toolchain downloads from.
Each variable affects everything downloaded from its repository.

| Environment variable                         | Default                                                | Used for                                                                                          |
|----------------------------------------------|--------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| `KOTLIN_DEFAULT_MAVEN_CENTRAL_URL`           | `https://repo1.maven.org/maven2`                       | Maven Central: the default dependency repository, Kotlin compiler artifacts, tooling              |
| `KOTLIN_TOOLCHAIN_GOOGLE_REPOSITORY_URL`               | `https://maven.google.com`                             | Google Maven: the default dependency repository, Android tooling                                  |
| `KOTLIN_TOOLCHAIN_REPOSITORY_URL`   | `https://packages.jetbrains.team/maven/p/amper/amper`        | Kotlin Toolchain artifacts: tooling, plugin dependencies |
| `KOTLIN_TOOLCHAIN_KT_BOOTSTRAP_REPOSITORY_URL`            | `https://packages.jetbrains.team/maven/p/kt/bootstrap` | Kotlin `-dev-` versions: compiler artifacts and Kotlin/Native distributions                       |
| `KOTLIN_TOOLCHAIN_ANDROID_DOWNLOAD_URL_ROOT` | `https://dl.google.com`                                | Android SDK packages and system images                                                            |
| `KOTLIN_TOOLCHAIN_JETBRAINS_DOWNLOAD_URL`                     | `https://download.jetbrains.com`                       | The JetBrains CDN: the list of JDKs available for [provisioning](../user-guide/advanced/jdk-provisioning.md) |

### Tools

The table below lists environment variables that customize the base URL of a single tool's downloads.
The Kotlin Toolchain appends the rest of the path, such as the version and file name, to it.

| Environment variable                  | Default                                                       | Used for                                                     |
|---------------------------------------|---------------------------------------------------------------|--------------------------------------------------------------|
| `KOTLIN_CLI_DOWNLOAD_ROOT`            | `https://packages.jetbrains.team/maven/p/amper/amper`              | Kotlin wrapper scripts and distribution in `kotlin update`   |
| `KOTLIN_TOOLCHAIN_NODE_JS_DIST_URL`             | `https://nodejs.org/dist`                                     | Node.js (artifact location: `<URL>/v$version/node-v$version-$os-$arch.$extension"`)                                                     |
| `KOTLIN_TOOLCHAIN_PNPM_DOWNLOAD_ROOT_URL`       | `https://github.com/pnpm/pnpm/releases/download`              | pnpm (artifact location: `<URL>/v$version/pnpm-$os-$arch.$extension"`)                                                       |
| `KOTLIN_TOOLCHAIN_XCBEAUTIFY_DOWNLOAD_ROOT_URL` | `https://github.com/cpisciotta/xcbeautify/releases/download`  | xcbeautify (iOS builds. artifact location: `<URL>/$version/xcbeautify-$version-$arch-apple-macosx.zip`)                                      |
| `KOTLIN_TOOLCHAIN_JAEGER_DOWNLOAD_ROOT_URL`     | `https://github.com/jaegertracing/jaeger/releases/download`   | Jaeger (`kotlin tool jaeger`, artifact location: `<URL>v$version/jaeger-$version-$os-$arch.tar.gz`)                                |

The `--repository` option of `kotlin update` takes precedence over `KOTLIN_CLI_DOWNLOAD_ROOT`.

A mirror specified by an environment variable must keep the layout of the original location, because the Kotlin Toolchain appends the same relative paths to it.

## Uncharted customization territories

!!! danger "Use at your own risk"

    While the Kotlin CLI currently is a JVM application, this may change in the future and all the functionality below will break
    without notice (for instance, we could publish the Kotlin CLI as a GraalVM native image).

    Moreover, using these customization features is generally not recommended and may break the Kotlin Toolchain in unexpected ways,
    including the Kotlin Toolchain update mechanism.

### Customizing the Kotlin CLI's own JVM options

To add JVM options to the JVM running the Kotlin CLI, use the `KOTLIN_CLI_JAVA_OPTIONS` environment variable.

### Customizing the JRE used to run the Kotlin CLI

The Kotlin CLI runtime is not provisioned if the `KOTLIN_CLI_JAVA_HOME` environment variable is already provided.
Customizing this variable prevents the auto-provisioning of a JRE by the Kotlin CLI, but it puts the responsibility on you
to provide a valid JRE. The requirements for the JRE are subject to change without notice and are not documented at the
moment.

You can look inside the wrapper scripts to see which JRE is provisioned.

### Customizing the Kotlin Toolchain distribution URL

The Kotlin Toolchain distribution is downloaded from a Maven repository by fetching the following URL:
```
$KOTLIN_CLI_DOWNLOAD_ROOT/org/jetbrains/kotlin/kotlin-cli/${version}/kotlin-cli-${version}-dist.tgz
```
By default, `$KOTLIN_CLI_DOWNLOAD_ROOT` is `https://packages.jetbrains.team/maven/p/amper/amper`.
Changing this variable allows you to use your own Maven repository to host the Kotlin Toolchain distribution.

This is, again, not recommended — please use with care.


### docs/src/faq.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/faq.md
- HTML: https://kotlin-toolchain.org/dev/faq/

---
description: Frequently asked questions about the Kotlin Toolchain.
hide:
  - navigation
---
## General

### Is the Kotlin Toolchain a brand-new build tool from JetBrains?

The Kotlin Toolchain is a unified entry point into Kotlin with a focus on user experience and IDE support. It includes build tooling
functionality as one of its core components.

### Do you plan to support only Kotlin?

The Kotlin Toolchain already supports both Kotlin and Java as first-class citizens.
Also, because one of the Kotlin Toolchain's main targets is Kotlin Multiplatform projects, it supports Swift and Objective-C for iOS.

We’ll investigate other tech stacks in the future based on the demand for them.

### Which target platforms are supported?

Currently, you can create applications for the JVM, Android, iOS, macOS, Linux, Windows, but also JS and WASM (although
those cannot be run directly with the Kotlin CLI).

Libraries can be created for all Kotlin Multiplatform targets.

### Does the Kotlin Toolchain support Compose Multiplatform?

Yes, you can configure Compose for Android, iOS, and desktop.
Check out our [Compose Multiplatform guide](user-guide/builtin-tech/compose-multiplatform.md).

### Does the Kotlin Toolchain support Kotlin/JS or Kotlin/Wasm projects?

Yes, but it doesn't provide tooling to work on full stack web projects yet. For instance, the Kotlin Toolchain doesn't install any
browser or Node.js runtime, doesn't generate or process any HTML entry point, and cannot run `js/app` modules on its own.

### What functionality do you plan to support?

We plan to cover all the common use cases based on demand.
At the moment, we’re working on extensibility, publication, and exploring Maven migration and integration.

### Will the Kotlin Toolchain be open source?

The Kotlin Toolchain is already open source. Check out our [GitHub repository](https://github.com/JetBrains/kotlin-toolchain) to see what we're
up to!

### When will the Kotlin Toolchain be released as stable?

Right now, we’re focusing on getting feedback and understanding your needs. Based on that, we’ll be able to provide a
more accurate estimate of a release date sometime in the future.

### Should I start my next project with the Kotlin Toolchain?

You’re welcome to use it in any type of project. However, please understand that the Kotlin Toolchain is still in the alpha
phase, and we expect some things to change.

### Should I migrate my existing projects?

Understanding real-world scenarios is crucial for us to provide a better experience, so from our side we’d love
to hear about the challenges you may face porting existing projects. However, please understand that the project is
still in the experimental phase, and we cannot guarantee that all scenarios can be supported.

### How do I report a bug?

Please report problems to our [:jetbrains-youtrack: YouTrack issue tracker](https://youtrack.jetbrains.com/issues/KTC).
Since this project is in the experimental phase, we would also greatly appreciate feedback and suggestions regarding
the configuration experience – join our
[:material-slack: Slack channel](https://kotlinlang.slack.com/archives/C062WG3A7T8) for discussion.

### Why don’t you use Kotlin for the Kotlin Toolchain's configuration files?

Currently, we use YAML as a simple and readable markup language. It allows us to experiment with the UX and the IDE
support much faster. We’ll review the language choice as we proceed with the design and based on demand. The Kotlin DSL,
or a limited form thereof, is one of the possible options.

Having said that, we believe that the declarative approach to project configuration has significant advantages over the
imperative approach. Declarative configuration is easily toolable, recovery from errors is much easier, and
interpretation is much faster. These properties are critical for a good UX.

Our final language choice will be made based on the overall UX it provides.

### Why not simply improve Gradle?

We believe there is room to improve the project configuration experience and IDE support.
With the Kotlin Toolchain, we want to show you our design and get your feedback, as it will help us to decide which direction to take
the design.

At the same time, we are also [working with the Gradle team](https://blog.gradle.org/declarative-gradle) to improve
Gradle support in our IDEs and Gradle itself.

### What about Gradle extensibility and plugins?

We aim to support most of the Kotlin and Kotlin Multiplatform use cases out of the box and offer a reasonable level of
extensibility.

## Usage

### What are the requirements to use the Kotlin Toolchain?

The Kotlin CLI doesn't require any software preinstallation, except the Xcode toolchain if you want to
build iOS applications. See the [CLI instructions](cli/index.md).

We recommend using the latest [IntelliJ IDEA EAP](https://www.jetbrains.com/idea/nextversion/) to make the most out of
the Kotlin Toolchain. Our focus on the tooling and UX really pays off in IntelliJ IDEA. To learn about the required and optional
plugins in IntelliJ IDEA, see the [IDE setup instructions](getting-started/ide-setup.md).

### How do I create a new Kotlin project?

You have several options:

* Open IntelliJ IDEA and create a new Kotlin project with the Kotlin Toolchain

* Kick-start your project using one of the [examples]({{ examples_base_url }})

* Download Kotlin CLI by following the [CLI instructions](cli/index.md), and generate a project
  from a template using the `./kotlin init` command.

### How do I create a multi-module project in the Kotlin Toolchain?

See the documentation on the [project layout](user-guide/basics.md#project-layout).

### Is there an automated migration tool?

Yes, for Maven projects: the `./kotlin tool convert-project` command does the bulk of the conversion for you, on a
best-effort basis. See the [Migrating from Maven](getting-started/migrating-from-maven.md) guide for details.

For Gradle projects, there is no conversion tool at the moment. Gradle build scripts contain arbitrary code, which makes
it hard to define a proper automatic and deterministic conversion. However, AI agents are quite good at this, especially
with the [Kotlin Toolchain skills](https://github.com/singleton11/kotlin-toolchain-skills).

### Feature X is not yet supported, what can I do?

Please let us know about it! We're eager to hear what you're trying to do, because we plan to expand the list of
supported use cases based on demand.
Please submit your requests and suggestions in the
[:jetbrains-youtrack: YouTrack issue tracker](https://youtrack.jetbrains.com/issues/KTC) or join the
[:material-slack: Slack channel](https://kotlinlang.slack.com/archives/C062WG3A7T8) for discussions.

### Can I write a custom task or use a plugin?

Yes! The Kotlin Toolchain now includes a preview of a plugin system. See the dedicated [docs](user-guide/plugins/overview.md).


### docs/src/getting-started/ide-setup.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/getting-started/ide-setup.md
- HTML: https://kotlin-toolchain.org/dev/getting-started/ide-setup/

---
description: This page describes how to set up your IDE to work with the Kotlin Toolchain.
---
# IDE Setup

??? question "Do I need to use IntelliJ IDEA?"

    The Kotlin Toolchain includes a command line tool that stands on its own, so using IntelliJ IDEA is not required.
    If you prefer to work directly with the terminal or in another IDE, check out the [Kotlin CLI](../cli/index.md).

    However, to make the most out of the Kotlin Toolchain and its toolability, we recommend using IntelliJ IDEA.
    There are tons of diagnostics and quick fixes that make your life a bliss when working with the Kotlin Toolchain.

1. Preferably use the latest [:jetbrains-intellij-idea: IntelliJ IDEA EAP](https://www.jetbrains.com/idea/nextversion/).
   The best way to get the most recent IDE versions is by using the [:jetbrains-toolbox-app: Toolbox App](https://www.jetbrains.com/lp/toolbox/).

2. Make sure to install the [:jetbrains-amper: Kotlin Toolchain plugin](https://plugins.jetbrains.com/plugin/31850-kotlin-toolchain):

   ![](../images/ij-plugin.png)

3. [Optional] If you want to write code for :material-apple: Apple platforms or share code between several platforms,
   install the [:jetbrains-kotlin-multiplatform: Kotlin Multiplatform plugin](https://plugins.jetbrains.com/plugin/14936-kotlin-multiplatform).

4. [Optional] If you want to write some Android-specific code, also install the
   [:android-head-flat: Android plugin](https://plugins.jetbrains.com/plugin/22989-android).


### docs/src/getting-started/index.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/getting-started/index.md
- HTML: https://kotlin-toolchain.org/dev/getting-started/index/

---
description: "Ready to try the Kotlin Toolchain? Choose the right approach for you: examples, tutorial, user guide..."
---
# Getting started

Ready to try the Kotlin Toolchain? Choose the right approach for you:

<div class="grid cards" markdown>

-   :material-note-search: [Examples on GitHub]({{ examples_base_url }})

    ---

    Look at complete example projects, and get inspired.

-   :material-format-list-numbered: [Tutorial](tutorial.md)

    ---

    Create a project from the ground up, step-by-step.

-   :material-book-open-page-variant: [User guide](../user-guide/index.md)

    ---

    Learn about the Kotlin Toolchain concepts, or deepen your knowledge about specific topics.

-   :material-file-cog: Start from a template project

    ---

    Use `kotlin init` from the [CLI](../cli/index.md#installation), or create a new Kotlin project in IntelliJ IDEA.

</div>

!!! info "Good tooling rocks!"

    If you choose to write code on your machine, we recommend using IntelliJ IDEA to make the most out of the Kotlin Toolchain.
    Check our [IDE setup](ide-setup.md) page for more information.

### docs/src/getting-started/migrating-from-gradle.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/getting-started/migrating-from-gradle.md
- HTML: https://kotlin-toolchain.org/dev/getting-started/migrating-from-gradle/

---
description: |
  Migrate your Gradle project to the Kotlin Toolchain: learn how the concepts of a Gradle build — plugins, source
  sets, toolchains, compiler options, and test configuration — translate to the Kotlin Toolchain.
---

# Migrating from Gradle

This guide describes how to convert an existing Gradle project to the Kotlin Toolchain, with details on how specific
parts should be translated.

!!! tip "Have you tried AI?"

    Unlike for [Maven projects](migrating-from-maven.md), there is no deterministic conversion tool for Gradle builds.
    Gradle build scripts are arbitrary code, so a faithful automatic translation isn't possible in general.

    However, AI agents can be quite good for this sort of tasks. We recommend the
    [Kotlin Toolchain skills](https://github.com/singleton11/kotlin-toolchain-skills), which will make your agent handle
    this like a champ!

## Terminology

Here are some Gradle concepts and their Kotlin Toolchain equivalent:

| Gradle                                    | The Kotlin Toolchain                         |
|-------------------------------------------|----------------------------------------------|
| Build                                     | Project                                      |
| Root project                              | Root module                                  |
| Subproject                                | Module                                       |
| Convention plugins (simple configuration) | [Templates](../user-guide/templates.md)      |
| Plugins                                   | [Plugins](../user-guide/plugins/overview.md) |

You can learn more about the basic concepts of the Kotlin Toolchain in the [user guide](../user-guide/basics.md).

## Configuration files at a glance

| Gradle                                                    | The Kotlin Toolchain                                                                                                                     |
|-----------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `settings.gradle(.kts)`                                   | [`project.yaml`](../reference/project.md) — lists the modules of the project                                                             |
| `build.gradle(.kts)` (one per subproject)                 | [`module.yaml`](../reference/module.md) (one per module)                                                                                 |
| `gradle/libs.versions.toml`                               | `gradle/libs.versions.toml` or `libs.versions.toml`<br/>(the [same format](../user-guide/dependencies.md#library-catalogs) is supported) |
| `gradlew` / `gradlew.bat`<br/>`gradle-wrapper.properties` | The [`kotlin` wrapper scripts](../cli/provisioning.md)                                                                                   |
| `gradle.properties`                                       | No direct equivalent, all settings are in `module.yaml`                                                                                  |

## Conversion

Here is an overview of what this guide walks you through:

0. Add the `kotlin`/`kotlin.bat` wrappers
1. Create a `project.yaml` file listing your modules
2. Create Kotlin Toolchain templates from your Gradle convention plugins / `subprojects { ... }` blocks
3. Create local plugins if you have more complex logic
4. Convert your subprojects into modules (creating `module.yaml` files), applying the templates and plugins created above
5. Move the source files to the Kotlin Toolchain layout (or if you only have JVM modules, you can use the
   [Maven-like layout](../user-guide/advanced/maven-like-layout.md))
6. Run `./kotlin build` and `./kotlin test` to verify the migration
7. Cleanup the Gradle files

Let's dive in!

### Step 1: Install the Kotlin CLI wrappers

Like `gradlew`/`gradlew.bat`, the `kotlin`/`kotlin.bat` wrapper scripts are meant to be committed to your repository,
and they download everything they need on first use. See [Wrapper & provisioning](../cli/provisioning.md).

On your machine, we recommend [installing the Kotlin CLI "globally"](../cli/index.md#installation) (outside your project) to make it easier to create or
migrate projects. You can then generate the wrappers using:

```shell
kotlin update --create
```

!!! note "The wrapper is the source of truth"

    When you use the globally-installed Kotlin CLI, it
    [picks up the correct Kotlin Toolchain version](../cli/provisioning.md#project-local-version-detection) to use from your
    local `kotlin`/`kotlin.bat` wrapper.
    The IDE also needs the wrapper as a source of truth for the version to use, so they are required.

### Step 2: The project file

Create a `project.yaml` at the root of your project, next to `setting.gradle(.kts)`.

The `include(...)` calls from `settings.gradle(.kts)` become the `modules` list in `project.yaml`.
Gradle project paths use `:` as separator, while the Kotlin Toolchain uses real directory paths:

<div class="grid" markdown>
```kotlin title="settings.gradle.kts"
rootProject.name = "my-project"

include(":app")
include(":libs:lib1")
```

```yaml title="project.yaml"
modules:
  - app
  - libs/lib1
‎
```
</div>

!!! question "Why is it all red?"

    If you're in an IDE, you'll see errors on all modules right now, because these directories don't contain a
    `module.yaml` file yet. This is normal, we will create them later.

!!! note "Single-module projects"

    Single-module projects don't need a `project.yaml` file at all — a `module.yaml` alone is a valid project.
    That said, we still recommend using `project.yaml` for consistency with other projects, and because this file
    might become necessary for other reasons (like declaring local plugins).

### Step 3: Create templates for shared configuration

In Gradle, the common configuration shared between subprojects is usually placed in
[convention plugins](https://docs.gradle.org/current/userguide/implementing_gradle_plugins_convention.html)
(in `buildSrc` or `build-logic`), or in a `subprojects { ... }` block in the root `build.gradle(.kts)`.

In the Kotlin Toolchain, this is done using [templates](../user-guide/templates.md). files named `<name>.module-template.yaml` with the same
structure as `module.yaml`, applied where needed.

For details about how to convert which parts of your convention plugins or build scripts to templates, check the
[Migration reference](#migration-reference) below.

* For each convention plugin in `buildSrc` or `build-logic`, create a template file `<name>.module-template.yaml` (where
  `<name>` is your convention plugin's name).
* Do the same for each part of `subprojects` blocks that is applied conditionally (you'll have to choose a name).
* If you have unconditional config added to all subprojects via the `subprojects` block, create a
  `common.module-template.yaml` to hold this configuration.

You can place templates anywhere in your project tree, but it's easier to choose a single place to put all of them,
like a `templates` directory at the root of your project.

### Step 4: Convert custom plugins to Kotlin Toolchain plugins

If you have more complex custom logic in your project — custom tasks, code generation, verification —, check if their
functionality already exists in the Kotlin Toolchain as a built-in feature.
If not, you'll need to decide whether you want to set it aside, or convert it to a
[Kotlin Toolchain plugin](../user-guide/plugins/overview.md).

### Step 5: Migrate your subprojects

Each `build.gradle(.kts)` file needs to be translated to a `module.yaml` file.

#### Choose a product type

The first step is to choose a [product type](../user-guide/basics.md#product-type), which specifies what a given module
is meant to produce. This has no direct Gradle equivalent. In Gradle, this is understood through the set of plugins you
apply and the configuration in general.

| Gradle plugins                  | Kotlin Toolchain product type |
|---------------------------------|-------------------------------|
| `kotlin("multiplatform")`       | `kmp/lib`                     |
| `kotlin("jvm")`                 | `jvm/lib`                     |
| `kotlin("jvm")` + `application` | `jvm/app`                     |

??? question "Need a multiplatform app product type?"

    The Kotlin Toolchain doesn't allow building different application types from the same module.
    This should not occur in modern Gradle setup either, but it is possible.

    If you are in this situation, use `kmp/lib` as a product type for such a module and keep all your source code there.
    Then add more modules with application product types for each platform, and make them depend on this shared code.

#### Apply templates

Whenever a convention plugin was applied, apply instead the template that you created for it in Step 2:

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
plugins {
    id("myproject.publishing-conventions")
}
‎
```

```yaml title="module.yaml"
product: jvm/lib

apply:
  - //templates/publishing-conventions.module-template.yaml
```
</div>

#### Translate the rest

See the [Migration reference](#migration-reference) below to see how to convert other parts of your `build.gradle(.kts)`.

### Step 6: Source sets and file layout

Gradle organizes code into _source sets_. The Kotlin Toolchain has a similar approach, but the directories have different
names (and no per-language subdirectories):

For a JVM module, the mapping is:

| Gradle (Kotlin JVM)   | The Kotlin Toolchain |
|-----------------------|----------------------|
| `src/main/kotlin/`    | `src/`               |
| `src/main/java/`      | `src/`               |
| `src/main/resources/` | `resources/`         |
| `src/test/kotlin/`    | `test/`              |
| `src/test/resources/` | `testResources/`     |

??? tip "JVM-only modules can avoid moving files"

    Gradle's default JVM layout is the same as Maven's, so `jvm/app` and `jvm/lib` modules can add
    `layout: maven-like` to their `module.yaml` and keep the existing `src/main/kotlin`, `src/test/kotlin`, etc.
    directories as-is. See [Maven-like layout](../user-guide/advanced/maven-like-layout.md).
    There is no such option for multiplatform modules or custom `srcDir` configurations — those files need to move.

For a multiplatform module, each Kotlin source set maps to a source directory with an
[`@platform` qualifier](../user-guide/multiplatform.md#platform-qualifier):

| Gradle (KMP)        | The Kotlin Toolchain |
|--------------------------|----------------------|
| `src/commonMain/kotlin/`     | `src/`               |
| `src/jvmMain/kotlin/`        | `src@jvm/`           |
| `src/iosMain/kotlin/`        | `src@ios/`           |
| `src/iosArm64Main/kotlin/`   | `src@iosArm64/`      |
| `src/commonTest/kotlin/`     | `test/`              |
| `src/jvmTest/kotlin/`        | `test@jvm/`          |
| `src/commonMain/resources/`  | `resources/`         |
| `src/androidMain/resources/` | `resources@android/` |

The `@platform` qualifiers follow the same [default hierarchy](../user-guide/multiplatform.md#supported-platforms)
as KGP's default hierarchy template, with the same visibility rules as `dependsOn` relations between source sets:
code in `src@ios` sees declarations from `src`, `src@native`, and `src@apple`, and is shared between all iOS targets.
If you defined custom intermediate source sets in Gradle (custom `dependsOn` edges), use
[aliases](../user-guide/multiplatform.md#aliases) instead:

```yaml title="module.yaml"
aliases:
  - jvmAndAndroid: [ jvm, android ] # enables src@jvmAndAndroid, dependencies@jvmAndAndroid, etc.
```

Per-source-set dependencies map to qualified dependency sections: the `commonMain` dependencies go to
`dependencies:`, the `jvmMain` ones to `dependencies@jvm:`, and the `commonTest` ones to `test-dependencies:`.

### Step 7: Verify

Check that everything is in order by running `kotlin build` (to compile and link everything) and `kotlin test` to run the
tests. If everything is green, you can start cleaning up.

### Step 8: Cleanup

If you have a version catalog, move your `gradle/libs.versions.toml` to the root of the project. The Kotlin Toolchain
supports both locations, but the Gradle location is only supported to ease the migration. We recommend placing it at the
top level.

You can now remove your Gradle wrapper and configuration files.

## Everyday commands

| Gradle                          | The Kotlin Toolchain                               |
|---------------------------------|----------------------------------------------------|
| `./gradlew build`               | `kotlin build`                                   |
| `./gradlew run`                 | `kotlin run`                                     |
| `./gradlew test`                | `kotlin test`                                    |
| `./gradlew :app:test`           | `kotlin test -m app`                             |
| `./gradlew :app:dependencies`   | `kotlin show dependencies -m app`                |
| `./gradlew tasks`               | `kotlin --help` or `kotlin show commands`[^1]|
| `./gradlew publishToMavenLocal` | `kotlin publish mavenLocal`[^2]                  |
| `./gradlew clean`               | `kotlin clean`                                   |
| `./gradlew stop`                | The Kotlin Toolchain doesn't have a daemon to stop |

[^1]: The tasks in the Kotlin toolchain are internal. What you want to run is commands instead. You can use
`kotlin --help` to learn about built-in commands, or run `kotlin show commands` to show the custom commands from plugins.
[^2]: After setting up the [publishing configuration](../user-guide/publishing/libraries.md).

## Migration reference

This section contains information about how to translate some pieces of Gradle build scripts to the Kotlin Toolchain's
module file format. Use it to migrate:
* a `build.gradle(.kts)` build script to a `module.yaml` file
* a convention plugin to a `*.module-template.yaml` file

### Kotlin version

In Gradle, Kotlin support comes from the Kotlin Gradle plugin (KGP), which you apply and version explicitly in every
build script or convention plugin. In the Kotlin Toolchain, Kotlin support is built-in.

The Kotlin version doesn't have to be specified: a default Kotlin version will be used.
Note that this default is bumped on each Kotlin Toolchain release, so relying on the default can break your builds on
update. It is recommended to pin the version.

Example:

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
plugins {
    kotlin("jvm") version "2.4.10"
}
‎
‎
```

```yaml title="module.yaml"
product: jvm/lib

settings:
  kotlin:
    version: 2.4.10 #(1)!
```

1. Even though this may match the default version at the time of writing, it's usually more robust to specify the
   Kotlin version explicitly, to avoid breaking things when bumping the Kotlin Toolchain.

</div>

!!! tip "Tip: use a [template](../user-guide/templates.md) to share the Kotlin version setting."

### Kotlin platforms

If your module is multiplatform, set the `product.platforms` list to same list of targets as in Gradle's `kotlin { ... }` block:

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
plugins {
    kotlin("multiplatform") version "2.4.10"
}

kotlin {
    jvm()
    iosArm64()
    iosSimulatorArm64()
}
```

```yaml title="module.yaml"
product:
  type: kmp/lib
  platforms: [ jvm, iosArm64, iosSimulatorArm64 ]

settings:
  kotlin:
    version: 2.4.10
  ‎
  ‎
```

</div>

### JVM application main class

For [JVM applications](../user-guide/product-types/jvm-app.md), the **main class** is auto-detected if the `main` function
is in a file named `main.kt`. Otherwise, you have to set it explicitly with `settings.jvm.mainClass`.

Example (using the `maint.kt` convention):

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
plugins {
    kotlin("jvm") version "2.4.10"
    application
}

application {
    mainClass = "com.example.MainKt"
}
```

```yaml title="module.yaml"
product: jvm/app

settings:
  kotlin:
    version: 2.4.10

# auto-detected main class in main.kt
‎
```

</div>

Example (explicit main class):

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
plugins {
    kotlin("jvm") version "2.4.10"
    application
}

application {
    mainClass = "com.example.Foo"
}
```

```yaml title="module.yaml"
product: jvm/app

settings:
  jvm:
    mainClass: com.example.Foo
  kotlin:
    version: 2.4.10
‎
```

</div>

### Built-in frameworks and technologies

Some popular frameworks or technologies that require a Gradle plugin have a built-in equivalent in the Kotlin Toolchain:

* [Compose Multiplatform](../user-guide/builtin-tech/compose-multiplatform.md)
* [kotlinx.serialization](../user-guide/builtin-tech/kotlinx-serialization.md)
* [kotlinx.rpc](../user-guide/builtin-tech/kotlinx-rpc.md)
* [KSP](../user-guide/builtin-tech/ksp/index.md)
* [Ktor](../user-guide/builtin-tech/ktor.md)
* [Spring](../user-guide/builtin-tech/spring.md)
* [Lombok](../user-guide/builtin-tech/lombok.md)

Check out the relevant sections to see how they are configured in the Kotlin Toolchain.

Kotlin compiler plugins are also directly supported in the `setting.kotlin` section and don't require a plugin.
See the [compiler plugins section](../user-guide/advanced/kotlin-compiler-plugins.md) of user guide to learn how to use them.

### Dependencies

Gradle dependency configurations map to dependency [scopes and visibility attributes](../user-guide/dependencies.md#transitivity-and-scope):

| Gradle                                     | The Kotlin Toolchain                     | Config section      |
|--------------------------------------------|-------------------------------------------|---------------------|
| `implementation("group:artifact:1.0")`     | `- group:artifact:1.0`                    | `dependencies`      |
| `api("group:artifact:1.0")`                | `- group:artifact:1.0: exported`          | `dependencies`      |
| `compileOnly("group:artifact:1.0")`        | `- group:artifact:1.0: compile-only`      | `dependencies`      |
| `runtimeOnly("group:artifact:1.0")`        | `- group:artifact:1.0: runtime-only`      | `dependencies`      |
| `implementation(project(":libs:lib1"))`    | `- //libs/lib1`                           | `dependencies`      |
| `implementation(platform("g:bom:1.0"))`    | `- bom: g:bom:1.0`                        | `dependencies`      |
| `implementation(libs.ktor.client.core)`    | `- $libs.ktor.client.core`                | `dependencies`      |
| `testImplementation("group:artifact:1.0")` | `- group:artifact:1.0`                    | `test-dependencies` |

As with Gradle's `implementation`, dependencies are not part of the module's compile-time API by default:
mark a dependency as `exported` where you used `api(...)`.

If you use a [Gradle version catalog](https://docs.gradle.org/current/userguide/version_catalogs.html), you can keep
your `gradle/libs.versions.toml` file as-is (or move it to the project root): the Kotlin Toolchain reads the same
format and exposes it as the `$libs` catalog. Only the `[versions]` and `[libraries]` sections are used —
`[plugins]` doesn't apply, and `[bundles]` is not supported.
See [Library catalogs](../user-guide/dependencies.md#library-catalogs).

The `repositories { ... }` block maps to the `repositories:` list. Maven Central and Google's Maven repository are
configured by default, so most projects don't need this section at all.
See [Managing Maven repositories](../user-guide/dependencies.md#managing-maven-repositories).

### JDK provisioning

Gradle can provision JDKs through [Java toolchains](https://docs.gradle.org/current/userguide/toolchains.html), which
requires a toolchain resolver plugin (usually `foojay-resolver-convention`) in the settings script. The Kotlin
Toolchain provisions JDKs out of the box — no plugin required, and no JDK needs to be pre-installed on the machine:

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
        vendor = JvmVendorSpec.AZUL
    }
}
```

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 17
      distributions: [ zulu ] # optional
```

</div>

If nothing is configured, the Kotlin Toolchain uses a default JDK version (currently 25) from any distribution.
By default, it uses the JDK from `JAVA_HOME` if it matches the requirements, and downloads a matching JDK otherwise —
like Gradle's toolchain auto-detection and auto-download. This behavior can be adjusted with
[`settings.jvm.jdk.selectionMode`](../user-guide/advanced/jdk-provisioning.md#jdk-selection-mode):
use `javaHome` to forbid downloads (similar to `org.gradle.java.installations.auto-download=false`), or
`alwaysProvision` to ignore `JAVA_HOME` entirely for more reproducible builds.

Read more on the [JDK provisioning](../user-guide/advanced/jdk-provisioning.md) page.

### JVM source/target/release

In Gradle, keeping the bytecode compatibility consistent requires aligning several options:
`sourceCompatibility`/`targetCompatibility` or `options.release` for `javac`, and `jvmTarget` for the Kotlin
compiler. The Kotlin Toolchain replaces all of these with the single
[`settings.jvm.release`](../reference/module.md#settingsjvm) setting, which behaves like `javac`'s `--release`
option but applies to both compilers: it sets the target bytecode version for Kotlin and Java, restricts the
available JDK APIs, and limits the Java language constructs.

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

tasks.withType<JavaCompile>().configureEach {
    options.release = 17
}

kotlin {
    compilerOptions {
        jvmTarget = JvmTarget.JVM_17
    }
}
```

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 21 # compile using JDK 21...
    release: 17   # ...for code that must run on Java 17+
```

</div>

If `release` is not set, it defaults to the JDK version, so a plain module compiled with the default JDK 25 targets
Java 25.

Relatedly, `-parameters` (or KGP's `javaParameters`) is replaced by `settings.jvm.storeParameterNames: true`, which
covers both compilers at once.

### Compiler arguments

KGP's `compilerOptions { ... }` block maps to [`settings.kotlin`](../reference/module.md#settingskotlin).
Common options have dedicated settings, and anything else can be passed via `freeCompilerArgs`:

```kotlin title="build.gradle.kts"
kotlin {
    compilerOptions {
        languageVersion = KotlinVersion.KOTLIN_2_3
        allWarningsAsErrors = true
        progressiveMode = true
        optIn.add("kotlin.time.ExperimentalTime")
        freeCompilerArgs.add("-Xcontext-parameters")
    }
}
```

```yaml title="module.yaml"
settings:
  kotlin:
    languageVersion: 2.3
    allWarningsAsErrors: true
    progressiveMode: true
    optIns: [ kotlin.time.ExperimentalTime ]
    freeCompilerArgs: [ -Xcontext-parameters ]
```

Java compiler arguments (`options.compilerArgs`) map to `settings.java.freeCompilerArgs` in the same way.

Where you configured Kotlin compile tasks of a specific target in Gradle, use
[`@platform`-qualified settings](../user-guide/multiplatform.md#multiplatform-settings) instead, e.g.
`settings@jvm:`. Options that only apply to test compilations go into the `test-settings:` section.
Platform-specific and test settings are merged with the common ones according to the
[propagation rules](../user-guide/multiplatform.md#dependencysettings-propagation).

### JUnit Platform by default

In Gradle, running JUnit 5 tests requires opting in with `useJUnitPlatform()` and adding the test framework
dependencies. In the Kotlin Toolchain, the JUnit Platform is enabled out of the box on JVM and Android:
[`settings.junit`](../reference/module.md#settingsjunit) defaults to `junit-5`, and the
[`kotlin-test`](https://kotlinlang.org/api/latest/kotlin.test/) framework is preconfigured for each platform.
For a typical module, no test configuration is needed at all — put your tests in `test/` and run `./kotlin test`.

The test-task configuration from Gradle maps to [`settings.jvm.test`](../reference/module.md#settingsjvmtest):

<div class="grid" markdown>

```kotlin title="build.gradle.kts"
dependencies {
    testImplementation(kotlin("test"))
    testImplementation("io.mockk:mockk:1.14.3")
}

tasks.test {
    useJUnitPlatform()
    jvmArgs("-Xmx2g")
    systemProperty("java.awt.headless", "true")
    environment("MY_ENV_VAR", "value")
}
‎
```

```yaml title="module.yaml"
test-dependencies:
  # kotlin-test is already here by default
  - io.mockk:mockk:1.14.3

settings:
  jvm:
    test: #(1)!
      freeJvmArgs: [ -Xmx2g ]
      systemProperties:
        java.awt.headless: true
      extraEnvironment:
        MY_ENV_VAR: value
```

1. This section contains settings for the JVM that is launched to run the tests

</div>

Projects still on JUnit 4 can set `settings.junit: junit-4`, and `settings.junit: none` disables the automatic JUnit
setup entirely. Read more on the [Testing](../user-guide/testing.md) page.


### docs/src/getting-started/migrating-from-maven.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/getting-started/migrating-from-maven.md
- HTML: https://kotlin-toolchain.org/dev/getting-started/migrating-from-maven/

---
description: |
  Migrate your Maven project to the Kotlin Toolchain: run the semi-automated converter, understand the concept mapping, and learn
  what to do after the conversion.
---

# Migrating from Maven

This section describes how to convert an existing Maven project to the Kotlin Toolchain.

The Kotlin Toolchain provides a semi-automated tool to do the bulk of the conversion for you.
It works on a best-effort basis, so some projects require some additional tweaks
after the converter runs.

To run the migration tool, go to the root of your Maven project:

```bash

cd /path/to/your/maven/project

```

Install the [Kotlin CLI](../cli/index.md#installation):

--8<-- "includes/cli-install.md"

Then run:

```bash
kotlin tool convert-project
```

The path to your `pom.xml` can be provided explicitly via `--pom` argument. The `pom.xml` file is a starting point.
If it's a part of the reactor, all related modules are converted.

During the conversion, the tool puts the Kotlin Toolchain files into corresponding Maven modules's folders. If `project.yaml` or one of
the corresponding `module.yaml` files already exists, by default converter fails. To adjust this behavior,
`--overwrite-existing` flag can be used.

## How it works

### Project structure

The converter creates:

- `project.yaml` at the reactor root, with the list of modules
- `module.yaml` in every module directory, both in single-module projects and in multi-module reactor projects

All converted modules use `layout: maven-like`, so your existing `src/main/java`, `src/test/kotlin`, etc. directories
continue to work without moving any files. See [Maven-like layout](../user-guide/advanced/maven-like-layout.md)
for details.

### Dependencies

- **Reactor module dependencies** are converted to module dependencies (using the `//` notation, e.g., `- //my-lib`)
- **External dependencies** keep their Maven coordinates (`group:artifact:version`)
- **Parent POM BOMs** are automatically imported as `bom:` dependencies (including their transitive parents in order
  from the most root to the most nested)
- **Repositories** (including those inherited from parent POMs) are added to the `repositories` section.
- **Publishing coordinates** (`groupId`, `artifactId`, `version`) are extracted into `settings.publishing`.

### Maven plugin handling

The converter handles Maven plugins in two ways:

**Handled natively** — these plugins cover functionality that the Kotlin Toolchain provides out of the box.
For some of them, the converter extracts the relevant configuration into the Kotlin Toolchain settings:

| Maven plugin               | The Kotlin Toolchain settings                                                                                                      |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| `maven-compiler-plugin`    | `settings.jvm.release`, `settings.java.freeCompilerArgs`, `settings.java.annotationProcessing`, `settings.jvm.storeParameterNames` |
| `kotlin-maven-plugin`      | `settings.kotlin.*` (version, compiler plugins, args), `settings.jvm.release`                                                      |
| `spring-boot-maven-plugin` | `settings.springBoot`, `product: jvm/app`, `settings.jvm.mainClass`                                                                |
| `maven-surefire-plugin`    | `test-settings.jvm.freeJvmArgs`, `test-settings.jvm.extraEnvironment`, `test-settings.jvm.systemProperties`                        |

Others (`maven-jar-plugin`, `maven-clean-plugin`, `maven-install-plugin`, `maven-source-plugin`, etc.)
don't require any conversion because the Kotlin Toolchain handles their functionality out of the box.

**Unknown plugins** — all other plugins are downloaded, their descriptors are parsed, and each goal is added to a
`mavenPlugins` section with `enabled: false`. You can enable them selectively after the conversion.

For example, a project using `maven-enforcer-plugin` and `jacoco-maven-plugin` would produce:

```yaml title="module.yaml"
mavenPlugins:
  maven-enforcer-plugin.enforce:
    enabled: false
    configuration:
      rules: |-
        <rules>
          <requireJavaVersion>
            <version>17</version>
          </requireJavaVersion>
        </rules>
  jacoco-maven-plugin.prepare-agent:
    enabled: false
```

The `mavenPlugins` section allows you to run third-party Maven plugins directly in your Kotlin project.
However, not all plugins are guaranteed to work, so by default they are disabled. You can selectively enable
plugins you need by setting `enabled: true` in their configuration after the conversion.
Alternatively, you can run the converter with the `--enable-compatibility-plugins` flag to generate these plugins
already enabled, at the risk of issues from untested plugin configurations.

Please refer to the [Maven plugins](../user-guide/advanced/maven-plugins.md) section for more details.

## Dependency mapping

Maven dependency scopes map to the Kotlin Toolchain as follows:

| Maven scope         | The Kotlin Toolchain equivalent          | Config section      |
|---------------------|------------------------------------------|---------------------|
| `compile` (default) | `compile` + `runtime` + `exported: true` | `dependencies`      |
| `provided`          | `scope: compile-only`                    | `dependencies`      |
| `runtime`           | `scope: runtime-only`                    | `dependencies`      |
| `test`              | `compile` + `runtime`                    | `test-dependencies` |
| `system`            | Not supported                            | —                   |
| `import` (BOM)      | `bom:` prefix                            | `dependencies`      |

!!! note

    The converter marks all `compile`-scoped dependencies as `exported: true`. This is the safe default because
    Maven's `compile` scope makes dependencies transitively visible. After conversion, consider removing `exported`
    from implementation-only dependencies that are not part of your module's public API.
    See [When to use exported](../user-guide/dependencies.md#when-to-use-exported).

Example:

<div class="grid" markdown>

```xml title="pom.xml"

<dependencies>
    <dependency>
        <groupId>io.ktor</groupId>
        <artifactId>ktor-client-core</artifactId>
        <version>3.2.0</version>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <version>2.4.240</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.42</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.12.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

```yaml title="module.yaml"
dependencies:
  - io.ktor:ktor-client-core:3.2.0: exported
  - com.h2database:h2:2.4.240: runtime-only
  - org.projectlombok:lombok:1.18.42: compile-only

test-dependencies:
  - org.junit.jupiter:junit-jupiter:5.12.0
```

</div>

Read more about [Dependencies](../user-guide/dependencies.md).

## After the conversion

After the converter finishes, consider the following steps:

1. **Build and test.** Run `./kotlin build` and `./kotlin test` to verify the conversion.

2. **Review generated files.** Check `project.yaml` and each `module.yaml` for correctness.

3. **Review dependency visibility.** The converter marks all `compile`-scoped dependencies as `exported`.
   Remove `exported` from dependencies that are only used internally and are not part of the module's public API.

4. **Review the `mavenPlugins` section.** For unknown plugins:
    - Set `enabled: true` for plugins you actually need.
    - Remove entries for plugins you don't need.
    - Plugin coordinates are listed in `project.yaml` and can be cleaned up as well.

5. **Optional: create a library catalog.** Extract repeated dependency versions into a `libs.versions.toml` file.
   See [Library catalogs](../user-guide/dependencies.md#library-catalogs).

6. **Optional: switch to the standard Kotlin Toolchain layout.** The converter sets `layout: maven-like` to avoid moving files.
   If you want to adopt the [standard Kotlin Toolchain layout](../user-guide/basics.md#project-layout) later, move files from
   `src/main/kotlin/` to `src/` and from `src/test/kotlin/` to `test/`, then remove the `layout: maven-like` line.
   See [Maven-like layout](../user-guide/advanced/maven-like-layout.md).

## Limitations

The following Maven features are not handled by the converter and require manual migration:

- **Profiles** — The Kotlin Toolchain does not have an equivalent of Maven profiles. Build configuration can only vary
  [by platform](../user-guide/multiplatform.md).
- **Extensions**
- **Dependency exclusions**
- **Dependency classifiers**
- **Optional dependencies**
- **System-scoped dependencies**
- **Variable substitution** — values are inlined where possible. For dependencies, it's recommended to use a
  [library catalog](../user-guide/dependencies.md#library-catalogs).


### docs/src/getting-started/tutorial.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/getting-started/tutorial.md
- HTML: https://kotlin-toolchain.org/dev/getting-started/tutorial/

---
description: |
  Learn by doing with this step-by-step tutorial. Create a Hello World project from scratch, and
  make it more and more interesting until you turn it into a complete Compose multiplatform application.
---
# Tutorial

This tutorial gives a short introduction to the Kotlin Toolchain and shows how to create and configure a new project, step-by-step.
If you are looking for a detailed comprehensive documentation, check the [User guide](../user-guide/index.md) instead.

!!! tip "Before you start"

    The Kotlin Toolchain is designed with IDE support in mind, and much of the UX comes from the IDE.
    While the [Kotlin CLI](../cli/index.md) works well with any text editor, we recommend using
    :jetbrains-intellij-idea: IntelliJ IDEA[^1] to get the most out of Kotlin.

    That said, it is not required for this tutorial – there are no IDE-specific steps.

[^1]: Since the Kotlin Toolchain is moving fast, it's best to use the latest
      [IntelliJ IDEA EAP](https://www.jetbrains.com/idea/nextversion/) version.
      The best way to get the most recent IDE versions is by using the
      [:jetbrains-toolbox-app: Toolbox App](https://www.jetbrains.com/lp/toolbox/).
      Also, don't forget to install the [Kotlin Toolchain plugin](https://plugins.jetbrains.com/plugin/31850-kotlin-toolchain).

## Step 1. Hello, World

The first thing you’d want to try when getting familiar with a new tool is just a simple "Hello, World" application.
Here is what we do:

Create a `module.yaml` file at the root of your project:

```YAML title="module.yaml"
product: jvm/app
```

And add some code in the `src/` folder:

<div class="grid" markdown>
``` title="Project structure"  hl_lines="1 2"
├─ src/
│  ╰─ main.kt
╰─ module.yaml
```

```kotlin title="main.kt"
fun main() {
    println("Hello, World!")
}
```
</div>

You also need to add the Kotlin CLI wrapper scripts to your root project folder.

* If you're in IntelliJ IDEA, you can simply use the quick fix in `module.yaml` to "Configure the Kotlin Toolchain".
* If not, follow the [CLI installation instructions](./../cli/index.md#installation) to download them.

Your project should now look like this:
``` hl_lines="3 4"
├─ src/
│  ╰─ main.kt
├─ kotlin
├─ kotlin.bat
╰─ module.yaml
```

That’s it, we’ve just created a simple JVM application.

And since it’s a JVM project, you can add Java code. Java and Kotlin files can reside together,
no need to create separate Maven-like `java/` and `kotlin/` folders:

``` hl_lines="3"
├─ src/
│  ├─ main.kt
│  ╰─ JavaClass.java
├─ kotlin
├─ kotlin.bat
╰─ module.yaml
```

You can now build your application using `./kotlin build`, or run it using `./kotlin run`.

??? info "Run it directly from IntelliJ IDEA"

    If you're using IntelliJ IDEA, you can use the :intellij-run: Run icon in any of those places:

      * next to the `product: ` section in `module.yaml`:

      ![img.png](../images/ij-run-product.png)

      * next to the `main()` function in `main.kt`:

      ![](../images/ij-run-main.png)

      * in the main toolbar

!!! abstract "Related documentation"

    - [Project layout](../user-guide/basics.md#project-layout)
    - [Module file anatomy](../user-guide/basics.md#module-file-anatomy)
    - [Using the Kotlin CLI](../cli/index.md)

## Step 2. Add dependencies

Let's add a dependency on a Kotlin library using its Maven coordinates:

```YAML title="module.yaml" hl_lines="3 4"
product: jvm/app

dependencies:
  - org.jetbrains.kotlinx:kotlinx-datetime:0.6.2
```

We can now use this library in the `main.kt` file:

```kotlin
import kotlinx.datetime.*

fun main() {
    println("Hello, World!")
    println("It's ${Clock.System.now().toLocalDateTime(TimeZone.currentSystemDefault())} here")
}
```

!!! abstract "Related documentation: [Dependencies](../user-guide/dependencies.md)"

## Step 3. Add tests

Now let’s add some tests. The Kotlin Toolchain configures the testing framework automatically,
we only need to add some test code into the `test/` folder:

<div class="grid" markdown>
``` title="Project structure" hl_lines="3 4"
├─ src/
│  ╰─ ...
├─ test/
│  ╰─ MyTest.kt
├─ kotlin
├─ kotlin.bat
╰─ module.yaml
‎
```

```kotlin title="MyTest.kt"
import kotlin.test.*

class MyTest {
    @Test
    fun doTest() {
        assertTrue(true)
    }
}
```
</div>

To add test-specific dependencies, use the dedicated `test-dependencies` section.
This should be very familiar to Cargo, Flutter and Poetry users.
As an example, let's add the MockK library to the project:

```YAML title="module.yaml" hl_lines="6 7"
product: jvm/app

dependencies:
  - org.jetbrains.kotlinx:kotlinx-datetime:0.6.2

test-dependencies:
  - io.mockk:mockk:1.13.10
```

!!! example "Example: [JVM "Hello, World!"]({{ examples_base_url }}/jvm)"

!!! abstract "Related documentation: [Testing](../user-guide/testing.md)"

## Step 4. Configure Java and Kotlin

Another typical task is configuring compiler settings, such as language level etc. Here is how to do it:

```YAML title="module.yaml" hl_lines="9-13"
product: jvm/app

dependencies:
  - org.jetbrains.kotlinx:kotlinx-datetime:0.6.2

test-dependencies:
  - io.mockk:mockk:1.13.10

settings:
  kotlin:
    version: 2.2.21  # Set Kotlin compiler version to 2.2.21
  jvm:
    release: 17  # Set the minimum JVM version that the Kotlin and Java code should be compatible with.
```

!!! abstract "Related documentation: [Settings](../user-guide/basics.md#settings)"

## Step 5. Add a UI with Compose

Now, let's turn the example into a GUI application.
To do that we'll add the [Compose Multiplatform framework](https://github.com/JetBrains/compose-multiplatform).
It allows building plain JVM desktop apps, which are simple for now, and paves the way for turning multiplatform later.

Let's change our `module.yaml` to:
```YAML
product: jvm/app

dependencies:
  # ...other dependencies...

  # add Compose dependencies
  - $compose.foundation
  - $compose.material3
  - $compose.desktop.currentOs

settings:
  # ...other settings...

  # enable the Compose framework toolchain
  compose:
    enabled: true
```

!!! note

    The `$compose.*` dependencies are declared with a special reference syntax here.
    These are references to the Compose toolchain library catalog, and are available because we enabled the toolchain.
    Read more in the [Library catalogs](../user-guide/dependencies.md#library-catalogs) section.

We can then replace the contents of `main.kt` with the following code:

```kotlin
import androidx.compose.foundation.text.BasicText
import androidx.compose.ui.window.Window
import androidx.compose.ui.window.application

fun main() = application {
    Window(onCloseRequest = ::exitApplication) {
        BasicText("Hello, World!")
    }
}
```

Now we have a GUI application!

!!! example "Examples"

    - [Compose Desktop]({{ examples_base_url }}/compose-desktop)
    - [Compose Android]({{ examples_base_url }}/compose-android)
    - [Compose Multiplatform]({{ examples_base_url }}/compose-multiplatform)

!!! abstract "Related documentation: [Compose Multiplatform](../user-guide/builtin-tech/compose-multiplatform.md)"

## Step 6. Modularize

Let's split our project into a JVM application and a library module, with shared code that we are going to reuse later
when making the project multiplatform.

Our goal here is to separate our app into a `shared` library module and a `jvm-app` application module and reach the
following structure:
```
├─ jvm-app/
│  ├─ ...
│  ╰─ module.yaml
├─ shared/
│  ├─ ...
│  ╰─ module.yaml
├─ kotlin
├─ kotlin.bat
╰─ project.yaml
```

First let's move our current `src`, `test` and `module.yaml` files into a new `jvm-app` directory:
``` hl_lines="1-6"
├─ jvm-app/
│  ├─ src/
│  │  ╰─ main.kt
│  ├─ test/
│  │  ╰─ ...
│  ╰─ module.yaml
├─ kotlin
╰─ kotlin.bat
```

Add a `project.yaml` file in the root, next to the existing `kotlin` and `kotlin.bat` files, with the following content:

```yaml title="project.yaml"
modules:
  - ./jvm-app
  - ./shared
```

If you're using IntelliJ IDEA, you should see a warning that the `shared` module is missing, and you can automatically
create it from here. Otherwise, just create a new `shared` directory manually, with `src` and `test` directories, and
a `module.yaml` with the following content:

```YAML
product: jvm/lib

dependencies:
  - $compose.foundation: exported #(1)!
  - $compose.material3: exported
  - $compose.desktop.currentOs: exported

settings:
  compose:
    enabled: true
```

1. The `exported` keyword here means that the library exposes its dependencies to the dependent module's compilation.
   That module will therefore be able to use these dependencies in its code without depending on them.
   Read more about transitivity in the [Transitivity](../user-guide/dependencies.md#transitivity) section.

We can now change our `jvm-app/module.yaml` to depend on the `shared` module:

```yaml hl_lines="4"
product: jvm/app

dependencies:
  - //shared #(1)!

settings:
  compose:
    enabled: true
```

1. The dependency on the `shared` module is declared using a project-root-relative (`//`) path. Read more about module dependencies in the
   [Module dependencies](../user-guide/dependencies.md#module-dependencies) section.

Let's extract the common code into a new `shared/src/hello.kt` file:

```kotlin
import androidx.compose.foundation.text.BasicText
import androidx.compose.runtime.Composable

@Composable
fun sayHello() {
    BasicText("Hello, World!")
}
```

And re-use it in the `jvm-app/src/main.kt` file:

```kotlin hl_lines="6"
import androidx.compose.ui.window.Window
import androidx.compose.ui.window.application

fun main() = application {
    Window(onCloseRequest = ::exitApplication) {
        sayHello()
    }
}
```

We now have a multi-module project with some neatly extracted shared code.

!!! example "Example: [Compose Multiplatform]({{ examples_base_url }}/compose-multiplatform)"

!!! abstract "Related documentation"

    - [Project layout](../user-guide/basics.md#project-layout)
    - [Module dependencies](../user-guide/dependencies.md#module-dependencies)
    - [Dependency visibility and scope](../user-guide/dependencies.md#transitivity-and-scope)

## Step 7. Make the project multiplatform

So far we've been working with the JVM platform to create a desktop application.
Let's add an Android and an iOS application.
It will be straightforward, since we've already prepared a multi-module layout with a shared module that we can reuse.

Here is the project structure that we need:

```
├─ android-app/
│  ├─ src/
│  │  ├─ AndroidManifest.xml
│  │  ╰─ MainActivity.kt
│  ╰─ module.yaml
├─ ios-app/
│  ├─ src/
│  │  ├─ iosApp.swift
│  │  ╰─ ViewController.kt
│  ├─ module.yaml
│  ╰─ module.xcodeproj
├─ jvm-app/
│  ╰─ ...
├─ shared/
│  ╰─ ...
╰─ project.yaml
```

Remember to add the new modules into the `project.yaml` file:

```yaml hl_lines="2-3"
modules:
  - ./android-app
  - ./ios-app
  - ./jvm-app
  - ./shared
```

The new module files will look like this:

<div class="grid" markdown>
```yaml title="android-app/module.yaml"
product: android/app

dependencies:
  - //shared

settings:
  android:
    applicationId: com.example.app
  compose:
    enabled: true
```

```yaml title="ios-app/module.yaml"
product: ios/app

dependencies:
  - //shared

settings:
  compose:
    enabled: true
```
</div>

Let's update the `shared/module.yaml` to turn it into a Kotlin Multiplatform library by changing `jvm/lib` to `kmp/lib`,
and add the new platforms and a couple of additional dependencies for Android:

```yaml hl_lines="3 9-10 12-15"
product:
  type: kmp/lib
  platforms: [ jvm, android, iosArm64, iosSimulatorArm64 ]

dependencies:
  - $compose.foundation: exported
  - $compose.material3: exported

dependencies@jvm:
  - $compose.desktop.currentOs: exported

dependencies@android:
  # Compose integration with Android activities
  - androidx.activity:activity-compose:1.13.0: exported
  - androidx.appcompat:appcompat:1.7.1: exported

settings:
  compose:
    enabled: true
```

Note how we used the `dependencies@jvm:` and `dependencies@android:` sections to specify JVM- and Android-specific dependencies.
These dependencies will be added to the JVM and Android versions of the `shared` library correspondingly.
They will also be available for the `jvm-app` and `android-app` modules, since they depend on the `shared` module.
Read more about multiplatform configuration in the [Multiplatform modules](../user-guide/multiplatform.md) section.

Now, as we have the module structure, we need to add platform-specific application code to the Android and iOS modules.
Create a `MainActivity.kt` file in `android-app/src` with the following content:

```kotlin
package hello.world

import sayHello
import android.os.Bundle
import androidx.activity.compose.setContent
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            sayHello()
        }
    }
}
```

Next, create a `ViewController.kt` file in `ios-app/src`:

```kotlin
import sayHello
import androidx.compose.ui.window.ComposeUIViewController

fun ViewController() = ComposeUIViewController {
    sayHello()
}
```

And the last step, copy the [AndroidManifest.xml file from an example project]({{ examples_base_url }}/compose-multiplatform/android-app/src/AndroidManifest.xml)
into `android-app/src` folder, and the [iosApp.swift file]({{ examples_base_url }}/compose-multiplatform/ios-app/src/iosApp.swift) into the `ios-app/src`.
These files bind the Compose UI code with the native application entry points.

Make sure that your project structure looks like this:
``` hl_lines="3 8"
├─ android-app/
│  ├─ src/
│  │  ├─ AndroidManifest.xml
│  │  ╰─ MainActivity.kt
│  ╰─ module.yaml
├─ ios-app/
│  ├─ src/
│  │  ├─ iosApp.swift
│  │  ╰─ ViewController.kt
│  ╰─ module.yaml
├─ jvm-app/
├─ shared/
╰─ ...
```

Now you can build and run both apps using the corresponding IntelliJ IDEA run configurations, or use the CLI commands:
```shell
./kotlin run -m android-app
```
```shell
./kotlin run -m ios-app
```

!!! note

    After the first build, the Xcode project will appear beside the `module.yaml` in the `ios-app` module.
    It can be checked into the VCS and customized (e.g. _Team_ (`DEVELOPMENT_TEAM`) setting).
    See the [iOS application](../user-guide/product-types/ios-app.md) section to learn more about the Xcode ↔ the Kotlin Toolchain
    interoperability.

!!! example "Example: [Compose Multiplatform]({{ examples_base_url }}/compose-multiplatform)"

!!! abstract "Related documentation"

    - [multiplatform configuration](../user-guide/multiplatform.md)
    - [Compose](../user-guide/builtin-tech/compose-multiplatform.md)

## Step 8. Deduplicate common configuration

You might have noticed that there are some settings present in multiple `module.yaml` files.
To reduce duplication we can extract them into a template.

Let's create a couple of template files:

<div class="grid" markdown>
<div>
``` title="Project structure" hl_lines="9-10"
├─ android-app/
│  ╰─ ...
├─ ios-app/
│  ╰─ ...
├─ jvm-app/
│  ╰─ ...
├─ shared/
│  ╰─ ...
├─ compose.module-template.yaml
╰─ app.module-template.yaml
```
</div>
<div>
```yaml title="compose.module-template.yaml"
settings:
  compose:
    enabled: true
```

```yaml title="app.module-template.yaml"
dependencies:
  - //shared
```
</div>
</div>

Now we will apply these templates to our module files:

```yaml title="shared/module.yaml" hl_lines="5-6"
product:
  type: kmp/lib
  platforms: [ jvm, android, iosArm64, iosSimulatorArm64 ]

apply:
  - //compose.module-template.yaml

dependencies:
  - $compose.foundation: exported
  - $compose.material3: exported

dependencies@jvm:
  - $compose.desktop.currentOs

dependencies@android:
  # Compose integration with Android activities
  - androidx.activity:activity-compose:1.13.0: exported
  - androidx.appcompat:appcompat:1.7.1: exported
```

```yaml title="jvm-app/module.yaml"
product: jvm/app

apply:
  - //compose.module-template.yaml
  - //app.module-template.yaml
```

```yaml title="android-app/module.yaml"
product: android/app

apply:
  - //compose.module-template.yaml
  - //app.module-template.yaml

settings:
  android:
    applicationId: com.example.app
```

```yaml title="ios-app/module.yaml"
product: ios/app

apply:
  - //compose.module-template.yaml
  - //app.module-template.yaml
```

You can put all common dependencies and settings into the template. It's also possible to have multiple templates
for various typical configurations in the project.

!!! abstract "Related documentation: [Templates](../user-guide/templates.md)"

## Further steps

Check the [user guide](../user-guide/index.md) and explore [example projects]({{ examples_base_url }}).


### docs/src/index.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/index.md
- HTML: https://kotlin-toolchain.org/dev/

---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>

<h1>Kotlin Toolchain</h1>

<p class="tagline">
A unified entry point into Kotlin.
Build JVM, Android, iOS, multiplatform, and server-side
applications with a simple declarative configuration.
</p>

<div class="install-grid" markdown>

<div class="install-card" markdown>

### :octicons-terminal-16: Command Line

<div class="method-label">Install the CLI</div>

--8<-- "includes/cli-install.md"

<div class="method-label">Create your first project</div>

```shell
kotlin new
```

<div class="card-footer" markdown>
[:octicons-arrow-right-16: CLI documentation](cli/index.md)
</div>

</div>

<div class="install-card" markdown>

### :intellij-jetbrains: IntelliJ IDEA

Install the [Kotlin Toolchain plugin](https://plugins.jetbrains.com/plugin/31850-kotlin-toolchain/) in IntelliJ IDEA 2026.2.3+

**File → New → Project → Kotlin**

<img src="images/ij-new-kotlin-project-light.png#only-light" width="100%" alt="New Kotlin project in IntelliJ IDEA">
<img src="images/ij-new-kotlin-project-dark.png#only-dark" width="100%" alt="New Kotlin project in IntelliJ IDEA">

</div>

</div>

<div class="nav-buttons" markdown>

[Get started](getting-started/index.md){ .md-button }
[:material-book-open-page-variant: User Guide](user-guide/index.md){ .md-button }
[:material-github: Examples]({{ examples_base_url }}){ .md-button }

</div>
</div>

<div class="example-section" markdown>

## Minimal Configuration

=== "JVM Application"

    ```yaml title="module.yaml"
    product: jvm/app
    ```

    That's it. Toolchains, test framework, and everything you need — configured automatically.

=== "Compose Multiplatform"

    === ":material-apple: iOS"

        ```yaml title="ios-app/module.yaml"
        product: ios/app

        dependencies:
          - //shared

        settings:
          compose: enabled
        ```

    === ":material-android: Android"

        ```yaml title="android-app/module.yaml"
        product: android/app

        dependencies:
          - //shared

        settings:
          android:
            applicationId: com.example.app
          compose: enabled
        ```

    === ":material-laptop: Desktop"

        ```yaml title="desktop-app/module.yaml"
        product: jvm/app

        dependencies:
          - //shared

        settings:
          compose: enabled
        ```

    ```yaml title="shared/module.yaml"
    # Produce a shared library for the JVM, Android, and iOS platforms:
    product:
      type: kmp/lib
      platforms: [jvm, android, iosArm64, iosSimulatorArm64]

    # Shared Compose dependencies:
    dependencies:
      - $compose.foundation: exported
      - $compose.material3: exported
      - $kotlin.serialization.json

    # Android-only dependencies
    dependencies@android:
      # Android-specific integration with Compose
      - androidx.activity:activity-compose:1.13.0: exported
      - androidx.appcompat:appcompat:1.7.1: exported

    settings:
      # Enable Kotlin serialization
      kotlin:
        serialization: enabled

      # Enable the Compose Multiplatform framework
      compose: enabled
    ```

    Shared UI across Android, iOS, and desktop with a single codebase.

[:octicons-arrow-right-16: See more examples]({{ examples_base_url }}){ .md-button }

</div>

<div class="status-section" markdown>

The Kotlin Toolchain is [Alpha](https://kotlinlang.org/docs/components-stability.html#stability-levels-explained). We'd love your feedback!

[:jetbrains-youtrack: Report an issue](https://youtrack.jetbrains.com/newIssue?project=KTC){ .md-button }
[:material-slack: Join Slack](https://kotlinlang.slack.com/archives/C062WG3A7T8){ .md-button }

</div>

<div class="platforms-section" markdown>

:material-android: Android
· :material-apple: iOS
· :material-laptop: Desktop
· :material-server: Server
· :jetbrains-kotlin-multiplatform: Multiplatform
· :jetbrains-compose-multiplatform: Compose

</div>


### docs/src/reference/module.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/reference/module.md
- HTML: https://kotlin-toolchain.org/dev/reference/module/

---
description: An exhaustive reference of the module file format.
---
# Module file reference

## `aliases`

An alias can be used to share code, dependencies, and/or settings between a group of platforms that doesn't already
have a name (an exclusive common ancestor) in the default hierarchy. Aliases can be used as `@platform` qualifiers in the settings.

Read more in the [Multiplatform](../user-guide/multiplatform.md#aliases) section.

Example:

```yaml
# Create an alias to share code between JVM and Android platforms.
product:
  type: kmp/lib
  platforms: [ jvm, android, iosArm64, iosSimulatorArm64 ]

aliases:
  - jvmAndAndroid: [jvm, android]

# Dependencies for JVM and Android platforms:
dependencies@jvmAndAndroid:
  ...
```

## `apply`

The `apply` section lists the templates applied to the module.
Read more in the [Module templates](../user-guide/templates.md) section.

Use `- //<path>` to point at a template file. More on [`//`-notation](../user-guide/basics.md#path-notation).

Example:

```yaml
# Apply a `common.module-template.yaml` template to the module
product: jvm/app

apply:
  - //common.module-template.yaml
```

## `dependencies` and `test-dependencies`

The `dependencies` section defines the list of modules and libraries necessary to build the module.
Certain dependencies can also be exported as part of the module API.
Read more in the [Dependencies](../user-guide/dependencies.md) section.

The `test-dependencies` section defines the dependencies necessary to build and run tests of the module.
Read more in the [Testing](../user-guide/testing.md) section.

Supported dependency types:

| Item notation                                                       | Description                                                                                                                                                                          |
|---------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `- //<project path>`                                                | Dependency on [another module](../user-guide/dependencies.md#module-dependencies) in the codebase.                                                                                   |
| `- <groupId>:<artifactId>[:<version>[:<classifier>]][@<packaging>]` | Dependency on [a Kotlin or Java library](../user-guide/dependencies.md#external-maven-dependencies) in a Maven repository. The version, classifier, and packaging type are optional. |
| `- $<catalog.key>`                                                  | Dependency from [a dependency catalog](../user-guide/dependencies.md#library-catalogs).                                                                                              |
| `- bom: <groupId>:<artifactId>:<version>`                           | Dependency on [a BOM](../user-guide/dependencies.md#using-a-maven-bom).                                                                                                              |
| `- bom: $<catalog.key>`                                             | Dependency on [a BOM from a dependency catalog](../user-guide/dependencies.md#library-catalogs).                                                                                     |
| `- swiftPackage: ...`                                               | Dependency on a remote Swift package, only for [multiplatform modules with Apple platforms](../user-guide/dependencies.md#swiftpm-dependencies).                                     |
| `- localSwiftPackage: ...`                                          | Dependency on a local Swift package, only for [multiplatform modules with Apple platforms](../user-guide/dependencies.md#swiftpm-dependencies).                                      |

Each dependency (except BOM) has the following attributes:

| Attribute           | Default | Description                                                                                                                        |
|---------------------|---------|------------------------------------------------------------------------------------------------------------------------------------|
| `exported: boolean` | `false` | Whether a dependency should be [visible as a part of a published API](../user-guide/dependencies.md#transitivity-and-scope).       |
| `scope: enum`       | `all`   | When the dependency should be used. Read more about the [dependency scopes](../user-guide/dependencies.md#transitivity-and-scope). |

Available scopes:

| Scopes         | Description                                                                                                |
|----------------|------------------------------------------------------------------------------------------------------------|
| `all`          | The dependency is available during compilation and runtime.                                                |
| `compile-only` | The dependency is only available during compilation. This is a 'provided' dependency in Maven terminology. |
| `runtime-only` | The dependency is not available during compilation, but available during testing and running.              |

Examples:

```yaml
# Short form for the dependency attributes
dependencies:
  - io.ktor:ktor-client-core:2.2.0                   # Kotlin or Java dependency
  - org.postgresql:postgresql:42.3.3: runtime-only
  - //common-types: exported                         # Dependency on another module in the codebase
  - $compose.foundation                              # Dependency from the 'compose' catalog
  - bom: io.ktor:ktor-bom:2.2.0                      # Importing BOM
  - io.ktor:ktor-serialization-kotlinx-json          # Kotlin or Java dependency with a version resolved from BOM
```

```yaml
# Full form for the dependency attributes
dependencies:
  - io.ktor:ktor-client-core:2.2.0
  - //common-types:
      exported: true
      scope: all
  - org.postgresql:postgresql:42.3.3:
      exported: false
      scope: runtime-only
```

The `dependencies` section can also be [qualified with a platform](../user-guide/multiplatform.md#platform-qualifier):

```yaml
# Dependencies used to build the common part of the product
dependencies:
  - io.ktor:ktor-client-core:2.2.0

# Dependencies used to build the JVM part of the product
dependencies@jvm:
  - io.ktor:ktor-client-java:2.2.0
  - org.postgresql:postgresql:42.3.3: runtime-only
```

## `description`

An optional description of the module. This description supports Markdown formatting and can span multiple lines.

When writing multiline descriptions, the first line should act as a short summary that can stand on its own, like
commit messages. Only the first line is displayed by default in `./kotlin show modules`.

This description is used by the CLI and by IDEs to show information about the module.
For libraries, it is also used as a description in published metadata by default.

## `layout`

The `layout` defines the module file structure. Valid values:

* `default`: place your files in `src`, `test`, and `resources` directories
* `maven-like`: just like Maven (`src/main/kotlin`, `src/main/java`, `src/test/kotlin`, `src/main/resources`)

The default value is `default`.

!!! warning "The `maven-like` layout is only supported in modules with `jvm/app` or `jvm/lib` product type."

Examples:

```yaml
product: jvm/app

layout: maven-like

settings:
  # ...

```

## `mavenPlugins`

The `mavenPlugins` section enables and configures Maven plugin mojos from Maven plugins registered in the project's
`project.yaml` file. Read more in the [Maven plugins](../user-guide/advanced/maven-plugins.md) section.

!!! warning "This is a prototype that can be dropped at any time."

## `pluginInfo`

The `pluginInfo` section is only available if the `product.type` is `jvm/amper-plugin`.
It configures plugin-specific build settings.

| Attribute                 | Default                     | Description                                                                                                                                                                                     |
|---------------------------|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id: string`              | Module name                 | The ID that is used to refer to the plugin in the configuration files.                                                                                                                          |
| ~~`description: string`~~ | `null`                      | **Deprecated**. Use the plugin module's top-level `description` instead.                                                                                                                        |
| `settingsClass: string`   | `null` (no plugin settings) | The fully qualified name of the @Configurable-annotated interface to be used as plugin configuration. This interface can't come from a dependency, it must be declared in the source directory. |

## `plugins`

The `plugins` section enables and configures plugins registered in the project's `project.yaml` file, for this
particular module. Read more in the [Plugins](../user-guide/plugins/overview.md) section.

## `product`

The `product` section defines what should be produced out of the module.
Read more about the [product types](../user-guide/basics.md#product-type).

| Attribute              | Default               | Description                                 |
|------------------------|-----------------------|---------------------------------------------|
| `platforms: enum list` | (derived from `type`) | What platforms to generate the product for. |
| `type: enum`           | -                     | What type of product to generate.           |

Supported product types and platforms:

| Product Type       | Description                                                                              | Supported platforms                                   |
|--------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------|
| `android/app`      | An Android VM application.                                                               | `android`                                             |
| `ios/app`          | An iOS application.                                                                      | `iosArm64` (device)<br/>`iosSimulatorArm64` (simulator) |
| `js/app`           | A JavaScript application.                                                                | `js`                                                  |
| `jvm/amper-plugin` | A plugin for the Kotlin Toolchain (see [Plugins](../user-guide/plugins/quick-start.md)). | `jvm`                                                 |
| `jvm/app`          | A JVM application (console, desktop, server...).                                         | `jvm`                                                 |
| `jvm/lib`          | A JVM library that other modules can depend on.                                          | `jvm`                                                 |
| `kmp/lib`          | A reusable Kotlin Multiplatform library that other modules can depend on.                | any (the list must be specified explicitly)           |
| `linux/app`        | A native Linux application.                                                              | `linuxArm64`, `linuxX64`       |
| `macos/app`        | A native macOS application.                                                              | `macosArm64`<br/>~~`macosX64`~~ (deprecated)          |
| `wasm-js/app`      | A Wasm (JS) application.                                                                 | `wasmJs`                                              |
| `wasm-wasi/app`    | A Wasm (WASI) application.                                                               | `wasmWasi`                                            |
| `windows/app`      | A native Windows application.                                                            | `mingwX64`                                            |

Check the list of all [Kotlin Multiplatform targets](https://kotlinlang.org/docs/native-target-support.html) and the
level of their support.

!!! info "Apple Intel is being phased out"

    The `iosX64` (Intel iOS simulator) platform is not available for `ios/app`, only for `kmp/lib`.
    This platform will eventually be phased out (even though it's not deprecated yet), and Compose libraries already
    don't support it.

    The `macosX64` platform (Intel macs) is deprecated since Kotlin 2.3.20.

Examples:

```yaml title="Short form"
# Defaults to all supported platforms for the corresponding target
product: linux/app
```

```yaml title="Full form, explicitly specified platforms"
product:
  type: linux/app
  platforms: [ linuxX64, linuxArm64 ]
```

```yaml title="Multiplatform Library for JVM and Android platforms"
product:
  type: kmp/lib
  platforms: [ jvm, android ]
```

## `repositories`

The `repositories` section defines the list of repositories used to look up and download the module dependencies.
Read more about [Managing Maven repositories](../user-guide/dependencies.md#managing-maven-repositories).

| Attribute              | Default          | Description                                              |
|------------------------|------------------|----------------------------------------------------------|
| `credentials: object?` | `null`           | Credentials to connect to this repository (if needed).   |
| `id: string`           | (set from `url`) | The ID of the repository, used to reference it.          |
| `publish: boolean`     | `false`          | Whether this repository can be used to publish artifacts. |
| `resolve: boolean`     | `true`           | Whether this repository can be used to resolve artifacts. |
| `url: string`          | -                | The URL of the repository.                               |

Credentials support username/password authentication and have the following attributes:

| Attribute             | Description                                                                                       |
|-----------------------|---------------------------------------------------------------------------------------------------|
| `file: path`          | A relative path to a file with the credentials. Currently, only `*.property` files are supported. |
| `passwordKey: string` | A key in the file that holds the password.                                                        |
| `usernameKey: string` | A key in the file that holds the username.                                                        |

Examples:

```yaml title="Short form"
repositories:
  - https://repo.spring.io/ui/native/release #(1)!
  - https://jitpack.io
```

1. When using just a string, it is used as the `url` of the repository (and the `id` defaults to the url)

```yaml title="Full form"
repositories:
  - url: https://repo.spring.io/ui/native/release
  - id: jitpack
    url: https://jitpack.io
```

```yaml title="Specifying credentials"
repositories:
  - url: https://my.private.repository/
    credentials:
      file: ./local.properties
      usernameKey: my.private.repository.username
      passwordKey: my.private.repository.password
```

```yaml title="Using the local Maven repository"
repositories:
  - mavenLocal # special URL that points to ~/.m2/repository
```

## `settings` and `test-settings`

The `settings` section configures the toolchains used in the build process.

The `test-settings` section controls building and running the module tests.
Read more in the [Testing](../user-guide/testing.md) section.

### `settings.android`

`settings.android` configures the Android toolchain and platform.

| Attribute                     | Default                 | Description                                                                                                                                                                                                                                     |
|-------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `applicationId: string`       | (none; required for apps) |The ID for the application on a device and in the Google Play Store. It must not change across publications of the same application, choose wisely. If you need to change the package name for the generated `R` and `BuildConfig` classes, leave the `applicationId` untouched, and set the `namespace` explicitly. [Read more](https://developer.android.com/build/configure-app-module#set-application-id). |
| `namespace: string`           | (app: `applicationId`; lib: derived from `group` and `artifactId`) | A Kotlin or Java package name for the generated `R` and `BuildConfig` classes. For applications, defaults to the `applicationId`. [Read more](https://developer.android.com/build/configure-app-module#set-namespace).                                                                         |
| `compileSdk: object \| int`   | 37                      | The Android SDK version to compile the code against. The code can use only the Android APIs up to that API level. [Read more](https://developer.android.com/reference/tools/gradle-api/com/android/build/api/dsl/CommonExtension#compileSdk()). |
| `targetSdk: int`              | (set from `compileSdk`) | The target API level for the application. [Read more](https://developer.android.com/guide/topics/manifest/uses-sdk-element.html).                                                                                                               |
| `minSdk: int`                 | 24                      | Minimum API level needed to run the application. [Read more](https://developer.android.com/guide/topics/manifest/uses-sdk-element.html).                                                                                                        |
| `signing: object`             |                         | Android signing settings. [Read more](https://developer.android.com/studio/publish/app-signing).                                                                                                                                                |
| `versionCode: int`            | 1                       | Version code. [Read more](https://developer.android.com/studio/publish/versioning).                                                                                                                                                             |
| `versionName: string`         | `unspecified`           | Version name. [Read more](https://developer.android.com/studio/publish/versioning).                                                                                                                                                             |
| `resourcePackaging: object`   | (empty)                 | Configure how duplicate Java resources from dependencies are packaged in an Android app. See [Resolving duplicate Java resources](../user-guide/product-types/android-app.md#resolving-duplicate-java-resources).                               |
| `abiFilters: string list`     | (all ABIs)              | The Android ABIs to package native libraries for. When unset, all ABIs are packaged. See [Filtering native library ABIs](../user-guide/product-types/android-app.md#filtering-native-library-abis). |
| `parcelize: object \| string` | (disabled)              | Configure [Parcelize](https://developer.android.com/kotlin/parcelize).                                                                                                                                                                          |
| `desugaring: object \| string` | (disabled)            | Configure [core library desugaring](https://developer.android.com/studio/write/java8-support) to use Java 8+ APIs, such as `java.time`, on older Android versions.                                                                              |
| `buildToolsVersion: string`   | 37.0.0                  | Version of [SDK Build Tools](https://developer.android.com/tools/releases/build-tools) to use.                                                                                                                                                  |

#### `settings.android.compileSdk`

`settings.android.compileSdk` configures the Android SDK version used to compile the module. Use an API level directly as a shorthand, or use an object to configure the API level, minor API level, and SDK extension level.

| Attribute            | Default | Description                                                                                                                 |
|----------------------|---------|-----------------------------------------------------------------------------------------------------------------------------|
| `apiLevel: int`      | 37      | The Android API level to compile the project against.                                                                       |
| `minorApiLevel: int` | 0       | Minor API level of the Android API.                                                                                         |
| `sdkExtension: int?` | `null`  | Android SDK extension level to compile the project against. [Read more](https://developer.android.com/guide/sdk-extensions) |

```yaml title="Shorthand"
settings:
  android:
    compileSdk: 37
```

```yaml title="Full form"
settings:
  android:
    compileSdk:
      apiLevel: 37
      minorApiLevel: 1
      sdkExtension: 2
```

#### `settings.android.resourcePackaging`

`settings.android.resourcePackaging` configures how Java resources from dependencies are packaged in an Android app.
Use it to resolve duplicate-resource failures from `MergeJavaResWorkAction`.

| Attribute                 | Default | Description                                                                                       |
|---------------------------|---------|---------------------------------------------------------------------------------------------------|
| `excludes: string list`   | `[]`    | Glob patterns matching Java resources that should not be packaged in the APK.                     |
| `merges: string list`     | `[]`    | Glob patterns matching Java resources whose contents should be concatenated into one APK entry.   |
| `pickFirsts: string list` | `[]`    | Glob patterns matching Java resources for which only the first occurrence should be packaged.     |

```yaml title="Excluding a duplicated Java resource"
settings:
  android:
    resourcePackaging:
      excludes:
        - META-INF/versions/9/OSGI-INF/MANIFEST.MF
```

#### `settings.android.parcelize`

`settings.android.parcelize` configures [Parcelize](https://developer.android.com/kotlin/parcelize) for the Android
platform in the module. The value can be the simple `enabled` string, or an object with the following attributes:

| Attribute                            | Default | Description                                                                                                                                                                                                                                                                                                                                                                |
|--------------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled: boolean`                   | `false` | Whether to enable [Parcelize](https://developer.android.com/kotlin/parcelize). When enabled, an implementation of the `Parcelable` interface is automatically generated for classes annotated with `@Parcelize`.                                                                                                                                                           |
| `additionalAnnotations: string list` | `[]`    | The full-qualified names of additional annotations that should be considered as `@Parcelize`. This is useful if you need to annotate classes in common code shared between different platforms, where the real `@Parcelize` annotation is not available. In that case, create your own common annotation and add its fully-qualified name so that Parcelize recognizes it. |

```yaml title="Short form"
# Enables Parcelize to process @Parcelize-annotated classes
settings:
  android:
    parcelize: enabled
```

```yaml title="Custom annotation"
# Configures Parcelize to process a custom @com.example.MyCommonParcelize annotation
settings:
  android:
    parcelize:
      enabled: true
      additionalAnnotations: [ com.example.MyCommonParcelize ]
```

#### `settings.android.desugaring`

`settings.android.desugaring` configures [core library desugaring](https://developer.android.com/studio/write/java8-support),
which makes Java 8+ APIs, such as `java.time`, available on older Android versions. In libraries, enabling it also
declares this requirement for the applications that consume the library. The value can be the simple `enabled`
string, or an object with the following attributes:

| Attribute            | Default | Description |
|----------------------|---------|-------------|
| `enabled: boolean`   | `false` | Whether to enable core library desugaring. When enabled, Java 8+ APIs, such as `java.time`, can be used on Android versions that don't support them natively. |
| `library: string`    | `com.android.tools:desugar_jdk_libs:2.1.5` | The [desugar_jdk_libs](https://github.com/google/desugar_jdk_libs) library that provides implementations of the desugared APIs, as `groupId:artifactId[:version]` Maven coordinates or a catalog reference. The version is optional and defaults to the version shown in the Default column. See below for choosing the artifact and the version. |

**Choosing the `library`.** The artifact selects the set of the desugared APIs: the default `desugar_jdk_libs`
covers the commonly used ones, such as `java.time`, `desugar_jdk_libs_nio` extends it with `java.nio` APIs,
and `desugar_jdk_libs_minimal` includes the smallest set. The version can be omitted to use the default one.
[Read more](https://d.android.com/r/tools/api-desugaring-flavors).

The version determines which Java APIs are available on older Android devices:
newer releases of [desugar_jdk_libs](https://github.com/google/desugar_jdk_libs/blob/master/CHANGELOG.md)
include more of them. See also the [list of desugared APIs](https://developer.android.com/studio/write/java8-support-table).

* The **default version** is kept compatible with the Android Gradle plugin used by the toolchain and is a
  good choice in most cases.
* A **newer version** includes all APIs from the older releases. If a dependency asks for one, the build
  message names the minimal version to set.
* An **older version** is never required, includes fewer APIs, and makes sense only as a deliberate choice,
  such as a library keeping the requirement for its consumers low.

In libraries, the chosen library coordinates are also declared to the applications that consume the
library, so keeping the defaults is friendly to them as well.

```yaml title="Short form"
# Enables core library desugaring
settings:
  android:
    desugaring: enabled
```

```yaml title="Full form"
# Enables core library desugaring with a specific desugar_jdk_libs artifact and version
settings:
  android:
    desugaring:
      enabled: true
      library: com.android.tools:desugar_jdk_libs_nio:2.0.3
```

#### `settings.android.signing`

`settings.android.signing` configures signing of Android apps [Read more](https://developer.android.com/studio/publish/app-signing)


| Attribute              | Default                 | Description                                                                                            |
|------------------------|-------------------------|--------------------------------------------------------------------------------------------------------|
| `enabled: boolean`     | `false`                 | Whether signing enabled or not. [Read more](https://developer.android.com/studio/publish/app-signing). |
| `propertiesFile: path` | `./keystore.properties` | Location of properties file. [Read more](https://developer.android.com/studio/publish/app-signing).    |

### `settings.compose`

`settings.compose` configures the [Compose Multiplatform](https://www.jetbrains.com/lp/compose-multiplatform/)
framework. Read more about [Compose configuration](../user-guide/builtin-tech/compose-multiplatform.md).

| Attribute              | Default  | Description                                                    |
|------------------------|----------|----------------------------------------------------------------|
| `enabled: boolean`     | `false`  | Enable Compose runtime, dependencies and the compiler plugins. |
| `version: string`      | `1.13.0` | The Compose plugin version to use.                             |
| `resources: object`    |          | Compose Resources settings.                                    |
| `experimental: object` |          | Experimental Compose settings.                                 |

`settings.compose.resources` configures Compose Resources settings.

| Attribute                   | Default | Description                                                                                                                                                                            |
|-----------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `packageName: string`       | `""`    | A unique identifier for the resources in the current module. Used as package for the generated Res class and for isolating resources in the final artifact.                            |
| `exposedAccessors: boolean` | `false` | Whether the generated resources accessors should be exposed to other modules (public) or internal.                                                                                     |
| `nameOfResClass: string`    | `"Res"` | The name of the Kotlin object on which all the resource accessors are generated. `Res` by default. Can be customized to avoid name clashes when using resources from multiple modules. |

`settings.compose.experimental` configures experimental Compose features.

| Attribute           | Default | Description                               |
|---------------------|---------|-------------------------------------------|
| `hotReload: object` |         | Experimental Compose hot-reload settings. |

`settings.compose.experimental.hotReload` configures experimental hot reload (JVM only).

| Attribute         | Default | Description                                      |
|-------------------|---------|--------------------------------------------------|
| `version: string` | `1.3.0` | The Compose Hot Reload toolchain version to use. |

Examples:

```yaml title="Short form"
settings:
  compose: enabled
```

```yaml title="Full form"
settings:
  compose:
    enabled: true
    version: 1.12.2
```

```yaml title="Full form with resources configuration"
settings:
  compose:
    enabled: true
    version: 1.12.2
    resources:
      packageName: "com.example.myapp.resources"
      exposedAccessors: true
```

### `settings.java`

`settings.java` configures the Java language and the compiler.

| Attribute                       | Default | Description                                            |
|---------------------------------|---------|--------------------------------------------------------|
| `annotationProcessing: object`  |         | Java annotation processing settings                    |
| `compileIncrementally: boolean` | `false` | Enables incremental compilation for Java sources       |
| `freeCompilerArgs: string list` | `[]`    | Pass any compiler option directly to the Java compiler |

#### `settings.java.annotationProcessing`

`settings.java.annotationProcessing` configures Java annotation processing.

| Attribute               | Default | Description                                                                                                                    |
|-------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------|
| `processorOptions: map` | `{}`    | Options to pass to annotation processors                                                                                       |
| `processors: list`      | `[]`    | The list of annotation processors to use. Each item can be a path to a local module, a catalog reference, or maven coordinates |

Examples:

```yaml
settings:
  java:
    annotationProcessing:
      processors:
        - org.mapstruct:mapstruct-processor:1.6.3
```

```yaml title="Passing processor options"
settings:
  java:
    annotationProcessing:
      processors:
        - $libs.auto.service # using catalog reference
      processorOptions:
        debug: true
```

### `settings.junit`

`settings.junit` configures the JUnit test runner on the JVM and Android platforms. Read more
about [testing support](../user-guide/testing.md).

By default, JUnit 5 is used.

| Value     | Description                                                        |
|-----------|--------------------------------------------------------------------|
| `junit-5` | JUnit 5 dependencies and the test runner are configured (default). |
| `junit-4` | JUnit 4 dependencies and the test runner are configured.           |
| `none`    | JUnit is not automatically configured.                             |

### `settings.jvm`

`settings.jvm` configures the JVM platform-specific settings.

| Attribute                      | Default                                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------------|---------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `jdk: object`                  |                                                         | Defines requirements for the JDK to use. These requirements are used to validate `JAVA_HOME` or to provision a matching JDK automatically. See details below and the [JDK provisioning](../user-guide/advanced/jdk-provisioning.md) page.                                                                                                                                                                                                                      |
| `mainClass: string`            | [auto-detected](../user-guide/product-types/jvm-app.md) | (Only for `jvm/app` [product type](../user-guide/basics.md#product-type)) The fully-qualified name of the class used to run the application.                                                                                                                                                                                                                                                                                                                   |
| `release: enum`                | (set from `jdk.version`)                                | The minimum JVM release version that the code should be compatible with. This enforces compatibility on 3 levels. First, it is used as the target version for the bytecode generated from Kotlin and Java sources. Second, it limits the Java platform APIs available to Kotlin and Java sources. Third, it limits the Java language constructs in Java sources. If this is set to null, these constraints are not applied and the compiler defaults are used. |
| `runtimeClasspathMode: enum`   | `jars`                                                  | How the runtime classpath is constructed: `jars` (default) builds local module dependencies as jars; `classes` uses compiled classes for local modules on the runtime classpath.                                                                                                                                                                                                                                                                               |
| `storeParameterNames: boolean` | `false`                                                 | Enables storing formal parameter names of constructors and methods in the generated class files. These can later be accessed using reflection.                                                                                                                                                                                                                                                                                                                 |

#### `settings.jvm.jdk`

Configures how the Kotlin Toolchain selects or provisions a JDK for the module. If `JAVA_HOME` points to a suitable JDK, Kotlin Toolchain can use it; otherwise it can download a matching JDK via the Foojay Discovery API and cache it. See the [JDK provisioning](../user-guide/advanced/jdk-provisioning.md) page for a deep dive.

| Property               | Type        | Default                                    | Description                                                                                                                                                      |
|------------------------|-------------|--------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `version`              | int         | Kotlin Toolchain default JDK major version | Major JDK version to use (e.g., 8, 11, 17, 21, 25). Kotlin Toolchain prefers the latest update in that line.                                                     |
| `distributions`        | list<enum>? | `null` (accept all distributions)          | Allow‑list of acceptable JDK distributions (vendors). If `null`, any known distribution is acceptable.                                                           |
| `selectionMode`        | enum        | `auto`                                     | Strategy for choosing between `JAVA_HOME` and provisioning: `auto` \| `alwaysProvision`  \| `javaHome`.                                                          |
| `acknowledgedLicenses` | list<enum>  | `[]`                                       | Distributions that require a commercial license and which you explicitly acknowledge. If you restrict `distributions` to any paid vendor, you must list it here. |

Supported values for `distributions` and `acknowledgedLicenses`:

- `temurin` (Eclipse Temurin, a.k.a. Adoptium)
- `zulu` (Azul Zulu)
- `corretto` (Amazon Corretto)
- `jetbrains` (JetBrains Runtime)
- `oracleOpenJdk` (Oracle OpenJDK)
- `microsoft` (Microsoft)
- `dragonwell` (Alibaba Dragonwell)
- `liberica` (BellSoft Liberica)
- `sapMachine` (SapMachine)
- `semeru` (IBM Semeru Open Edition)
- `graalVM` (GraalVM Community Edition)
- `oracleGraalVM` (Oracle GraalVM; requires license)

Values for `selectionMode`:

- `auto` (default) — use `JAVA_HOME` if it matches the criteria; otherwise provision a JDK.
- `alwaysProvision` — ignore `JAVA_HOME` and always provision a matching JDK (download or reuse cached one).
- `javaHome` — require `JAVA_HOME` to match the criteria; fail if it does not. Provisioning is disabled.

!!! example "See examples in the [JDK provisioning section](../user-guide/advanced/jdk-provisioning.md#examples)."

#### `settings.jvm.test`

`settings.jvm.test` configures the test settings on the JVM and Android platforms.
Read more about [testing support](../user-guide/testing.md).

| Value                          | Default | Description                                   |
|--------------------------------|---------|-----------------------------------------------|
| `junitPlatformVersion: string` | 6.1.3   | The JUnit platform version used to run tests. |
| `extraEnvironment: map`        | `{}`    | Environment variables for the test process.   |
| `freeJvmArgs: string list`     | `[]`    | Free JVM arguments for the test process.      |
| `systemProperties: map`        | `{}`    | JVM system properties for the test process.   |

### `settings.kotlin`

`settings.kotlin` configures the Kotlin language and the compiler.

| Attribute                        | Default                       | Description                                                                                                                                                                       |
|----------------------------------|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `version: string`                | 2.4.10                        | The version of the Kotlin compiler and stdlib to use.                                                                                                                             |
| `allOpen: object`                |                               | Configure the [Kotlin all-open compiler plugin](https://kotlinlang.org/docs/all-open-plugin.html).                                                                                |
| `allWarningsAsErrors: boolean`   | `false`                       | Turn any warnings into a compilation error.                                                                                                                                       |
| `apiVersion: enum`               | (set from `languageVersion`)  | Allow using declarations only from the specified version of Kotlin bundled libraries.                                                                                             |
| `compileIncrementally: boolean`  | (enabled for Kotlin >= 2.4.0) | Whether Kotlin code should be compiled incrementally (only recompile what's necessary depending on the changes). For [native targets](https://kotlinlang.org/docs/native-target-support.html), this enables the Kotlin/Native compiler caches, which also make linking significantly faster by reusing the compiled native code of external dependencies across builds. Note that it currently only affects the linking of native binaries (compilation to klibs is always done as a whole), and only debug (non-optimized) binaries for targets whose compiler supports caching. Can be set per platform, for example under `settings@native`. |
| `compilerPlugins: object list`   | `[]`                          | Configure third-party Kotlin compiler plugins.                                                                                                                                    |
| `dataframe: object \| enum`      |                               | Configure the [Kotlin DataFrame compiler plugin](https://kotlin.github.io/dataframe/home.html).                                                                                   |
| `debug: boolean`                 | (enabled in debug variants)   | (Only for [native targets](https://kotlinlang.org/docs/native-target-support.html)) Enable emitting debug information.                                                            |
| `explicitApi: enum`              | `disable`                     | Enforce the [explicit API mode](https://kotlinlang.org/docs/whatsnew14.html#explicit-api-mode-for-library-authors) (`strict`, `warning`, or `disable`). Ignored for test sources. |
| `freeCompilerArgs: string list`  | `[]`                          | Pass any [compiler option](https://kotlinlang.org/docs/compiler-reference.html#compiler-options) directly.                                                                        |
| `jsPlainObjects: object \| enum` |                               | Enable the Kotlin JS-plain-objects compiler plugin.                                                                                                                               |
| `ksp: object`                    |                               | Configure [Kotlin Symbol Processing](../user-guide/builtin-tech/ksp/index.md).                                                                                                              |
| `languageVersion: enum`          | (major.minor from `version`)  | Provide source compatibility with the specified version of Kotlin.                                                                                                                |
| `linkerOptions: string list`     | `[]`                          | (Only for [native targets](https://kotlinlang.org/docs/native-target-support.html)) Additional arguments to pass to the linker during binary building.                            |
| `noArg: object`                  |                               | Configure the [Kotlin no-arg compiler plugin](https://kotlinlang.org/docs/no-arg-plugin.html).                                                                                    |
| `optIns: string list`            | `[]`                          | Enable usages of API that [requires opt-in](https://kotlinlang.org/docs/opt-in-requirements.html) with a requirement annotation with the given fully qualified name.              |
| `optimization: boolean`          | (enabled in release variants) | (Only for [native targets](https://kotlinlang.org/docs/native-target-support.html)) Enable compilation optimizations and produce a binary with better runtime performance.        |
| `powerAssert: object \| enum`    |                               | Configure the [Kotlin power-assert compiler plugin](https://kotlinlang.org/docs/power-assert.html).                                                                               |
| `progressiveMode: boolean`       | `false`                       | Enable the [progressive mode for the compiler](https://kotlinlang.org/docs/compiler-reference.html#progressive).                                                                  |
| `rpc: object \| enum`            |                               | Configure the [kotlinx.rpc compiler plugin](https://kotlin.github.io/kotlinx-rpc/).                                                                                               |
| `serialization: object \| enum`  |                               | Configure [Kotlin serialization](https://github.com/Kotlin/kotlinx.serialization).                                                                                                |
| `suppressWarnings: boolean`      | `false`                       | Suppress the compiler from displaying warnings during compilation.                                                                                                                |
| `verbose: boolean`               | `false`                       | Enable verbose logging output which includes details of the compilation process.                                                                                                  |

Examples:

```yaml title="Set Kotlin language version and opt-ins"
settings:
  kotlin:
    languageVersion: 2.3
    optIns: [ kotlin.io.path.ExperimentalPathApi ]
```

#### `settings.kotlin.allOpen`

`settings.kotlin.allOpen` configures the [Kotlin all-open compiler plugin](https://kotlinlang.org/docs/all-open-plugin.html),
which makes classes annotated with specific annotations open automatically without the explicit `open` keyword.

| Attribute                  | Default | Description                                                                                                    |
|----------------------------|---------|----------------------------------------------------------------------------------------------------------------|
| `enabled: boolean`         | `false` | Enable the Kotlin all-open compiler plugin                                                                     |
| `annotations: string list` | `[]`    | List of annotations that trigger open class/method generation                                                  |
| `presets: enum list`       | `[]`    | Predefined sets of annotations for common frameworks (available presets: `spring`, `micronaut`, and `quarkus`) |

Examples:

```yaml title="All-open with custom annotations"
settings:
  kotlin:
    allOpen:
      enabled: true
      annotations: [ com.example.MyOpen, com.example.MyFramework.Open ]
```

```yaml title="All-open with Spring preset"
settings:
  kotlin:
    allOpen:
      enabled: true
      presets: [ spring ]
```

#### `settings.kotlin.compilerPlugins`

`settings.kotlin.compilerPlugins` allows adding
[third-party compiler plugins](../user-guide/advanced/kotlin-compiler-plugins.md#third-party-compiler-plugins) to your
compilation.

| Attribute                      |      | Description                                                                                                                                                                                                                                                                                                                             |
|:-------------------------------|------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id: string`                   |      | The ID of this compiler plugin, used to pass options. It is defined by the `pluginId` property in the `CommandLineProcessor` implementation of the plugin. If the plugin is also implemented as a Gradle plugin, its ID can also be found in `getCompilerPluginId()` in the corresponding `KotlinCompilerPluginSupportPlugin` subclass. |
| `dependency: string`           |      | The compiler plugin dependency, in the form of `groupId:artifactId:version` Maven coordinates, or a catalog reference.                                                                                                                                                                                                                  |
| `options: map<string, string>` | `{}` | The options to pass to this compiler plugin, as a key-value map.                                                                                                                                                                                                                                                                        |

Check the [third-party compiler plugins](../user-guide/advanced/kotlin-compiler-plugins.md#third-party-compiler-plugins)
section for more information and examples.

#### `settings.kotlin.dataframe`

`settings.kotlin.dataframe` configures the [Kotlin DataFrame](https://kotlin.github.io/dataframe/home.html) compiler
plugin.

| Attribute          | Default      | Description                                        |
|--------------------|--------------|----------------------------------------------------|
| `enabled: boolean` | `false`      | Enable the Kotlin DataFrame compiler plugin        |
| `version: string`  | `1.0.0-rc02` | The version of the Kotlin DataFrame library to use |

#### `settings.kotlin.jsPlainObjects`

`settings.kotlin.jsPlainObjects` configures the [JS plain objects compiler plugin](https://kotlinlang.org/docs/js-plain-objects.html),
which lets you create and copy plain JS objects in a type-safe way.

| Attribute                     | Default | Description                                        |
|-------------------------------|---------|----------------------------------------------------|
| `enabled: boolean`            | `false` | Enable the Kotlin JS plain objects compiler plugin |

Check the dedicated [JS plain objects](../user-guide/advanced/kotlin-compiler-plugins.md#js-plain-objects) section for
more information.

#### `settings.kotlin.noArg`

`settings.kotlin.noArg` configures the [Kotlin no-arg compiler plugin](https://kotlinlang.org/docs/no-arg-plugin.html),
which generates no-arg constructors for classes with specific annotations.

| Attribute                     | Default | Description                                                                             |
|-------------------------------|---------|-----------------------------------------------------------------------------------------|
| `enabled: boolean`            | `false` | Enable the Kotlin no-arg compiler plugin                                                |
| `annotations: string list`    | `[]`    | List of annotations that trigger no-arg constructor generation                          |
| `invokeInitializers: boolean` | `false` | Whether to call initializers in the synthesized constructor                             |
| `presets: enum list`          | `[]`    | Predefined sets of annotations (currently only `jpa` preset for JPA entity annotations) |

Examples:

```yaml title="No-arg with JPA preset"
# Enable no-arg for JPA entities
settings:
  kotlin:
    noArg:
      enabled: true
      presets: [ jpa ]
```

```yaml title="No-arg with custom annotations"
settings:
  kotlin:
    noArg:
      enabled: true
      annotations: [ com.example.NoArg ]
      invokeInitializers: true
```

#### `settings.kotlin.ksp`

`settings.kotlin.ksp` configures the [Kotlin Symbol Processing mechanism](../user-guide/builtin-tech/ksp/index.md),
which allows processing Kotlin source code with custom processors (usually to generate extra code).

| Attribute                               | Default | Description                                                                                                              |
|-----------------------------------------|---------|--------------------------------------------------------------------------------------------------------------------------|
| `version: string`                       | `2.3.14` | The version of KSP to use                                                                                               |
| `processors: string list`               | `[]`    | The list of KSP processors to use. Each item can be a path to a local module, a catalog reference, or maven coordinates. |
| `processorOptions: map<string, string>` | `{}`    | Some options to pass to KSP processors. Refer to each processor documentation for details.                               |

#### `settings.kotlin.powerAssert`

`settings.kotlin.powerAssert` configures the [Kotlin power-assert compiler plugin](https://kotlinlang.org/docs/power-assert.html),
which enriches assertion failure messages with intermediate values.

| Attribute                 | Default           | Description                                                                                                                                             |
|---------------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled: boolean`        | `false`           | Enable the Kotlin power-assert compiler plugin                                                                                                          |
| `functions: string list`  | `[kotlin.assert]` | A list of fully-qualified function names that the Power-assert plugin should transform. If not specified, only `kotlin.assert()` calls are transformed. |

#### `settings.kotlin.rpc`

`settings.kotlin.rpc` configures the [kotlinx.rpc compiler plugin](https://kotlin.github.io/kotlinx-rpc/).

| Attribute                              | Default  | Description                                                                                                                                              |
|----------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled: boolean`                     | `false`  | Enable the kotlinx.rpc compiler plugin                                                                                                                   |
| `applyBom: boolean`                    | `true`   | Apply the kotlinx.rpc BOM to enforce dependency version alignment                                                                                        |
| `version: string`                      | `0.10.4` | The version of kotlinx.rpc to use                                                                                                                        |
| `annotationTypeSafetyEnabled: boolean` | `true`   | Controls `@Rpc` annotation type-safety compile-time checkers. Disabling is considered unsafe and is only needed when type-safety analysis fails on valid code. |

#### `settings.kotlin.serialization`

`settings.kotlin.serialization` configures [Kotlin serialization](https://github.com/Kotlin/kotlinx.serialization).
The value can be the simple `enabled` string, or an object with the following attributes:

| Attribute          | Default  | Description                                                                                                                                                                           |
|--------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled: boolean` | `false`  | Enable the `@Serializable` annotation processing, and add the core serialization library. When enabled, a built-in catalog for kotlinx.serialization format dependencies is provided. |
| `version: string`  | `1.13.0` | The version to use for the core serialization library and the serialization formats.                                                                                                  |

!!! warning

    The `serialization: json` shortcut and the `serialization.format` property are deprecated.
    Use `serialization: enabled` with catalog dependencies instead.

Examples:

```yaml title="Short form with the JSON format"
settings:
  kotlin:
    serialization: enabled

dependencies:
  - $kotlin.serialization.json
```

```yaml title="Multiple formats"
settings:
  kotlin:
    serialization: enabled

dependencies:
  - $kotlin.serialization.json
  - $kotlin.serialization.protobuf
```

```yaml title="Multiple formats and a specific version"
settings:
  kotlin:
    serialization:
      enabled: true
      version: 1.11.0

dependencies:
  - $kotlin.serialization.json
  - $kotlin.serialization.protobuf
```

### `settings.ktor`

`settings.ktor` configures the Ktor server framework.

| Attribute           | Default | Description                                                                                                          |
|---------------------|---------|----------------------------------------------------------------------------------------------------------------------|
| `enabled: boolean`  | `false` | Enable the Ktor server framework. This is just a convenience to generate library catalog entries for Ktor libraries. |
| `version: string`   | `3.6.2` | The Ktor version used for the BOM and in the generated library catalog entries                                       |
| `applyBom: boolean` | `true`  | Whether to apply the Ktor BOM                                                                                        |

Example:

```yaml
settings:
  ktor:
    enabled: true
    version: 2.3.2 # version customization
```

### `settings.lombok`

`settings.lombok` configures Lombok.

| Attribute          | Default   | Description                                         |
|--------------------|-----------|-----------------------------------------------------|
| `enabled: boolean` | `false`   | Enable Lombok                                       |
| `version: string`  | `1.18.48` | Lombok version for runtime and annotation processor |

Example:

```yaml
settings:
  lombok:
    enabled: true
```

### `settings.native`

`settings.native` configures settings specific to native applications.

| Attribute            | Default | Description                                                        |
|----------------------|---------|--------------------------------------------------------------------|
| `entryPoint: string` | `null`  | The fully-qualified name of the application's entry point function |

Example:

```yaml
# Configure native settings for the module
settings:
  native:
    entryPoint: com.example.MainKt.main
```

### `settings.publishing`

`settings.publishing` configures the publication of the module to Maven repositories.
Read more in the [Publishing libraries](../user-guide/publishing/libraries.md) guide.

| Attribute              | Default          | Description                                                                                                                                                                                                                                    |
|------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled: boolean`     | `false`          | Enables the publication of the module to Maven repositories (via `./kotlin publish`).                                                                                                                                                         |
| `group: string`        | `null`           | Group ID of the published Maven artifact.                                                                                                                                                                                                      |
| `version: string`      | `null`           | Version of the published Maven artifact.                                                                                                                                                                                                      |
| `artifactId: string`   | (module name)    | Base artifact ID of the published Maven artifacts (for multiplatform libraries, a suffix may be appended to distinguish artifacts from different platforms).                                                                                   |
| `pom: object`          |                  | Custom metadata to configure in the published `pom.xml` file.                                                                                                                                                                                  |
| `signArtifacts: boolean` | `false`        | If set to true, artifacts published to Maven repositories (except Maven Local) are signed with a private PGP signing key, and these signatures are published as extra artifacts. The key must be specified via the `KOTLIN_TOOLCHAIN_SIGNING_KEY` environment variable in the ASCII-armored format (and its passphrase, if any, via `KOTLIN_TOOLCHAIN_SIGNING_KEY_PASSPHRASE`). If the key contains several usable signing subkeys, the one to sign with must be specified via `KOTLIN_TOOLCHAIN_SIGNING_KEY_ID`. |
| `publishSources: boolean` | `false`       | If set to true, JARs with sources for each platform are published as extra artifacts.                                                                                                                                                          |
| `checksums: enum list` | `[md5, sha1]`    | The list of checksums to publish for each artifact (possible values: `md5`, `sha1`, `sha256`, `sha512`). By default, only the checksums required by Maven Central are published to reduce the number of files.                                 |
| `mavenCentral: object` | (disabled)       | Configures publication to Maven Central (via the Publish portal).                                                                                                                                                                              |

`settings.publishing.pom` configures custom metadata in the published `pom.xml` file. Most of it is required for
Maven Central publication, and is usually the same for the whole project, thus configured in a common template.

| Attribute                 | Default              | Description                                                                                                                              |
|---------------------------|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `name: string`            | (module name)        | A user-readable name for this module.                                                                                                    |
| `description: string`     | (module description) | A description for this module.                                                                                                           |
| `url: string`             | `null`               | The URL to the module's homepage in the POM metadata.                                                                                    |
| `licenses: object list`   | `[]`                 | The licenses that apply to this module. Each license has a `name` and a `url`.                                                           |
| `scm: object`             |                      | The source control management information for this module.                                                                               |
| `developers: object list` | `[]`                 | The developers working on this module. Each developer has a `name` (required), and optionally `id`, `url`, `email`, `organization`, and `organizationUrl`. |

`settings.publishing.pom.scm` describes the source control management information:

| Attribute                    | Default                    | Description                                                                                                                  |
|------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|
| `url: string`                | `null`                     | The URL to the repository hosting the source code of this module, e.g. `https://github.com/spring-projects/spring-boot.git`. |
| `connection: string`         | (`scm:git:` + the `url`)   | A URL with `scm:` scheme that Maven uses to connect to the version control system with _read_ access.                       |
| `developerConnection: string`| (`scm:git:` + the `url`)   | A URL with `scm:` scheme that Maven uses to connect to the version control system with _write_ access.                      |

`settings.publishing.mavenCentral` configures publication to Maven Central (via the Publish portal):

| Attribute                | Default  | Description                                                                                                                                                                                                                                                                                                                             |
|--------------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled: boolean`       | `false`  | Enables publication to Maven Central, which can then be triggered using `kotlin publish mavenCentral`.                                                                                                                                                                                                                                  |
| `publishingMode: enum`   | `manual` | Whether the publication should be fully automated, or pause for manual verification. With `manual`, the publication pauses after validation of the uploaded deployment bundle and awaits a manual trigger from the Central Portal UI. With `auto`, it automatically continues and publishes the deployment without manual intervention. |
| `notifyKlibsIo: boolean` | `false`  | Enables sending automatic notifications to [klibs.io](https://klibs.io) after successfully publishing to Maven Central. It sends the library's Maven coordinates, so the project can be listed on the platform without waiting for the regular Maven Central scan. Works with Kotlin Multiplatform library modules only.                |


### `settings.springBoot`

`settings.springBoot` configures the Spring Boot framework (JVM platform only).

| Attribute           | Default | Description                          |
|---------------------|---------|--------------------------------------|
| `enabled: boolean`  | `false` | Enable Spring Boot                   |
| `version: string`   | `4.1.1` | Spring Boot version                  |
| `applyBom: boolean` | `true`  | Whether to apply the Spring Boot BOM |

Example:

```yaml
settings:
  springBoot:
    enabled: true
    version: 3.1.0 # version customization
```


### docs/src/reference/project.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/reference/project.md
- HTML: https://kotlin-toolchain.org/dev/reference/project/

---
description: An exhaustive reference of the project file format.
---
# Project file reference

## `modules`

The `modules` section defines which modules are part of this Kotlin project.

Each list element must be the path to a module directory[^1], relative to the project root.
If a `module.yaml` is present in the project root, that root module is always included implicitly and doesn’t need to
be listed.

[^1]: That is, a directory that directly contains a `module.yaml`

Example:

```yaml
# include the `app` and `lib1` modules explicitly:
modules:
  - app
  - libs/lib1
```

!!! info "Sorting alphabetically is recommended"

    This reduces the chance of Git conflicts and makes it easier to visually locate a module in the list.

You can also use [glob patterns](https://en.wikipedia.org/wiki/Glob_(programming)) to include multiple module
directories at once. Only directories that contain a `module.yaml` file are taken into account:

```yaml
# include all direct subfolders in the `plugins` dir that contain `module.yaml` files:
modules:
  - plugins/*
```

Globs may contain the following special characters:

- `*` matches zero or more characters of a path name component without crossing directory boundaries
- `?` matches exactly one character of a path name component
- `[abc]` matches exactly one character of the given set (here `a`, `b`, or `c`). A dash (`-`) can be used to match a range, such as `[a-z]`. A leading `!` negates the set: `[!abc]` matches exactly one character that is *not* in the given set.
- `{a,b}` matches one of the comma-separated subpatterns given in the braces (here `a` or `b`)

!!! failure "Using `**` to recursively match directories at multiple depth levels is not supported."

!!! info "No `//` in `modules:`"
    Values in the `modules` list are path globs relative to the project root.
    Prefixing them with `//` is neither supported nor necessary.

## `plugins`

The `plugins` section lists plugin dependencies that should be made available to project modules.
Listing a plugin here does not enable it by itself; it only makes it available so that modules can opt in (by enabling
the plugin).

A plugin module referenced here must also be included in the project's [`modules`](#modules) list, otherwise an error
is reported.

Example:
```yaml
plugins:
  - //my-plugin
  - //plugins/my-another-plugin
```

!!! info
    Currently, only dependencies on **local** plugin modules are supported here (the Kotlin Toolchain doesn't support publishing
    plugins yet).
    Entries use the same notation as [module dependencies](../user-guide/dependencies.md#module-dependencies).

To enable and configure a plugin for a specific module, use the `plugins` block in that module:

```yaml title="app/module.yaml"
plugins:
  my-plugin:
    enabled: true
    # plugin-specific settings here
```

Learn more about the [plugin structure](../user-guide/plugins/topics/structure.md).

### docs/src/user-guide/advanced/java-annotation-processing.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/advanced/java-annotation-processing.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/advanced/java-annotation-processing/

---
description: This page describes how to add java annotation processors to your module.
---
# Java annotation processing

To add java annotation processors to your module, add their maven coordinates to the
`settings.java.annotationProcessing.processors` list:

```yaml
settings:
  java:
    annotationProcessing:
      processors:
        - org.mapstruct:mapstruct-processor:1.6.3
```

This option is only available for java or android modules (it's a platform-specific).

As with KSP, it's possible to reference a local Kotlin module as a processor. See the
[KSP section](../builtin-tech/ksp/index.md#using-your-own-local-ksp-processor) for more information. Using library catalog entry is also supported.

Some annotation processors can be customized by passing options.
You can pass these options using the `processorOptions` map:

```yaml
settings:
  java:
    annotationProcessing:
      processors:
        - $libs.auto.service # using catalog reference
      processorOptions:
        debug: true
```


### docs/src/user-guide/advanced/jdk-provisioning.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/advanced/jdk-provisioning.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/advanced/jdk-provisioning/

---
description: |
  Our philosophy is that you should be able to run your project without manually installing anything on your machine,
  setting `JAVA_HOME`, or configuring anything. This is why the Kotlin Toolchain is able to provision a JDK automatically for you.
  This page describes how this can be configured to suit your needs.
---
# JDK provisioning

The Kotlin Toolchain needs a JDK (Java Development Kit) for various things in your project:

* compile Kotlin and Java sources
* run tests
* run JVM apps
* run a delegated Gradle build for Android bytecode processing
* ...and more

Our philosophy is that you should be able to run your project without manually installing anything on your machine,
setting `JAVA_HOME`, or configuring anything. This is why the Kotlin Toolchain is able to provision a JDK automatically for you.

For many projects, it is important to be able to control the JDK version and sometimes even the distribution.
This page describes how this can be configured.

## Default behavior

By default, the Kotlin Toolchain doesn't constrain the JDK distribution, but it expects a specific major version: **currently 25**.

Since the default [selectionMode](#jdk-selection-mode) is `auto`, the Kotlin Toolchain will look for a JDK 25 in
`JAVA_HOME`, and if not found, will provision one.

## JDK requirements

The Kotlin Toolchain will always use a JDK that matches the requirements you configure in your module file, if it can't, the build
will fail.
Even if nothing is explicitly configured, the Kotlin Toolchain will provision a JDK that matches the default requirements, or fail.

You can currently customize 2 criteria:

* the **major version** (e.g., 11, 21, 25)
* the acceptable **distributions** (e.g., Temurin, Zulu)

Here is how it looks:

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 21  # major JDK version
      distributions: [temurin, zulu]  # optional allowlist of distributions (accept all if omitted)
```

??? question "Can I use an exact JDK version, like `17.0.2+8`?"

    Yes, but not via the provisioning settings. It is unclear how to reliably work with such a configuration, because
    exact versions/patches differ between vendors and even between OSes for the same vendor.

    If you want to control the exact version, you can use the `JAVA_HOME` environment variable to point to a specific
    JDK, and make sure the JDK requirement settings match this JDK. You can also disable the provisioning by setting
    `settings.jvm.jdk.selectionMode: javaHome` to ensure `JAVA_HOME` is used, and not a fallback. Read below about how
    the JDK discovery works.

??? question "Why a list of distributions?"

    Some vendors don’t publish all versions of their distributions on all platforms.
    Because of this, even if you have a preference for one JDK distribution, you may have to accept another one as
    fallback so that other developers can work on platforms that your preferred JDK doesn't support.

    For example, Amazon Corretto doesn't support Windows ARM64 machines at the moment, so you might want to set a
    fallback to Microsoft's JDK for this case:

    ```yaml
    settings:
      jvm:
        jdk:
          distributions: [corretto, microsoft]
    ```

## JDK selection mode

Based on the requirements we've seen above, the Kotlin Toolchain will make sure that a matching JDK is available for the build.

There are 3 ways it can do this, which you can choose from via `settings.jvm.jdk.selectionMode`:

* `auto` (default): the Kotlin Toolchain will use the JDK from `JAVA_HOME` if it matches the requirements, otherwise it will
  provision a JDK.
* `alwaysProvision`: the Kotlin Toolchain will always provision a JDK, even if `JAVA_HOME` matches the requirements.
  This setting improves the consistency between builds across machines.
* `javaHome`: the Kotlin Toolchain will exclusively use `JAVA_HOME`, and thus fail the build if `JAVA_HOME` does not match the
  requirements. In this mode, auto-provisioning is effectively disabled.

### How requirements are checked

When the Kotlin Toolchain is configured to attempt using `JAVA_HOME`, it reads the `release` file present in all modern JDKs, which
contains the JDK version and vendor. From that file, the Kotlin Toolchain checks that the major version matches the requested one, and
that the vendor is in the allowed `distributions`.

If the `release` file is not present (for instance, in an old JDK), the requirements are considered unsatisfied, and
the consequence depends on the selection mode (in `auto` mode, the Kotlin Toolchain will provision a JDK; in `javaHome` mode, the
build will fail).

## Provisioning mechanism

When the Kotlin Toolchain decides to provision a JDK, it fetches metadata about JDKs, and finds the latest available JDK for the
requested major version on your current OS/architecture, for each of the accepted distributions (if specified).

Among all JDKs found, the Kotlin Toolchain will prefer the distribution that appears first in `settings.jvm.jdk.distributions` or in
the default list. The default list is ordered this way:

- Eclipse Temurin, a.k.a. Adoptium
- Azul Zulu
- Amazon Corretto
- JetBrains Runtime
- Oracle OpenJDK
- Microsoft
- Alibaba Dragonwell
- BellSoft Liberica
- SapMachine
- IBM Semeru Open Edition
- GraalVM Community Edition
- Oracle GraalVM (:warning: requires license)

## Licensing

Some JDK vendors require a commercial license for using some of their distributions in production.
The Kotlin Toolchain will let you know if you're trying to use such a distribution, and won't let you do it by accident.

If you want to use the Kotlin Toolchain with such a distribution, you must make sure you understand the terms of the license, and have
the appropriate contracts or agreements with the vendor.

If you do, acknowledge the license by adding the distribution name to `settings.jvm.jdk.acknowledgedLicenses` (see
examples below).

## Examples

### Specific major version

With the following configuration, the Kotlin Toolchain will use the `JAVA_HOME` JDK if it's any JDK 17.
If not, it will find the latest patch of JDK 17 in the first distribution of the default list, which means it will find
Temurin 17 (at least at the time of writing, when Temurin 17 is still available).

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 17
      distributions: [temurin, zulu]
```

### Limited distributions

With the following configuration, the Kotlin Toolchain will use the `JAVA_HOME` JDK if it's Amazon Corretto or Microsoft JDK 21.
If not, provision the latest patch of Amazon Corretto 21, or fall back to Microsoft 21 if not found (for example on a
Windows ARM64 machine).

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 21
      distributions: [corretto, microsoft]
```

### One specific commercial distribution

Require Oracle GraalVM 21 and acknowledge its license. Find it in `JAVA_HOME` or provision it if `JAVA_HOME` is not
suitable.

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 21
      distributions: [oracleGraalVM]
      acknowledgedLicenses: [oracleGraalVM]
```

### One specific full JDK version

Manually place a specific build of Oracle GraalVM for JDK 21 in `JAVA_HOME`, and ensure the Kotlin Toolchain uses it:

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 21
      distributions: [oracleGraalVM]
      selectionMode: javaHome # (1)!
      acknowledgedLicenses: [oracleGraalVM] # (2)!
```

1.   Ensures the Kotlin Toolchain never provisions another JDK, just fail if the machine is misconfigured
2.   Tell the Kotlin Toolchain that we know about Oracle GraalVM's commercial license and accept it

### Ignoring `JAVA_HOME`

Always use a Corretto 21 from the Kotlin Toolchain-managed cache (provision it the first time), regardless of
`JAVA_HOME`.

```yaml title="module.yaml"
settings:
  jvm:
    jdk:
      version: 21
      distributions: [corretto]
      selectionMode: alwaysProvision
```


### docs/src/user-guide/advanced/kotlin-compiler-plugins.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/advanced/kotlin-compiler-plugins.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/advanced/kotlin-compiler-plugins/

---
description: This page describes how to add Kotlin compiler plugins to your module.
---
# Kotlin compiler plugins

Compiler plugins are a powerful feature of Kotlin that allow extending the language with new features.

## Built-in compiler plugins

JetBrains provides a handful of first-party compiler plugins, and some of them are supported in the Kotlin Toolchain as first-class
citizens. Check the sections below for more information about each plugin.

### All-open

The [All-open](https://kotlinlang.org/docs/all-open-plugin.html) compiler plugin allows you to mark entire groups of
classes as `open` automatically, without having to mark each class with the `open` keyword in your sources.

To enable All-open, add the following configuration to your module file:

```yaml
settings:
  kotlin:
    allOpen:
      enabled: true
      annotations: # (1)!
        - org.springframework.context.annotation.Configuration
        - org.springframework.stereotype.Service
        - org.springframework.stereotype.Component
        - org.springframework.stereotype.Controller
        - ...
```

1.   Lists the annotations that mark classes as open.

Or you can use one of the preconfigured presets that contain all-open annotations related to specific frameworks:

```yaml
settings:
  kotlin:
    allOpen:
      enabled: true
      presets:
        - spring
        - micronaut
```

!!! success "Already covered by the [Spring Boot support](../builtin-tech/spring.md)"

    The All-open plugin is invaluable for Spring projects, because Spring needs to create proxy classes that extend
    the original classes. This is why using `springBoot: enabled` automatically enables the All-open plugin with the
    Spring preset.

### Compose

The Compose compiler plugin is covered in the mode general
[Compose Multiplatform](../builtin-tech/compose-multiplatform.md) section.

### JS Plain Objects

The [JS plain objects](https://kotlinlang.org/docs/js-plain-objects.html) lets you create and copy plain JS objects in
a type-safe way.

To enable this plugin, add the following configuration to your module file:

```yaml
settings:
  kotlin:
    jsPlainObjects: enabled
```

Then, simply annotate your `external interface` with `@JsPlainObject`, and you'll be able to use the generated
factory function and copy function.

Read more in the [JS Plain Objects](https://kotlinlang.org/docs/js-plain-objects.html) documentation on the Kotlinlang
website.

### Kotlinx Serialization

The Kotlinx Serialization compiler plugin is covered in the more general
[Kotlinx Serialization](../builtin-tech/kotlinx-serialization.md) section.

### Kotlinx RPC

The Kotlinx RPC compiler plugin is covered in the more general
[Kotlinx RPC](../builtin-tech/kotlinx-rpc.md) section.

### Lombok

The Lombok compiler plugin is covered in the more general [Lombok](../builtin-tech/lombok.md) section.

### No-arg

The [No-arg](https://kotlinlang.org/docs/no-arg-plugin.html) compiler plugin automatically generates a no-arg
constructor for all classes marked with the configured annotations.

To enable [No-arg](https://kotlinlang.org/docs/no-arg-plugin.html), add the following configuration:

```yaml
settings:
  kotlin:
    noArg:
      enabled: true
      annotations:
        - jakarta.persistence.Entity
        - ...
```

Or you can use one of the preconfigured presets that contain no-arg annotations related to specific frameworks:

```yaml
settings:
  kotlin:
    noArg:
      enabled: true
      presets:
        - jpa
```

### Parcelize

The Parcelize compiler plugin is covered in the [Android](../product-types/android-app.md) section.

### Power Assert

The [Power Assert](https://kotlinlang.org/docs/power-assert.html) compiler plugin enhances the output of failed
assertions with additional information about the values of variables and expressions:

```
Incorrect length
assert(hello.length == world.substring(1, 4).length) { "Incorrect length" }
       |     |      |  |     |               |
       |     |      |  |     |               3
       |     |      |  |     orl
       |     |      |  world!
       |     |      false
       |     5
       Hello
```

To enable Power Assert, add the following configuration:

```yaml
settings:
  kotlin:
    powerAssert: enabled
```

By default, Power Assert is enabled for `kotlin.assert` function. You can enable it for other functions as well:

```yaml
settings:
  kotlin:
    powerAssert:
      enabled: true
      functions: [ kotlin.test.assertTrue, kotlin.test.assertEquals, kotlin.test.assertNull ]
```

## Third-party compiler plugins

Third-party compiler plugins are Kotlin compiler plugins published by community members.

!!! warning "The IDE support for third-party compiler plugins is best-effort at the moment, see the [Limited IDE support](#limited-ide-support) section below."

### Syntax

To use a third-party compiler plugin, add the following configuration to your module file:

```yaml
settings:
  kotlin:
    compilerPlugins:
      - id: org.example.my.plugin
        dependency: org.example:my-plugin:1.0.0
        options:
          myKey1: myValue1
          myKey2: myValue2
```

Where:

| Field        | Description                                                                                                                                                                                                                                                                                                                             |
|:-------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id`         | The ID of this compiler plugin, used to pass options. It is defined by the `pluginId` property in the `CommandLineProcessor` implementation of the plugin. If the plugin is also implemented as a Gradle plugin, its ID can also be found in `getCompilerPluginId()` in the corresponding `KotlinCompilerPluginSupportPlugin` subclass. |
| `dependency` | The compiler plugin dependency, in the form of `groupId:artifactId:version` Maven coordinates, or a catalog reference.                                                                                                                                                                                                                  |
| `options`    | The options to pass to this compiler plugin, as a key-value map.                                                                                                                                                                                                                                                                        |

??? question "Why do I have to find the plugin ID myself?"

    This is not really meant to be the final way to configure compiler plugins for end users.

    Ideally, compiler plugin authors would write a Kotlin Toolchain plugin that wraps their compiler plugin, so they can do this
    configuration for you (and also provide typed options in their plugin settings).

    At the moment, they can't publish plugins because the Kotlin Toolchain doesn't support plugin publication yet, so this low-level
    API is the only way you, as an end user, can configure compiler plugins.

### Examples

#### Koin

Here is how you could configure the [Koin](https://insert-koin.io/) compiler plugin:

```yaml
settings:
  kotlin:
    compilerPlugins:
      # The compiler plugin ID is found in the CommandLineInterface implementation of the compiler plugin, but this is
      # actually coming from the build file in this case:
      # https://github.com/InsertKoinIO/koin-compiler-plugin/blob/75d838fd3ddfabfe34170418573a08fb8766cab8/koin-compiler-plugin/build.gradle.kts#L55
      - id: io.insert-koin.compiler.plugin
        dependency: io.insert-koin:koin-compiler-plugin:0.3.0
```

#### Metro

Here is how you could configure the [Metro](https://zacsweers.github.io/metro) compiler plugin:

```yaml
settings:
  kotlin:
    compilerPlugins:
      # The compiler plugin ID is found in the CommandLineInterface implementation of the compiler plugin:
      # https://github.com/ZacSweers/metro/blob/b927d128fa57becc83b5ce13621255b96aca12ad/compiler/src/main/kotlin/dev/zacsweers/metro/compiler/MetroCommandLineProcessor.kt#L12
      - id: dev.zacsweers.metro.compiler
        dependency: dev.zacsweers.metro:compiler:0.11.4
        options: #(1)!
          enabled: true
          debug: false
```

1. More options can be found in the
   [MetroOption's source code](https://github.com/ZacSweers/metro/blob/b927d128fa57becc83b5ce13621255b96aca12ad/compiler/src/main/kotlin/dev/zacsweers/metro/compiler/MetroOptions.kt#L75).

### Limited IDE support

Some compiler plugins generate diagnotics that you want to see in the IDE, or code declarations that you want to use
from your own code. This requires the IDE's embedded compiler to know about the plugin.

Because the Kotlin compiler plugins API is very unstable right now, there is a high chance that the IDE's embedded
compiler is not compatible with the compiler plugins you want to use. This is why we recommend using the
[Kotlin Extended FIR Support (KEFS)](https://github.com/Mr3zee/Kotlin-External-FIR-Support) IDE plugin.

[Install the KEFS IDE plugin](https://plugins.jetbrains.com/plugin/26480-kotlin-external-fir-support){ .md-button .md-button--primary }

This IDE plugin allows you to teach the IDE how to find the correct version of the compiler plugin for each compiler
version, and thus find the one it needs to use instead of the one used by the CLI (e.g. `./kotlin build`).
You can learn how to configure this plugin in the
[KEFS user guide](https://github.com/Mr3zee/kotlin-external-fir-support/blob/main/GUIDE.md).

!!! warning "Important"

    This requires that the compiler plugin you want to use follows the guidelines described in the
    [KEFS guide for plugin authors](https://github.com/Mr3zee/kotlin-external-fir-support/blob/main/PLUGIN_AUTHORS.md).


### docs/src/user-guide/advanced/maven-like-layout.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/advanced/maven-like-layout.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/advanced/maven-like-layout/

---
description: |
  The Kotlin Toolchain is opinionated about where to put your sources, resources, and tests.
  The maven-like module layout allows to keep the same directory structure as Maven and Gradle, which is especially
  useful when transitioning from these tools.
---
# Maven-like module layout

The Kotlin Toolchain is opinionated about where to put your sources, resources, and tests (see the
[standard project layout](../basics.md#project-layout)).

When transitioning from other tools, it would be tedious to move all (re)source files around in addition to converting
the build configuration files. To smoothen the transition, the Kotlin Toolchain provides an alternative layout that is compatible with
Maven and Gradle. The layout conforms to the
[Maven Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html).

Example:

```
module/
├── module.yaml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── Main.java
    │   ├── kotlin/
    │   │   └── func.kt
    │   └── resources/
    │       └── input.txt
    └── test/
        ├── java/
        │   └── JavaTest.java
        ├── kotlin/
        │   └── KotlinTest.kt
        └── resources/
            └── test-input.txt
```

!!! note

    There is no difference between `java/` and `kotlin/` folders, the Kotlin Toolchain will look for java and kotlin sources in both
    folders. It is only necessary for the sake of transitioning simplicity.

Choosing the file layout is possible per module.

To enable the maven-like module layout, add the following to the `module.yaml` file:

```yaml
layout: maven-like
```


### docs/src/user-guide/advanced/maven-plugins.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/advanced/maven-plugins.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/advanced/maven-plugins/

---
description: |
  Apply Maven plugins to your Kotlin project to run tests, generate sources, check code style, produce reports, and more.
  Learn how to declare, enable, configure, and extend Maven plugins across single- and multi-module projects.
---

# Maven plugins

Maven plugins are tools in the JVM ecosystem that perform tasks during a project's build, such as running tests,
generating source code, checking code style, or producing reports. The Kotlin Toolchain supports integrating Maven plugins into
JVM modules (modules with either `jvm/app` or `jvm/lib` product type).

!!! warning

	Maven plugins are only supported for JVM-only modules.

## Setup

Maven plugins are declared project-wide and then enabled per-module.

First, declare the Maven plugin coordinates in your `project.yaml` under the `mavenPlugins` key.
Each entry uses standard Maven coordinates notation (`groupId:artifactId:version`):

```yaml title="project.yaml"
modules:
  - app

mavenPlugins:
  - org.apache.maven.plugins:maven-surefire-plugin:3.5.3
  - org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0
```

Each Maven plugin exposes one or more _goals_ (mojos). A mojo is enabled in the relevant `module.yaml` using the
`pluginArtifactId.goalName` key (`enabled` shortcut):

```yaml title="app/module.yaml"
product: jvm/app

mavenPlugins:
  maven-surefire-plugin.test: enabled
```

Fully qualified form:
```yaml title="app/module.yaml"
product: jvm/app

mavenPlugins:
  maven-surefire-plugin.test:
    enabled: true
```

Setting the value to `enabled` activates the goal with its default configuration.

## Configuration

To customize a goal, replace the `enabled` shorthand with a full configuration block:

```yaml title="module.yaml"
product: jvm/app

mavenPlugins:
  maven-surefire-plugin.test:
    enabled: true
    configuration:
      includes:
        - "*Smoke*"
```

The keys inside `configuration` directly correspond to the goal's parameters as documented by the respective plugin.
The Kotlin Toolchain reads the plugin's descriptor to resolve parameter types, so IDE completion and validation are available for
supported parameter types.

!!! warning

	Currently, complex parameter types (POJOs) are not supported.

For configuration parameters with `PlexusConfiguration` type, the Kotlin Toolchain supports passing raw XML:

```yaml title="module.yaml"
product: jvm/app

mavenPlugins:
  maven-enforcer-plugin.enforce:
    enabled: true
    configuration:
      rules: "
        <rules>
          <requireJavaVersion>
            <version>[21,)</version>
          </requireJavaVersion>
        </rules>"
```

### Adding extra plugin dependencies

Some mojos require additional dependencies that are not bundled with the plugin itself. Add them under the
`dependencies` key of the mojo configuration:

```yaml title="module.yaml"
product: jvm/app

mavenPlugins:
  maven-checkstyle-plugin.checkstyle:
    enabled: true
    dependencies:
      # can also be a catalog references like $libs.nohttp.checkstyle
      - io.spring.nohttp:nohttp-checkstyle:0.0.11
    configuration:
      configLocation: ./nohttp-checkstyle.xml
      includes: "**/*"
```

Each dependency can be either Maven coordinates, as above, or a reference to a
[library catalog](../dependencies.md#library-catalogs) entry.

# Source generation capability

Maven plugins that generate sources integrate with the Kotlin Toolchain's compilation pipeline automatically.

Example of using a protobuf code generator:

```yaml title="project.yaml"
modules:
  - app

mavenPlugins:
  - io.github.ascopes:protobuf-maven-plugin:2.12.0
```

```yaml title="app/module.yaml"
product: jvm/app

dependencies:
  - com.google.protobuf:protobuf-kotlin:4.33.0

mavenPlugins:
  protobuf-maven-plugin.generate:
    enabled: true
    configuration:
      protocVersion: 4.33.0
      sourceDirectories: [ ./src ]
      kotlinEnabled: true
```

# Executing Maven goals

Each enabled goal becomes a Kotlin Toolchain task named `pluginArtifactId.goal`, scoped to its module.

### Lifecycle integration

Mojo goals with a default Maven phase are automatically wired into the Kotlin Toolchain build lifecycle on a best-effort basis.
For instance, the `generate-sources` phase and respective `protobuf-maven-plugin.generate` task will be run before the Kotlin Toolchain calls the compiler.

!!! warning

	Mojos that do not have a default phase defined are not automatically wired into the Kotlin Toolchain lifecycle.

### Running a mojo explicitly

Use the `task` command with the fully qualified maven mojo goal task name `:moduleName:pluginArtifactId.goal`. For example:

```
./kotlin task :app:maven-surefire-plugin.test
./kotlin task :app:maven-checkstyle-plugin.checkstyle
./kotlin task :app:jacoco-maven-plugin.report
```

# Getting results from Maven Mojo executions

### Output files

All files produced by mojos should be written into a `maven-target/` subdirectory inside the Kotlin Toolchain's build output.
Report mojos (those implementing the Maven reporting API) additionally generate an HTML file under
`maven-target/reports/`. Example output tree:

```
build/
└── maven-target/
    ├── jacoco.exec
    └── reports/
        └── checkstyle.html
```

!!! warning

	Some Maven plugins that do not rely on the Maven project's build directory
	(for example, because they define custom output directories themselves) may produce output elsewhere.
	Please refer to the documentation of those plugins in such cases.

# Known limitations
- **JVM only**: Maven plugins can only be used in JVM platform modules.
- **No general guarantees**: Maven plugin mojos are executed on a best-effort basis,
but some plugins may rely on Maven APIs or capabilities that the Kotlin Toolchain does not support.
- **Single execution per mojo only**: Currently, only a single mojo execution will be performed per Kotlin module.
  There is no support for configuring multiple executions.
- **No Maven extensions**: Maven extensions modify the Maven build lifecycle, which is not suitable for Kotlin projects.
- **No custom dependency resolution**: Plugins that override or extend Maven's dependency resolution mechanism are not supported.
- **No report aggregation**: Currently, the only supported way to produce a report is to run the mojo directly.


### docs/src/user-guide/advanced/native-interop.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/advanced/native-interop.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/advanced/native-interop/

---
description: |
  Learn how to use C and Objective-C libraries in your Kotlin Multiplatform modules using cinterop in the Kotlin Toolchain.
---
# Native interoperability (cinterop)

Kotlin/Native provides the `cinterop` tool to facilitate interaction with C and Objective-C libraries.
The Kotlin Toolchain supports `cinterop` out of the box with zero configuration for the common use case.

## Basic usage

To add a C or Objective-C interop to your multiplatform module:

1. Create a `cinterop` directory in your module root (alongside `src` and `test`).
2. Drop your [`.def` files](https://kotlinlang.org/docs/native-definition-file.html) into this directory.

The Kotlin Toolchain will automatically detect these files and configure the `cinterop` tool for all applicable native platforms.
**No additional configuration in your `module.yaml` is required**.

## Platform-specific definitions

You can use the [`@<platform>` qualifier](../multiplatform.md#platform-qualifier)
for the `cinterop` directory to limit interop definitions to specific platforms or platform families.

!!! info "At the file level vs. directory level"
    The `.def` file format already supports platform-specific configuration for the library, for example:
    `compilerOpts.linux` vs. `compilerOpts.osx`.

    So it is possible to use a single `.def` file in the common `cinterop` directory
    instead of having separate platform-specific files under, e.g., `cinterop@linux` and `cinterop@macos`.
    Both approaches are currently valid - use the one you prefer.

## Bundled C headers (`include` directory)

If your interop needs C header files that are not available on the system (for example, headers vendored
alongside your module), you can place them in an `include` directory next to your `.def` files.

The Kotlin Toolchain will automatically detect this directory and pass it to the `cinterop` tool as an
additional header search path (equivalent to passing `-I<path-to-include>` as a compiler option).
No configuration in your `module.yaml` is required.

## Advanced usage

If you need the `.def` file generated or provisioned (for example, to implement custom library location or provisioning logic),
you can write a [plugin](../plugins/overview.md) for this.
See the [relevant docs](../plugins/topics/tasks.md#contributing-back-to-the-build) for more details on how to contribute `cinteropDefinitions`.


### docs/src/user-guide/basics.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/basics.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/basics/

---
description: |
  If you have never used the Kotlin Toolchain before, this is the best place to start. In this section, we will learn about the basic
  entities in the Kotlin Toolchain, the general project layout, and how configuration files look.
---
# Basic concepts

If you have never used the Kotlin Toolchain before, this is the best place to start. In this section, we will learn about the basic
entities in the Kotlin Toolchain, the general project layout, and how configuration files look.

## Project and modules

A Kotlin **project** is defined by a `project.yaml` file. This file contains the list of modules and the project-wide
configuration. The folder with the `project.yaml` file is the **project root**. Modules can only be located under the
project root (at any depth). If there is only one module in the project, the `project.yaml` file is not required.

A Kotlin **module** is a directory with a `module.yaml` configuration file, and optionally sources and resources.
A *module configuration file* describes _what_ to produce: e.g. a reusable library or a platform-specific application.
Each module describes a single product. Several modules can't share the same sources or resources, but they can depend
on each other.
_How_ to produce the desired product, that is, the build rules, is the responsibility of the Kotlin Toolchain build engine.

## Project layout

### Single-module project

A single-module Kotlin project doesn't need a `project.yaml` file.
Just create a single valid module, and it is also a valid project[^1]:
[^1]: As long as it is not included in a `project.yaml` higher in the directory tree.

```shell title="Single-module project layout"
my-project/ #(1)!
├─ src/
│  ├─ main.kt
├─ test/
│  ╰─ MainTest.kt
╰─ module.yaml
```

1.   This is the project root but also the root of the only module in the project.

See the [Module layout](#module-layout) section for more details about the module structure itself.

### Multi-module project

If there are multiple modules, the `project.yaml` file specifies the list of modules:

<div class="grid" markdown>
<div class="annotate">
```shell title="Multi-module project layout"
├─ app/
│  ├─ src/
│  │  ├─ main.kt
│  │  ╰─ ...
│  ╰─ module.yaml
├─ libs/ #(1)!
│  ├─ lib1/
│  │  ├─ src/
│  │  │  ╰─ myLib1.kt
│  │  ╰─ module.yaml
│  ╰─ lib2/
│     ├─ src/
│     │  ╰─ myLib2.kt
│     ╰─ module.yaml
╰─ project.yaml
```
</div>

1.   This hierarchy is arbitrary, it can be organized however you like. The structure is understood by the Kotlin Toolchain based on
     the list of module paths in `project.yaml` — there is no convention for multi-module projects.

<div class="annotate">
```yaml title="project.yaml"
modules:
  - app
  - libs/lib1 #(1)!
  - libs/lib2
```

```yaml title="app/module.yaml"
product: jvm/app

dependencies:
  - //libs/lib1
  - //libs/lib2
```
</div>

1.   It is also possible to use globs to list multiple modules at once (e.g., `libs/*`), although we encourage
     listing them explicitly. See details in the [project file reference](../reference/project.md#modules).

</div>

See the [Module layout](#module-layout) section for more details about what goes inside each module directory.

??? note "Multi-module project with root module"

    It is also possible to have a root module even if there are multiple modules in the project, although this is
    generally discouraged.

    ```shell
    ├─ lib/
    │  ├─ src/
    │  │  ╰─ util.kt
    │  ╰─ module.yaml
    ├─ src/  # src of the root module
    │  ├─ main.kt
    │  ╰─ ...
    ├─ module.yaml  # the module file of the root module
    ╰─ project.yaml
    ```

    ```yaml title="project.yaml"
    modules:  # The root module is included implicitly
      - lib
    ```

## Module layout

Here are typical module structures at a glance:

=== ":intellij-java: JVM"

    --8<-- "includes/module-layouts/jvm-app.md"

    !!! note "Maven compatibility layout for JVM-only modules"

        If you're migrating from Maven, you can also configure the [Maven-like layout](advanced/maven-like-layout.md)

=== ":jetbrains-kotlin-multiplatform: Kotlin Multiplatform"

    --8<-- "includes/module-layouts/kmp-lib.md"

    !!! info "Read more in the dedicated [Multiplatform modules](multiplatform.md) section."

=== ":android-head-flat: Android app"

    --8<-- "includes/module-layouts/android-app.md"

    !!! info "Read more in the dedicated [Android](product-types/android-app.md) section."

=== ":simple-apple: iOS app"

    --8<-- "includes/module-layouts/ios-app.md"

    !!! info "Read more in the dedicated [iOS](product-types/ios-app.md) section."

All sources and resources are optional: **only the `module.yaml` file is required.**
For example, your module could get all its code from dependencies and have no `src` folder.

Sources and resources can't be defined as part of multiple modules — they must belong to a single module, which other
modules can depend on. This ensures that the IDE always knows how to analyze and refactor the code, as it always has a
single well-defined set of settings and dependencies.

## Module file anatomy

A `module.yaml` file has several main sections: `product`, `dependencies` and `settings`.

!!! question "If you are not familiar with YAML, see [our brief YAML primer](yaml-primer.md)."

A module can produce a single product, such as a reusable library or an application.
Read more on the [supported product types](#product-type) below.

Here are some example module files for different types of modules:

=== ":intellij-java: JVM application"

    ```yaml
    product: jvm/app #(1)!

    dependencies:
      - io.ktor:ktor-client-java:2.3.0 #(2)!

    settings: #(3)!
      kotlin:
        version: 2.2.21 #(4)!
        allWarningsAsErrors: true #(5)!
    ```

    1. This short form is equivalent to:
       ```yaml
        product:
          type: jvm/app
       ```
       The `jvm/app` product type means that the module produces a [JVM application](product-types/jvm-app.md).
       Read more about other product types in the [Product types](product-types/overview.md) section.
    2. The `dependencies` section contains the list of dependencies for this module.
       Here `io.ktor:ktor-client-java:2.3.0` are the
       [Maven coordinates :fontawesome-solid-external-link:](https://maven.apache.org/pom.html#Maven_Coordinates) of
       the Ktor client library (with Java engine).
       Read more about dependencies in general in the [Dependencies](dependencies.md) section.
    3. The `settings` section contains the configuration of different toolchains.
    4. An example setting: the Kotlin compiler version used for this module.
    5. An example setting: a compiler setting to consider warnings as errors and fail the build on any warning.

=== ":jetbrains-kotlin-multiplatform: KMP library"

    ```yaml
    product:
      type: kmp/lib #(1)!
      platforms: [android, iosArm64, iosSimulatorArm64] #(2)!

    dependencies:
      - io.ktor:ktor-client-core:2.3.0 #(3)!

    dependencies@android:
      - io.ktor:ktor-client-android:2.3.0 #(4)!

    dependencies@ios:
      - io.ktor:ktor-client-darwin:2.3.0 #(5)!

    settings: #(6)!
      kotlin:
        version: 2.2.21 #(7)!
        allWarningsAsErrors: true #(8)!

    settings@ios: #(9)!
      kotlin:
        allWarningsAsErrors: false #(10)!
    ```

    1. The `kmp/lib` product type means that the module produces a [:jetbrains-kotlin-multiplatform: Kotlin Multiplatform
       library](product-types/kmp-lib.md).
       Read more about other product types in the [Product types](product-types/overview.md) section.
    2. The `platforms` list contains the platforms that this module is built for.
    3. The `dependencies` section contains the list of common dependencies for this module.
       Here `io.ktor:ktor-client-core:2.3.0` are the
       [Maven coordinates :fontawesome-solid-external-link:](https://maven.apache.org/pom.html#Maven_Coordinates) of
       the Ktor client core library.
       Read more about dependencies in general in the [Dependencies](dependencies.md) section.
       Read more about multiplatform dependencies in the [Multiplatform dependencies](multiplatform.md#multiplatform-dependencies) section.
    4. The `dependencies@android` section contains the list of dependencies that are only used when building the module
       for the Android target.
       Here the `io.ktor:ktor-client-android:2.3.0` will not be present when building the module for the iOS targets.
       Read more about dependencies in general in the [Dependencies](dependencies.md) section.
       Read more about multiplatform dependencies in the [Multiplatform dependencies](multiplatform.md#multiplatform-dependencies) section.
    5. The `dependencies@ios` section contains the list of dependencies that are only used when building the module
       for the iOS target.
       Here the `io.ktor:ktor-client-darwin:2.3.0` will not be present when building the module for the Android target.
       Read more about dependencies in general in the [Dependencies](dependencies.md) section.
       Read more about multiplatform dependencies in the [Multiplatform dependencies](multiplatform.md#multiplatform-dependencies) section.
    6. The `settings` section contains the configuration of different toolchains for common code, and also serves as
       default for platform-specific code..
    7. An example setting: the Kotlin compiler version used for this module.
    8. An example setting: a compiler setting to consider warnings as errors and fail the build on any warning.
    9. The `settings@ios` section contains the configuration of different toolchains for iOS-specific compilation.
    10. This setting overrides the one that we set in the `settings` section.
        Read more about this in the [settings propagation](multiplatform.md#multiplatform-settings) section.

### Product type

The **product type** describes what is created when building the module: a JVM application (`jvm/app`), Android
application (`android/app`), Kotlin Multiplatform library (`kmp/lib`), etc.
It actually tells us both the target platform and the type of the module at the same time.

All modules generally work the same way, but each product type may add its own set of rules and capabilities.
Check out the [Product types](product-types/overview.md) section and subsections to see details about each of them.

### Dependencies

The `dependencies` section contains the list of dependencies for this module.
They can be external maven libraries, other modules in the project, and more.

See the [Dependencies](dependencies.md) section for more details.

### Settings

The `settings` section contains toolchains settings.
A _toolchain_ is an SDK (Kotlin, Java, Android, iOS) or a simpler tool (linter, code generator).

All toolchain settings are specified in dedicated groups in the `settings` section:
```yaml
settings:
  kotlin:
    languageVersion: 2.3
  android:
    compileSdk: 31
```

Check out the [Reference](../reference/module.md#settings-and-test-settings) page for the full list of supported settings.

See the [Multiplatform modules](multiplatform.md) section for more details about how multiple settings sections
interact in multiplatform modules.

### Path notation

All configuration files use a forward slash `/` as a path component separator, on every platform.
Backslashes `\` should not be used, even on Windows.

To refer to a file or directory in the project, use `//`-prefixed paths, for example `//libs/utils` or `//LICENSE.txt`.
In this notation, paths are resolved from the project root directory,
where the `project.yaml` (or the single `module.yaml`) is located.

This works for module dependencies, module templates, and in other places, where a `Path` value is expected,
and it is the preferred way of working with paths.

Simple relative paths are also supported, for example `./foo.txt`, `resources/picture.jpg` or `../bar.bin`.
Such paths are resolved against **the directory containing the `.yaml` file where the path is specified**.

!!! note "Tip: Prefer `//` over `../`"
    It's recommended to use `//` path notation over relative `../` paths in most cases.
    This way, moving the `yaml` file will not affect the paths within.


### docs/src/user-guide/builtin-tech/compose-multiplatform.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/compose-multiplatform.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/compose-multiplatform/

---
description: |
  Compose Multiplatform is a declarative UI framework developed by JetBrains for sharing Kotlin UI code across multiple
  platforms. The Kotlin Toolchain provides support for it out of the box.
---
# :jetbrains-compose-multiplatform: Compose Multiplatform

[Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/) is a declarative UI framework developed by
JetBrains for sharing Kotlin UI code across multiple platforms.

## Enabling Compose

Use `settings.compose.enabled` to enable Compose:

=== ":intellij-java: JVM Desktop"

    ```yaml
    product: jvm/app

    dependencies:
      - $compose.desktop.currentOs # (1)!

    settings:
      compose: enabled # (2)!
    ```

    1.    This library is from the built-in `$compose` catalog, accessible when Compose is enabled
    2.    Enables the Compose toolchain (compiler plugin and runtime dependencies)

=== ":android-head-flat: Android"

    ```yaml
    product: android/app

    dependencies:
      - $compose.foundation # (1)!
      - $compose.material3

    settings:
      android:
        applicationId: com.example.app
      compose: enabled # (2)!
    ```

    1.    These libraries are from the built-in `$compose` catalog, accessible when Compose is enabled
    2.    Enables the Compose toolchain (compiler plugin and runtime dependencies)

=== ":jetbrains-kotlin-multiplatform: Shared library"

    ```yaml
    product:
      type: kmp/lib
      platforms: [ jvm, android, iosSimulatorArm64, iosArm64 ]

    dependencies:
      - $compose.foundation: exported # (1)!
      - $compose.material3: exported

    settings:
      compose:
        enabled: true # (2)!
    ```

    1.    These libraries are from the built-in `$compose` catalog, accessible when Compose is enabled. We export them
          to consumers because we use types from these libraries in our own public API.
    2.    Enables the Compose toolchain (compiler plugin and runtime dependencies)

Enabling Compose does the following:

* configures the Compose compiler plugin for the Kotlin compiler
* adds the required `org.jetbrains.compose.runtime:runtime` and `org.jetbrains.compose.components:components-resources`
  dependencies (implicitly)
* enables the built-in `$compose.*` library catalog for all optional Compose modules

### Custom Compose version

You can specify the exact version of the Compose framework to use this way:

```yaml
settings:
  compose:
    enabled: true
    version: 1.5.10
```

## Using multiplatform resources

The Kotlin Toolchain supports [Compose Multiplatform resources](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-images-resources.html).

Place your resources in the `composeResources` folder at the root of your module:
```
my-kmp-module/
├─ src/
│  ╰─ ... # (1)!
├─ composeResources/
│  ├─ values/
│  │  ╰─ strings.xml
│  ╰─ drawable/
│     ╰─ image.jpg
╰─ module.yaml
```

1.   Your Kotlin code is here

The Kotlin Toolchain then automatically generates the Kotlin accessors for these resources, and you can use them in your Kotlin code:

```kotlin
import my_kmp_module.generated.resources.Res
import my_kmp_module.generated.resources.hello
// other imports

@Composable
private fun displayHelloText() {
    BasicText(stringResource(Res.string.hello))
}
```

Read more about setting up and using compose resources in
[the documentation](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-images-resources.html).

### Generated accessors package

By default, resources accessors are generated in the package `<sanitized-module-name>.generated.resources`. Names are
sanitized by lowercasing them, replacing `-` characters with `_`, and prefixing them with `_` if they start with a
digit.

In the above example, where the module name is `my-kmp-module`, the package name for the generated resources is
therefore `my_kmp_module.generated.resources`.

You can customize the package name by setting the `settings.compose.resources.packageName` property in your module file:

```yaml
settings:
  compose:
    resources:
      packageName: com.example.gen
```

!!! note "Modules published to a Maven repository"

    Libraries usually declare publication coordinates in the `settings.publishing` section. When a `group` is declared
    there, it is included in the default package, which becomes
    `<sanitized-group>.<sanitized-artifact-id>.generated.resources`, where `<sanitized-artifact-id>` defaults to the
    module name, just like the published coordinates do. This is the naming scheme of the Compose Multiplatform Gradle
    plugin, so such a module gets the same package as it would in a Gradle build, as long as it keeps the default
    `artifactId`. Modules without a `group` still differ from Gradle, though: Gradle derives a default group from the
    root project name and the project path, while the Kotlin Toolchain uses the module name alone.

### Customizing `Res` object name

By default, generated resources accessors are extension of the `<resources-package-name>.Res` object.
You can customize the name of this object via the `settings.compose.resources.nameOfResClass` property:
```yaml
settings:
  compose:
    resources:
      nameOfResClass: Resources
```
Then the resources can be accessed like `Resources.string.hello` instead of `Res.string.hello`.

### Making resource accessors public

Generated `Res` object and the accessors are `internal` by default,
so they are only visible in the module that has the resources.
If you want to expose your resources to the consumers of your module and make them part of the module's API,
you can use `settings.compose.resources.exposedAccessors` property:
```yaml
settings:
  compose:
    resources:
      exposedAccessors: true
```
This will make the generated accessors and the `Res` class `public`.

## :jetbrains-compose-hot-reload: Compose Hot Reload

The Kotlin Toolchain supports [Compose Hot Reload](https://github.com/JetBrains/compose-hot-reload), allowing you to see UI changes in
real-time without restarting the application. This significantly improves the developer experience by shortening the
feedback loop during UI development.

### Hot-run your application

=== ":jetbrains-intellij-idea: IntelliJ IDEA"

    To run your application with Compose Hot Reload, simply run your app from the
    IDE:

    ![Compose Hot Reload special mode of running application](../../images/hot-reload-run-option.png)

    ??? question "My application doesn't start in the Hot Reload mode, please help!"

        Make sure that:

          * you have installed and enabled the [Kotlin Toolchain IDEA plugin](https://plugins.jetbrains.com/plugin/31850-kotlin-toolchain)
          * your module has the `jvm` target (`jvm/app` product type, or a library module with `jvm` platform)

    ??? question "How do I run my app without the Hot Reload mode in the IDE?"

        Modify the run configuration by removing the "Compose Hot Reload" option:

        ![Compose Hot Reload setting in Run configuration](../../images/hot-reload-disable-in-ide.png)

    In this mode, IDEA will recompile and hot-reload your application based on file system changes.

=== ":octicons-terminal-16: CLI"

    If your JVM application has Compose enabled, you can simply run it from the [command line](../../cli/index.md) with the `kotlin run` command.

    It is equivalent to running it with the `--compose-hot-reload` flag:

    ```shell
    ./kotlin run --compose-hot-reload
    ```

    If you want to run it without Compose Hot Reload, use the `--no-compose-hot-reload` flag:

    ```shell
    ./kotlin run --no-compose-hot-reload
    ```

When you run your application with Compose Hot Reload enabled:

- The Kotlin Toolchain automatically downloads and runs [JetBrains Runtime](https://github.com/JetBrains/JetBrainsRuntime) to maximize
  hot-swap capabilities
- The Java agent for Compose Hot Reload is attached during execution
- A small Compose Hot Reload devtools icon appears next to the application window, indicating that the feature is active
- A file watcher is attached to detect changes in your source files and automatically recompile the application

![Compose Hot Reload dev tools](../../images/hot-reload-devtools.png)

### Hot-run specific components

It's also possible to run specific composables in Compose Hot Reload mode instead of your entire application.
This is especially useful to check library components or just individual parts of your apps.

To do that, add the Compose Hot Reload runtime API dependency to your module:

```yaml
dependencies:
  - $compose.hotReload.runtimeApi # for @DevelopmentEntryPoint
```

And add the `@DevelopmentEntryPoint` annotation on any parameter-less `@Composable` function:

```kotlin
@DevelopmentEntryPoint // (1)!
@Composable
fun MySuperComponent() { // (2)!
    MyComponentWithParams(title = "Dummy title", description = "Lorem ipsum dolor sit amet")
}
```

1.   Makes the component runnable on its own
2.   The component must not have parameters

A clickable gutter icon will appear on the left side of the composable.
![Compose Hot Reload development entry point usage](../../images/hot-reload-deventrypoint-gutter.png)

??? tip "Hot-reloading components with parameters"

    If your component needs parameters, you can create a wrapper component that just creates your component with
    the parameter values you want to use for the hot run, and annotate the wrapper with `@DevelopmentEntryPoint`:

    ```kotlin
    @DevelopmentEntryPoint
    @Composable
    fun MyComponentPreview() {
        MyComponentWithParams(title = "Dummy title", description = "Lorem ipsum dolor sit amet")
    }

    @Composable
    fun MyComponentWithParams(title: String, description: String) {
        // Your composable code here
    }
    ```

### Connect an AI agent

Compose Hot Reload provides an [MCP](https://modelcontextprotocol.io) server that lets an AI agent inspect the
composables of the running application (including screenshots of them), trigger hot reloads, and interact with the
UI by triggering actions such as button clicks, typing text, and scrolling.
This is much faster than taking OS screenshots of the desktop app or using mobile simulators.

Start your application with `./kotlin run --compose-hot-reload` (or the *Run with Compose Hot Reload* option in the IDE),
and configure your agent to launch the MCP server with the `compose-hot-reload-mcp-server` command.
Most agents read this configuration from an `.mcp.json` file in the project root:

```json
{
  "mcpServers": {
    "Compose Hot Reload": {
      "command": "./kotlin",
      "args": [
        "compose-hot-reload-mcp-server"
      ]
    }
  }
}
```

!!! note

    The MCP server requires Compose Hot Reload `1.2.0` or later. It finds the running application via the
    build directory, so if you customize it, use the same build directory for `run --compose-hot-reload`.

### Custom Compose Hot Reload version

You can optionally customize the version of Compose Hot Reload used by the Kotlin Toolchain this way:

```yaml
settings:
  compose:
    enabled: true
    experimental:
      hotReload:
        version: 1.0.0-rc3
```


### docs/src/user-guide/builtin-tech/kotlinx-rpc.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/kotlinx-rpc.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/kotlinx-rpc/

---
description: |
  kotlinx.rpc is a Kotlin Multiplatform library providing tools to implement Remote Procedure Calls (RPC) easily.
  The Kotlin Toolchain provides support for it out of the box.
---
# :jetbrains-kotlinx-rpc: Kotlinx RPC

The [kotlinx.rpc](https://kotlin.github.io/kotlinx-rpc/get-started.html) library allows you to implement Remote
Procedure Calls (RPC) more easily by generating boilerplate code behind the scenes for you.

To enable kotlinx.rpc support, add the following to the `module.yaml` file of each client or server module, and each
module declaring `@Rpc` services:

```yaml
settings:
  kotlin:
    rpc: enabled
```

This will automatically:

* enable code generation for your `@Rpc` services via the kotlinx.rpc compiler plugin
* add the required `org.jetbrains.kotlinx:kotlinx-rpc-core` runtime dependency (implicitly)
* apply the kotlinx.rpc [BOM (Bill of Materials)](../dependencies.md#using-a-maven-bom) to align the versions of the
  RPC-related artifacts
* add some useful [library catalog](../dependencies.md#library-catalogs) entries starting with `$kotlin.rpc.`


### docs/src/user-guide/builtin-tech/kotlinx-serialization.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/kotlinx-serialization.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/kotlinx-serialization/

---
description: |
  Kotlin Serialization is the official multiplatform and multi-format serialization library for Kotlin.
  The Kotlin Toolchain provides support for it out of the box.
---
# Kotlin Serialization

[Kotlin Serialization](https://github.com/Kotlin/kotlinx.serialization) is the official multiplatform and multi-format
serialization library for Kotlin.

To (de)serialize Kotlin classes to/from JSON, enable Kotlin Serialization and add the format dependency:
```yaml
settings:
  kotlin:
    serialization: enabled # configures the compiler and serialization runtime library

dependencies:
  - $kotlin.serialization.json  # JSON or other format
```
This configures the compiler to process `@Serializable` classes, and adds dependencies on the serialization
runtime and JSON format libraries.

You can also customize the version of the Kotlin Serialization libraries using the full form:

```yaml
settings:
  kotlin:
    serialization:
      enabled: true
      version: 1.11.0
```

!!! warning

    The `serialization: json` shortcut and the `serialization.format` property are deprecated.
    Use `serialization: enabled` with catalog dependencies instead.

## Serialization formats

`serialization: enabled` only configures the compiler and the serialization runtime library, but doesn't add any format
dependency. It adds a built-in catalog with official serialization formats libraries, which you can use in
your `dependencies` section. This gives you control in multiple cases:

* if you need a format dependency only in tests:
  ```yaml
  settings:
    kotlin:
      serialization: enabled

  test-dependencies:
    - $kotlin.serialization.json
  ```

* if you need to customize the scope of the format dependencies:
  ```yaml
  settings:
    kotlin:
      serialization: enabled

  dependencies:
    - $kotlin.serialization.json: compile-only
  ```

* if you need to expose format dependencies transitively:
  ```yaml
  settings:
    kotlin:
      serialization: enabled

  dependencies:
    - $kotlin.serialization.json: exported
  ```

* if you need multiple formats:
  ```yaml
  settings:
    kotlin:
      serialization: enabled

  dependencies:
    - $kotlin.serialization.json
    - $kotlin.serialization.protobuf
  ```


### docs/src/user-guide/builtin-tech/ksp/index.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/ksp/index.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/ksp/index/

---
description: |
  Kotlin Symbol Processing (KSP) is a tool that allows feeding Kotlin source code to processors, which can in turn use
  this information to generate code, classes, or resources, for instance. The Kotlin Toolchain provides built-in support for KSP.
---
# Kotlin Symbol Processing (KSP)

[Kotlin Symbol Processing](https://kotlinlang.org/docs/ksp-overview.html) is a tool that allows feeding Kotlin source
code to _processors_, which can in turn use this information to generate code, classes, or resources, for instance.
The Kotlin Toolchain provides built-in support for KSP.

Some popular libraries also include a KSP processor to enhance their capabilities, such as
[Room](room.md) or
[Moshi](https://github.com/square/moshi#codegen).

!!! info

    The Kotlin Toolchain works with KSP2, so any processors used must be compatible with KSP2.
    We’re expecting most processors to make this upgrade soon, as KSP1 is no longer part of KSP releases.
    However, at the moment, you might still see some gaps in support, such as issues with native targets.

To add KSP processors to your module, add their maven coordinates to the `settings.kotlin.ksp.processors` list:

```yaml title="module.yaml"
settings:
  kotlin:
    ksp:
      processors:
        - androidx.room:room-compiler:2.7.0-alpha12
```

## Multiplatform support

In multiplatform modules, all settings from the `settings` section apply to all platforms by default, including KSP
processors.
If you only want to add KSP processors for a specific platform, use a `settings` block with a
[`@platform` qualifier](../../multiplatform.md#platform-qualifier):

```yaml title="module.yaml"
# the Room processor will only process code that compiles to the Android platform
settings@android:
  kotlin:
    ksp:
      processors:
        - androidx.room:room-compiler:2.7.0-alpha12
```

!!! warning "Generated code is not available in common sources"

    In multiplatform modules, KSP is called for each platform separately. This means that any code generated by KSP
    processors will be available only for the corresponding platform. There is no way at the moment to access the
    generated code from the common fragment (`src`) or intermediate fragments (e.g. `src@native`).

    This limitation comes from the Kotlin compilation model and how KSP aligns with it. Please follow
    [the relevant KSP issue](https://github.com/google/ksp/issues/567) for more information.

## Customizing the KSP version

The Kotlin Toolchain only supports KSP2 (the standalone tool), not the deprecated KSP1 implementation based compiler plugin.

That said, you can use any version of KSP2 as follows:

```yaml
settings:
  kotlin:
    ksp:
      version: 2.3.6
```

## Passing options to KSP processors

Some processors can be customized by passing options. You can pass these options using the `processorOptions` section:

```yaml
settings:
  kotlin:
    ksp:
      processors:
        - androidx.room:room-compiler:2.7.0-alpha12
      processorOptions:
        room.schemaLocation: ./schema
```

Consult the documentation of the processor you want to use for more information about the available options.

!!! note

    Note: all options are passed to all processors by KSP. It's the processor's responsibility to use unique option names
    to avoid clashes with other processor options.

## Using your own local KSP processor

You can implement your own processor in a Kotlin module as a regular JVM library, and then use it to process code from
other modules in your project.

Usually, 3 modules are involved:

* The _processor_ module, with the actual processor implementation
* The _annotations_ module (optional), which contains annotations that the processor looks for in the consumer code
* The _consumer_ module, which uses KSP with the custom processor

The annotations module is a very simple JVM library module without any required dependencies (it's just here to provide
some annotations to work with, if necessary):

```yaml title="my-processor-annotations/module.yaml"
product: jvm/lib
```

The processor module is a JVM library with a `compile-only` dependency on KSP facilities, and on the custom annotations
module:

```yaml title="my-processor/module.yaml"
product: jvm/lib

dependencies:
  - //my-processor-annotations
  - com.google.devtools.ksp:symbol-processing-api:2.0.21-1.0.25: compile-only
```

The consumer module adds a regular dependency on the annotations module, and a reference to the processor module:

```yaml title="my-consumer/module.yaml"
product: jvm/app

dependencies:
  - //my-processor-annotations # to be able to annotate the consumer code

settings:
  kotlin:
    ksp:
      processors:
        - //my-processor # path to the module implementing the KSP processor
```

For more information about how to write your own processor, check out
[the KSP documentation](https://kotlinlang.org/docs/ksp-quickstart.html#create-a-processor-of-your-own).


### docs/src/user-guide/builtin-tech/ksp/room.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/ksp/room.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/ksp/room/

# Room

[Room](https://developer.android.com/training/data-storage/room) is the persistence library that provides an abstraction
layer over SQLite allowing your applications to store relevant data locally.

Its components include a runtime library and a KSP processor that should be configured in your module file.

## Configuring Room

You can use [a library catalog](../../../user-guide/dependencies.md#library-catalogs) to simplify further declaration of dependencies in module files:

```toml title="libs.versions.toml"
[versions]
room3 = "3.0.3"
sqlite = "2.7.1"

[libraries]
androidx-room3-runtime = { module = "androidx.room3:room3-runtime", version.ref = "room3" }
androidx-room3-compiler = { module = "androidx.room3:room3-compiler", version.ref = "room3" }
androidx-sqlite-bundled = { module = "androidx.sqlite:sqlite-bundled", version.ref = "sqlite" }
```

After that, add the runtime dependency and the KSP processor to the module file:

```yaml title="module.yaml"
product:
  type: kmp/lib
  platforms: [ android, iosArm64, iosSimulatorArm64, jvm ]

dependencies:
  - $libs.androidx.room3.runtime
  - $libs.androidx.sqlite.bundled

settings:
  kotlin:
    ksp:
      processors:
        - $libs.androidx.room3.compiler
```

### Export schemas

Room exports the database schema as a JSON file. It is recommended to store those files in your version control system.
To specify the schema directory, you need to pass the `room.schemaLocation` argument to the KSP processor:

```yaml
settings:
  kotlin:
    ksp:
      processors:
        - $libs.androidx.room3.compiler
      processorOptions:
        room.schemaLocation: ./schemas
```

!!! warning "Separating schema locations"

    In multiplatform modules, KSP is called for each platform separately. This means that several compilations can write
    to the JSON file concurrently, possibly corrupting it. At the moment, you have to separate schema location for each
    of the target platforms via using the `@platform` qualifiers:

    ```yaml title="module.yaml"
        product:
            type: kmp/lib
            platforms: [ android, iosArm64, iosSimulatorArm64, jvm ]

        # ...

        settings@android:
          kotlin:
            ksp:
              processorOptions:
                room.schemaLocation: ./schemas@android

        settings@iosArm64:
          kotlin:
            ksp:
              processorOptions:
                room.schemaLocation: ./schemas@iosArm64

        settings@iosSimulatorArm64:
          kotlin:
            ksp:
              processorOptions:
                room.schemaLocation: ./schemas@iosSimulatorArm64

        settings@jvm:
          kotlin:
            ksp:
              processorOptions:
                room.schemaLocation: ./schemas@jvm
    ```

    Note that this is required even if your schemas are shared between all platforms.
    This limitation comes from the Kotlin compilation model and how KSP aligns with it. Please follow
    [the relevant KSP issue](https://github.com/google/ksp/issues/567) for more information.

    In the meantime, we'll search for the possible solution to remove this boilerplate. You can follow
    [the releavent issue in our issue tracker](https://youtrack.jetbrains.com/issue/KTC-6081).

## Additional resources

!!! example "Example: [Room with KMP]({{ examples_base_url }}/compose-multiplatform-room)"

For the latest information on Room, please refer to the [official documentation](https://developer.android.com/training/data-storage/room)
 and the [KMP Room guide](https://developer.android.com/kotlin/multiplatform/room#defining-database).

### docs/src/user-guide/builtin-tech/ktor.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/ktor.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/ktor/

---
description: |
  Ktor is a Kotlin framework for building asynchronous server-side and client-side applications.
  The Kotlin Toolchain provides support for it out of the box.
---
# :jetbrains-ktor: Ktor

[Ktor](https://ktor.io/) is a Kotlin framework for building asynchronous server-side and client-side applications.

To enable Ktor support, add the following to the `module.yaml` file:
```yaml
settings:
  ktor: enabled
```

Setting `ktor: enabled` performs the following actions:

* Applies Ktor BOM
* Contributes Ktor-related entries to a built-in library catalog
* Adds the `io.ktor.development=true` system property when running the app with `kotlin run`

Examples of Ktor projects:

* [ktor-simplest-sample]({{ examples_base_url }}/ktor-simplest-sample)

You can also customize the version of the Ktor libraries using the full form of the configuration:
```yaml
settings:
  ktor:
    enabled: true
    version: 3.3.2
```

If you don't want the Ktor BOM to be applied, you can disable it explicitly:
```yaml
settings:
  ktor:
    enabled: true
    applyBom: false
```

### docs/src/user-guide/builtin-tech/lombok.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/lombok.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/lombok/

---
description: |
  Project Lombok is a Java library that generates getters, setters, builders, and other boilerplate code from
  annotations. The Kotlin Toolchain provides support for it out of the box.
---
# :intellij-lombok: Lombok

[Project Lombok](https://projectlombok.org/) is a Java library that generates getters, setters, builders,
and other boilerplate code from annotations.

The Kotlin Toolchain provides the `settings.lombok` option to configure Lombok conveniently in your project:
```yaml
settings:
  lombok: enabled
```

When Lombok is enabled, the Kotlin Toolchain adds the `lombok` dependency, the annotation processor for Java,
and the Kotlin compiler plugin.

You can also customize the version of the Lombok library using the full form of the configuration:
```yaml
settings:
  lombok:
    enabled: true
    version: 1.18.42
```

### docs/src/user-guide/builtin-tech/spring.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/builtin-tech/spring.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/builtin-tech/spring/

---
description: |
  Spring Boot is a framework that simplifies the creation of stand-alone, Spring-based applications.
  The Kotlin Toolchain provides support for it out of the box.
---
# :spring-boot: Spring Boot

[Spring Boot](https://spring.io/projects/spring-boot) is a framework that simplifies the creation of stand-alone,
Spring based applications.

To enable Spring Boot support, add the following to the `module.yaml` file:
```yaml
settings:
  springBoot: enabled
```

Setting `springBoot: enabled` performs the following actions:

* Applies the [Spring Boot Dependencies BOM](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-dependencies),
  so you can add the Spring Boot starters you need (such as `spring-boot-starter-web` or `spring-boot-starter-test`)
  to your dependencies without specifying their versions
* Configures the `all-open` Kotlin compiler plugin with the `spring` preset
* Configures the `no-arg` plugin with the `jpa` preset
* Adds the necessary compiler arguments for `kotlinc` and `javac`:
  * For Java, `-parameters` is passed to the compiler to preserve parameter names.
  * For Kotlin, `-java-parameters` is passed to the compiler for the same reason. Also `-Xjsr305` is set to `strict`
    to favor the null-safety annotations.
* Contributes Spring Boot-related entries to the built-in library catalog
* Makes `kotlin run` run with classes instead of JARs (aka the `jvm.runtimeClasspathMode` setting).
  This way the [Spring Dev Tools](https://docs.spring.io/spring-boot/reference/using/devtools.html) can provide automatic restarts.

Mixed projects (containing Java and Kotlin sources simultaneously) are supported.

Examples of Spring Boot projects:

* [spring-petclinic]({{ examples_base_url }}/spring-petclinic)
* [spring-petclinic-kotlin]({{ examples_base_url }}/spring-petclinic-kotlin)

You can also customize the version of the Spring Boot libraries using the full form of the configuration:
```yaml
settings:
  springBoot:
    enabled: true
    version: 3.5.7
```

If you don't want the Spring Boot Dependencies BOM to be applied, you can disable it explicitly:
```yaml
settings:
  springBoot:
    enabled: true
    applyBom: false
```

### docs/src/user-guide/dependencies.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/dependencies.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/dependencies/

---
description: |
  Learn everything about dependencies in the Kotlin Toolchain: Maven coordinates, scopes, library catalogs, repository configuration,
  and more.
---
# Dependencies

Dependencies are pieces of code (e.g., libraries or other modules) that your module depends on.

## Declaring dependencies

Dependencies are declared in the `dependencies` list of the `module.yaml` file:

```yaml
dependencies:
  - //my-other-module #(1)!
  - org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.1 #(2)!
  - $libs.apache.commons.lang3 #(3)!
  - $compose.ui #(4)!
```

1. Dependency on another module of the project (see [Module dependencies](#module-dependencies)).
2. Dependency on an external Maven library, with the provided coordinates (see [External Maven dependencies](#external-maven-dependencies)).
3. Dependency on a library from the project's [Library Catalog](#library-catalogs).
4. Dependency on a library from a built-in [Library Catalog](#library-catalogs)
   (in this case, the `$compose` catalog brought by the Compose "toolchain").

### Module dependencies

To depend on another module of your project, use the [path](basics.md#path-notation) to that module.
Such a path usually starts with `//` and is relative to the project root directory (where `project.yaml` is located).

For example, here the `app` module declares a dependency on the `nested-lib` and `ui/utils` modules:

<div class="grid" markdown>
<div>
```yaml hl_lines="4 5" title="app/module.yaml"
product: jvm/app

dependencies:
- //app/nested-lib
- //ui/utils
```

```yaml title="project.yaml"
modules:
  - app
  - app/nested-lib
  - ui/utils
```
</div>
<div>
``` title="Project structure"
root/
├─ app/
│  ├─ nested-lib/
│  │  ├─ src/
│  │  ╰─ module.yaml
│  ├─ src/
│  ╰─ module.yaml
├─ ui/
│  ╰─ utils/
│     ├─ src/
│     ╰─ module.yaml
╰─ project.yaml
‎
```
</div>
</div>

!!! note

    Dependencies between modules are only allowed within the project scope.
    That is, they must be listed in the `project.yaml` file and cannot be outside the project root directory.

??? info "Using relative paths for dependencies (not recommended)"
    If there is a need to use a relative path to depend on a module,
    explicit path notation is required, i.e., the path has to start with the dot (`.`).
    For example: `./my-nested-module` instead of `my-nested-module`.
    The latter would be recognized as an external dependency.
    Sibling or parent paths, e.g., `../my-sibling-module` are also supported.

    However it's preferrable to always use `//` paths for module dependencies.
    _Using relative paths there may be deprecated and removed in the future._

### External Maven dependencies

Maven dependencies can be added via their coordinates[^1] in the usual `group:artifact:version` notation:

```yaml
dependencies:
  - org.jetbrains.kotlin:kotlin-serialization:1.8.0
  - io.ktor:ktor-client-core:2.2.0
```

Maven dependencies are fetched from a Maven repository[^2] before being cached locally.
Default repositories are provided out of the box, so you don't have to configure anything.
If you need to customize the repositories, see [Managing Maven repositories](#managing-maven-repositories).

[^1]: If you're not familiar with Maven coordinates, check out Maven's
[POM reference :fontawesome-solid-external-link:](https://maven.apache.org/pom.html#Maven_Coordinates).

[^2]: If you're not familiar with Maven repositories, check out Maven's
[Introduction to repositories :fontawesome-solid-external-link:](https://maven.apache.org/guides/introduction/introduction-to-repositories.html).

#### Classifiers and packaging types

Maven coordinates can be extended with a classifier and a packaging type, using the notation
`group:artifact:version:classifier@packagingType`. Both additions are optional.

A classifier picks one of several artifacts published under the same coordinates, for example, a platform-specific
build. A packaging type picks the kind of artifact to fetch, for example, an executable, an Android library, or an
archive, instead of the default library archive (jar).

The packaging type only plays a role for libraries published in the Maven format alone, and the kind of artifact to
fetch is determined as follows:

* the type you declare in the coordinates wins;
* otherwise, the type the library declares for itself in the pom.xml is used;
* if neither declares one, a regular library archive is expected.

Declaring the type `pom` means that only the library's descriptor is used and no artifact is fetched, which is handy
for libraries that merely aggregate other dependencies. Conversely, a library that declares that type for itself
in the pom.xml still contributes its regular jar artifact when it publishes one
(and it is not an error when it doesn't).

Declaring a packaging type doesn't turn the dependency into an artifact-only dependency:
transitive dependencies keep being resolved as usual.

Libraries published with Gradle metadata describe their artifacts themselves, so declaring a packaging type has no
effect on them.

### Catalog dependencies

See [Library Catalogs](#library-catalogs) below.

### Transitivity and scope

#### Scope

The **_scope_** of a dependency defines whether it is available during compilation (_compile classpath_) and/or
available at runtime (_runtime classpath_):

| Scope           |     Compilation      |      Runtime       |
|-----------------|:--------------------:|:------------------:|
| `all` (default) |  :white_check_mark:  | :white_check_mark: |
| `compile-only`  |  :white_check_mark:  |        :x:         |
| `runtime-only`  |         :x:          | :white_check_mark: |

By default, the scope is `all`. You can restrict a dependency's scope as follows:

=== "Short form"

    ```yaml
    dependencies:
      - io.ktor:ktor-client-core:2.2.0: compile-only
      - //ui/utils: runtime-only
    ```

=== "Long form"

    ```yaml
    dependencies:
      - io.ktor:ktor-client-core:2.2.0:
          scope: compile-only
      - //ui/utils:
          scope: runtime-only
    ```

!!! note

    The long form is necessary when you also need to mark the dependency as `exported`:

    ```yaml
    dependencies:
      - io.ktor:ktor-client-core:2.2.0:
          exported: true
          scope: compile-only
    ```

#### Transitivity

By default, the dependencies of your module are not added to the compilation of dependent modules.
In the following setup, `app` cannot directly use Ktor classes in its code:

<div class="grid" markdown>
```yaml title="lib/module.yaml"
dependencies:
  - io.ktor:ktor-client-core:2.2.0
```

```yaml title="app/module.yaml"
dependencies:
  - //lib #(1)!
```

1. The `//lib` dependency is added to the compilation and runtime of the `app` module (scope `all` by default). It
   brings the transitive dependency on `ktor-client-core` at runtime, but doesn't expose it at compile time.
</div>

To make a dependency accessible to all dependent modules during their compilation, you need to explicitly mark it as
`exported` (this is equivalent to declaring a dependency using the `api()` configuration in Gradle).

=== "Short form"

    ```yaml
    dependencies:
      - io.ktor:ktor-client-core:2.2.0: exported
      - //ui/utils: exported
    ```

=== "Long form"

    ```yaml
    dependencies:
      - io.ktor:ktor-client-core:2.2.0:
          exported: true
      - //ui/utils:
          exported: true
    ```

!!! note

    The long form is necessary when you also need to customize the scope

    ```yaml
    dependencies:
      - io.ktor:ktor-client-core:2.2.0:
          exported: true
          scope: compile-only
    ```

??? info "`exported` is like a scope for transitive consumers"

    We can see `exported` as a way to modify the scope of a transitive dependency in the context of the consuming
    module. For example, say some module named `app` depends on `lib`, which depends on `ktor`. The `ktor` dependency
    is transitively part of the dependencies of `app`.

     * If `lib` doesn't export `ktor`, the `ktor` dependency effectively has a `scope: runtime-only` in `app`
     * If `lib` marks `ktor` as `exported`, the `ktor` dependency effectively has a `scope: all` in `app`

##### When to use `exported`

Ideally, you should use `exported` dependencies as little as possible.
The rule of thumb is that, if your module uses some types from the dependency in its public API, you should mark it as
`exported`. If not, you should probably avoid it.

For example, if you depend on `ktor-client-core` in your module, and you have the following class:

```kotlin
class MyApi(private val client: HttpClient) {
    // ...
}
```

The `HttpClient` type is used in your public constructor, so your consumers will need to see it at compile time.
You should therefore mark `ktor-client-core` as `exported`.

## Library Catalogs

A library catalog associates keys to library coordinates (including the version), and allows adding the same libraries
as dependencies to multiple modules without having to repeat the coordinates or the versions of the libraries.

The Kotlin Toolchain currently supports the following library catalogs:

- one project catalog (user-defined)
- several toolchain catalogs (a.k.a built-in catalogs, such as Kotlin or Compose Multiplatform)

### Project catalog

The **project catalog** is the user-defined catalog for the project.

It is defined in a file named `libs.versions.toml`, and is written in the TOML format[^3] of
[Gradle version catalogs](https://docs.gradle.org/current/userguide/version_catalogs.html#sec:version-catalog-declaration).
It can be located at the root of the project or at `gradle/libs.versions.toml` (the default from Gradle, to ease
migration).

[^3]: Only `[versions]` and `[libraries]` sections are supported from the Gradle format, not `[bundles]` and `[plugins]`.

!!! info "You can only have one project catalog"

    You can choose between `libs.versions.toml` and `gradle/libs.versions.toml`, but you cannot use both at the same
    time.

To use dependencies from the project catalog, use the syntax `$libs.<key>` instead of the coordinates, where `$libs` is
the catalog name of the project catalog, and `<key>` is defined according to the
[Gradle name mapping rules](https://docs.gradle.org/current/userguide/version_catalogs.html#sec:mapping-aliases-to-accessors).

Example:

```toml title="libs.versions.toml"
[versions]
ktor = "3.3.2"

[libraries]
ktor-client-auth = { module = "io.ktor:ktor-client-auth", version.ref = "ktor" }
ktor-client-cio = { module = "io.ktor:ktor-client-cio", version.ref = "ktor" }
ktor-client-contentNegotiation = { module = "io.ktor:ktor-client-content-negotiation", version.ref = "ktor" }
```

```yaml title="app/module.yaml"
dependencies:
  - $libs.ktor.client.auth
  - $libs.ktor.client.cio
  - $libs.ktor.client.contentNegotiation
```

### Toolchain catalogs

The **toolchain catalogs** are implicitly defined, and contain libraries that relate to the corresponding toolchain.
The name of such a catalog corresponds to the name of the toolchain in the [settings section](basics.md#settings).
All dependencies in such catalogs usually have the same version, which is the toolchain version.

For example, dependencies for the Compose Multiplatform framework are accessible using the `$compose` catalog name, and
take their versions from the `settings.compose.version` setting.

To use dependencies from toolchain catalogs, use the syntax `$<catalog-name>.<key>` instead of the coordinates, for
example:
```yaml
dependencies:
  - $kotlin.reflect      # dependency from the Kotlin catalog
  - $compose.material3   # dependency from the Compose Multiplatform catalog
```

Catalog dependencies can still have a [scope and visibility](#transitivity-and-scope) even when coming from a catalog:

```yaml
dependencies:
  - $compose.foundation: exported
  - $my-catalog.db-engine: runtime-only
```

## Managing Maven repositories

The Kotlin Toolchain needs to fetch Maven dependencies from a Maven repository to use them in your project.
This section describes the default repositories and how to configure more.

### Default repositories

| Name          | ID             | URL                              |
|---------------|----------------|----------------------------------|
| Maven Central | `mavenCentral` | `https://repo1.maven.org/maven2` |
| Google        | `mavenGoogle`  | `https://maven.google.com`       |

### Adding repositories

To add more repositories on top of the default ones, add a `repositories` list to your `module.yaml` file:

```yaml title="module.yaml"
repositories:
  - https://repo.spring.io/ui/native/release #(1)!
  - url: https://dl.google.com/dl/android/maven2/ #(2)!
  - id: jitpack #(3)!
    url: https://jitpack.io
```

1. When using just a string, it is used as both the `url` and `id` of the repository.
2. When only the `url` is set, the `id` defaults to the URL. This is equivalent to just using the URL string without the `url:` key.
3. You can use a custom `id` that is different from the URL by specifying the `id:` key explicitly.

### Overriding or disabling default repositories

Declaring a repository with the `id` of a [default one](#default-repositories) replaces it.
This is how you point Maven Central or Google at a company mirror, or add credentials to them:

```yaml title="module.yaml"
repositories:
  - id: mavenCentral
    url: https://repo.mycompany.com/maven-central-mirror
    credentials:
      file: creds.properties
      usernameKey: username
      passwordKey: password
```

Setting `resolve: false` on such an entry disables the default repository instead of replacing it, so dependencies are
never looked up there:

```yaml title="module.yaml"
repositories:
  - id: mavenGoogle
    url: https://maven.google.com #(1)!
    resolve: false
```

1. The `url` is always required, even for a repository that is only disabled.

### The local Maven repository

Use the special `mavenLocal` URL to resolve dependencies from your local Maven repository:

```yaml title="module.yaml"
repositories:
  - mavenLocal
```

This is handy to consume libraries that you install locally, for example while testing them before a release.
The same URL can also be used to [publish](publishing/libraries.md#publishing-to-the-local-maven-repository) into it.

### Authentication

Private Maven repositories require authentication.
The Kotlin Toolchain only supports username/password authentication via a `.properties` file at the moment.
You can configure it this way:

<div class="grid" markdown>
```yaml title="module.yaml"
repositories:
  - url: https://repo.company.com
    credentials:
      file: ../local.properties #(1)!
      usernameKey: my.username
      passwordKey: my.password
```

1. The relative path to a `.properties` file containing the repository's credentials

```properties title="local.properties"
my.username=joffrey.bion
my.password=YouWishYouKnewIt
```
</div>

## Using a Maven BOM

To import a BOM, specify its coordinates prefixed by `bom: `

```yaml
dependencies:
  - bom: io.ktor:ktor-bom:2.2.0
  - io.ktor:ktor-client-core
```

The effects are the following:

* Maven dependencies that are listed in the BOM no longer need a version (e.g., `io.ktor:ktor-client-core`).
  The version from the BOM is used in this case.
* Dependency versions declared in the BOM participate in version conflict resolution.

!!! tip "This also applies to catalog dependencies!"

    If a dependency in the [library catalog](#library-catalogs) is only used in modules that
    declare a BOM that provides a version for it, then the version can be omitted there:

    <div class="grid" markdown>
    ```yaml title="libs.versions.toml"
    [libraries]
    ktor-client-core = "io.ktor:ktor-client-core"
    ```
    ```yaml title="module.yaml"
    dependencies:
      - bom: io.ktor:ktor-bom:3.2.0
      - $libs.ktor.client.core
    ```
    </div>

## SwiftPM dependencies

[Multiplatform modules](../user-guide/multiplatform.md) with Apple platforms can import Objective-C APIs from
Objective-C and Swift code using SwiftPM dependencies:

```yaml
product: ios/app

dependencies:
  - swiftPackage:
      repository: "https://github.com/firebase/firebase-ios-sdk.git"
      version: "12.17.0"
      products: [ "FirebaseAnalytics" ]
```

The list of products available in the package can often be found in the Package documentation or in the
[Package.swift file](https://github.com/firebase/firebase-ios-sdk/blob/33a468adfdb75b53f05a37e7c886ca7c962b5c17/Package.swift#L43).

SwiftPM integration is based on importing Clang modules using [native interop](../user-guide/advanced/native-interop.md).
The import mechanism automatically discovers Clang modules in specified Swift packages and makes all
available modules accessible to Kotlin code — similar to how API visibility works in Swift and Objective-C.

Imported Objective-C APIs are contained in namespaces that start with the `swiftPMImport` prefix and end with the module
name:

```kotlin
// app/src/app.kt
import swiftPMImport.app.FIRAnalytics
import swiftPMImport.app.FIRApp
```

### Set platform constraints

Some SwiftPM dependencies may not compile or provide valid APIs for all Apple platforms in your module. For example, the
Google Maps SDK currently only supports iOS targets. In this case add the SwiftPM dependency to a specific `dependencies`
block:

```yaml
product:
  type: kmp/lib
  platforms: [iosSimulatorArm64, iosArm64, macosArm64]

dependencies@ios:
  - swiftPackage:
      repository: "https://github.com/googlemaps/ios-maps-sdk.git"
      version: "10.6.0"
      products: [ "GoogleMaps" ]
```

The shorthand notation for the version means a [strict version](https://docs.swift.org/swiftpm/documentation/packagedescription/package/dependency/package(url:exact:)/#discussion)
of dependency will apply. Other types of dependencies can be specified using the `type` property:
```yaml
  - swiftPackage:
      repository: "https://github.com/googlemaps/ios-maps-sdk.git"
      version:
        value: "10.6.0" # or branch_foo / revision_sha
        type: from # or branch / revision
```

### Importing local Swift packages

The SwiftPM import mechanism also allows importing Swift packages from the local file system.

```yaml
product: ios/app

dependencies:
  - localSwiftPackage:
      path: /path/to/CryptoKitWrapper
      products: [ "CryptoKitWrapper" ]
```

Such packages can be useful to wrap APIs only accessible in Swift:

```swift
// /path/to/CryptoKitWrapper/Sources/CryptoKitWrapper/CryptoKitWrapper.swift
// CryptoKit is a system library with Swift APIs that are not accessible to Objective-C
import CryptoKit
import Foundation

@objc public class CryptoKitWrapper: NSObject {
    @objc public static func sha256(data: NSData) -> NSString {
        return SHA256.hash(data: data).map { String(format: "%02x", $0) }.joined() as NSString
    }
}
```

and called in Kotlin/Native code:

```kotlin
// src@apple/sha256.kt
import kotlinx.cinterop.ExperimentalForeignApi
import platform.Foundation.NSString
import platform.Foundation.NSUTF8StringEncoding
import platform.Foundation.dataUsingEncoding
import swiftPMImport.lib.CryptoKitWrapper

fun sha256(value: String): String {
    @OptIn(ExperimentalForeignApi::class)
    return CryptoKitWrapper.sha256WithData(
        (value as NSString).dataUsingEncoding(NSUTF8StringEncoding)!!
    )
}
```

### Publishing libraries with SwiftPM dependencies

When a [published library](publishing/libraries.md) declares SwiftPM dependencies, they are published alongside its artifacts so
that consumers of the library know which Swift packages they have to fetch and link. Nothing needs to be configured for
this: the SwiftPM dependencies of the library are described in an additional `-swiftpm-metadata.json` artifact, in the
same format as the one published by the Kotlin Gradle Plugin.

Only the SwiftPM dependencies declared by the library itself are published. The ones declared by their own dependencies
are published by those dependencies and are collected by walking the whole dependency graph.

!!! warning "Libraries depending on local Swift packages can only be published to the local Maven repository"
    [Local Swift packages](#importing-local-swift-packages) are published as the absolute path they had on the
    publishing machine, so only consumers building on that same machine could resolve them reliably. This is why a library that
    depends on local Swift packages can only be published to the local Maven repository (`mavenLocal`), which is
    machine-local as well. Publishing it to any other repository fails with an error, so use remote packages in
    libraries that you share with others.


### docs/src/user-guide/index.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/index.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/index/

---
description: |
  This is the comprehensive documentation of the Kotlin Toolchain.
  Here, you can learn everything about the Kotlin Toolchain concepts and features, and its support for some popular technologies.
---
# User guide

This is the comprehensive documentation of the Kotlin Toolchain.
Here, you can learn everything about the Kotlin Toolchain concepts and features, and its support for some popular technologies.

!!! tip "Not sure where to start?"

    The sections are organized in a logical order, so if you're not sure how to proceed, you can use the
    "Next :material-arrow-right:" button at the bottom of the pages to go with the flow.

For a more hands-on experience, check out the [Getting started](../getting-started/index.md) guide.


### docs/src/user-guide/multiplatform.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/multiplatform.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/multiplatform/

---
description: |
  Learn everything about Kotlin Multiplatform configuration in Kotlin module files: supported platforms, platform
  qualifiers, module layout, and more.
---
# Multiplatform modules

The Kotlin Toolchain was built from the start with [Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform/kmp-overview.html)
in mind. Kotlin Multiplatform is a technology that allows building a single module for different target platforms.

## Supported platforms

In the diagram below, you'll find all supported platforms.
Some target platforms belong to the same _family_ and share some common APIs.

The following diagram shows the hierarchy between all platform families (intermediate nodes) and platforms (leaf nodes):

``` title="Defaut platforms hierarchy"
common
 ├─ jvm
 ├─ android
 ├─ web
 │   ├─ js
 │   ╰─ wasmJs
 ├─ wasmWasi
 ╰─ native
     ├─ linux
     │   ├─ linuxX64
     │   ╰─ linuxArm64
     ├─ mingw
     │   ╰─ mingwX64
     ├─ apple
     │   ├─ macos
     │   │   ├─ macosX64 (deprecated)
     │   │   ╰─ macosArm64
     │   ├─ ios
     │   │   ├─ iosArm64
     │   │   ├─ iosSimulatorArm64
     │   │   ╰─ iosX64
     │   ├─ watchos
     │   │   ├─ watchosArm32 (deprecated)
     │   │   ├─ watchosArm64
     │   │   ├─ watchosDeviceArm64
     │   │   ╰─ watchosSimulatorArm64
     │   ╰─ tvos
     │       ├─ tvosArm64
     │       ├─ tvosSimulatorArm64
     │       ╰─ tvosX64 (deprecated)
     ╰─ androidNative
         ├─ androidNativeArm32
         ├─ androidNativeArm64
         ├─ androidNativeX64
         ╰─ androidNativeX86
```

!!! warning "The platforms listed here are not all equally supported or tested."

## Choosing target platforms

Not all multiplatform modules support all target platforms. Most modules define a limited subset of the target
platforms. To do so, use the `product.platforms` list:

```yaml
product:
  type: kmp/lib
  platforms: [iosArm64, android, jvm]
```

??? note "No platform family shortcuts here"
    The `product.platforms` list may only contain _platform_ names, not _platform family_ names.
    This is to ensure the stability of the platforms list when Kotlin is bumped to a higher version.
    Using family shortcuts could change the list of platforms in a very subtle and implicit way.

## Platform qualifier

In multiplatform modules, some source directories and sections in the configuration files can be platform-specific.
The Kotlin Toolchain defines a special suffix, called the `@platform` qualifier, to mark such platform-specific things.

What follows the `@` sign is the name of a _platform_ or _platform family_. The available platforms and platform
families are described in the [Platforms hierarchy](#supported-platforms) section.

We'll see in the next sections how these directories and settings interact.

## Module layout

Here is an overview of what the layout of a multiplatform module looks like when `jvm`, `iosArm64`, and
`iosSimulatorArm64` platforms are enabled:

--8<-- "includes/module-layouts/kmp-lib.md"

!!! note
    Some other @platform directories were omitted for brevity.

We'll explain what's going on here in the following sections.

### Source dirs

Based on the [platforms hierarchy](#supported-platforms), more common code is visible from more platform-specific code,
but not vice versa:

```
├─ src/
├─ src@native/            # sees declarations from src
├─ src@apple/             # sees declarations from src + src@native
├─ src@ios/               # sees declarations from src + src@native + src@apple
├─ src@iosArm64/          # sees declarations from src + src@native + src@apple + src@ios
├─ src@iosSimulatorArm64/ # sees declarations from src + src@native + src@apple + src@ios
├─ src@jvm/               # sees declarations from src
╰─ module.yaml
```

You can therefore share code between platforms by placing it in a common ancestor in the hierarchy:
code placed in `src@ios` is shared between `iosArm64` and `iosSimulatorArm64`, for instance.

For [Kotlin Multiplatform expect/actual declarations](https://kotlinlang.org/docs/multiplatform-connect-to-apis.html),
put your `expected` declarations into the `src/` folder, and `actual` declarations into the corresponding
`src@<platform>/` folders.

### Resources

The final artifact for each platform gets its resources from `resources` and all `resources@platform` directories that
correspond to this platform of its parent families:

```
├─ resources/          # these resources are copied into the Android and JVM artifact
├─ resources@android/  # these resources are copied into the Android artifact
╰─ resources@jvm/      # these resources are copied into the JVM artifact
```

If different resource directories contain a resource with the same name, the more common resource is overwritten by the
more specific ones.
That is `resources/foo.txt` will be overwritten by `resources@android/foo.txt`.

## Aliases

If the [default hierarchy](#supported-platforms) is not enough, you can define new groups of platforms by giving them
an alias.
You can then use the alias in places where `@platform` suffixes usually appear to share code, settings, or dependencies:

```yaml
product:
  type: kmp/lib
  platforms: [iosArm64, android, jvm]

aliases:
  - jvmAndAndroid: [jvm, android] # defines a custom alias for this group of platforms

# these dependencies will be visible in jvm and android code
dependencies@jvmAndAndroid:
  - org.lighthousegames:logging:1.3.0

# these dependencies will be visible in jvm code only
dependencies@jvm:
  - org.lighthousegames:logging:1.3.0

# these settings will affect both jvm and android code, and the shared code placed in src@jvmAndAndroid
settings@jvmAndAndroid:
  kotlin:
    freeCompilerArgs: [ -jvm-default=no-compatibility ]
```

```
├─ src/
├─ src@jvmAndAndroid/ # sees declarations from src/
├─ src@jvm/           # sees declarations from src/ and src@jvmAndAndroid/
╰─ src@android/       # sees declarations from src/ and src@jvmAndAndroid/
```

## Multiplatform dependencies

When you use a Kotlin Multiplatform library, its platforms-specific parts are automatically configured for each module platform.

Example:
To add the [KmLogging library](https://github.com/DiamondEdge1/KmLogging) to a multiplatform module, simply write

```yaml
product:
  type: kmp/lib
  platforms: [android, iosArm64, jvm]

dependencies:
  - com.diamondedge:logging:2.1.0
```

The effective dependency lists are:

```yaml
dependencies@android:
  - com.diamondedge:logging:2.1.0
  - com.diamondedge:logging-android:2.1.0
```
```yaml
dependencies@iosArm64:
  - com.diamondedge:logging:2.1.0
  - com.diamondedge:logging-iosarm64:2.1.0
```
```yaml
dependencies@jvm:
  - com.diamondedge:logging:2.1.0
  - com.diamondedge:logging-jvm:2.1.0
```

For the explicitly specified dependencies in the `@platform`-sections the general
[propagation rules](#dependencysettings-propagation) apply. That is, for the given configuration:

```yaml
product:
  type: kmp/lib
  platforms: [android, iosArm64, iosSimulatorArm64]

dependencies:
  - //foo
dependencies@ios:
  - //bar
dependencies@iosArm64:
  - //baz
```

The effective dependency lists are:

```yaml
dependencies@android:
  - //foo
```
```yaml
dependencies@iosSimulatorArm64:
  - //foo
  - //bar
```
```yaml
dependencies@iosArm64:
  - //foo
  - //bar
  - //baz
```

## Multiplatform settings

All toolchain settings, even platform-specific can be placed in the `settings:` section:
```yaml
product:
  type: kmp/lib
  platforms: [android, iosArm64]

settings:
  # Kotlin toolchain settings that are used for both platforms
  kotlin:
    languageVersion: 2.3

  # Android-specific settings are used only when building for android
  android:
    compileSdk: 33
```

There are situations when you need to override certain settings for a specific platform only.
You can use `@platform`-qualifier.

Note that certain platform names match the toolchain names, e.g. Android:

- `settings@android` qualifier specifies settings for all Android target platforms
- `settings.android` is an Android toolchain settings

This could lead to confusion in cases like:

```yaml
product: android/app

settings@android:    # settings to be used for Android target platform
  android:           # Android toolchain settings
    applicationId: com.example.app
    compileSdk: 33
  kotlin:        # Kotlin toolchain settings
    languageVersion: 2.3
```

Luckily, there should rarely be a need for such a configuration.
We also plan to address this by linting with conversion to a more readable form:

```yaml
product: android/app

settings:
  android:           # Android toolchain settings
    applicationId: com.example.app
    compileSdk: 33
  kotlin:        # Kotlin toolchain settings
    languageVersion: 2.3
```

For settings with the `@platform`-qualifiers, the [propagation rules](#dependencysettings-propagation) apply.
E.g., for the given configuration:

```yaml
product:
  type: kmp/lib
  platforms: [android, iosArm64, iosSimulatorArm64]

settings:           # common toolchain settings
  kotlin:           # Kotlin toolchain
    languageVersion: 2.4
    freeCompilerArgs: [x]
  android:              # Android toolchain
    compileSdk: 33

settings@android:   # specialization for Android platform
  compose: enabled  # Compose toolchain

settings@ios:       # specialization for all iOS platforms
  kotlin:           # Kotlin toolchain
    languageVersion: 2.3
    freeCompilerArgs: [y]

settings@iosArm64:  # specialization for iOS arm64 platform
  kotlin:           # Kotlin toolchain
    freeCompilerArgs: [z]
```

The effective settings are:

```yaml
settings@android:
  kotlin:
    languageVersion: 2.4   # from settings:
    freeCompilerArgs: [x]  # from settings:
  compose: enabled         # from settings@android:
  android:
    compileSdk: 33         # from settings@android:
```
```yaml
settings@iosArm64:
  kotlin:
    languageVersion: 2.3      # from settings@ios:
    freeCompilerArgs: [x, y]  # merged from settings: and settings@ios:
```
```yaml
settings@iosSimulatorArm64:
  kotlin:
    languageVersion: 2.3      # from settings@ios:
    freeCompilerArgs: [x, y, z]  # merged from settings: and settings@ios: and settings@iosArm64:
```

## Dependency/Settings propagation

Common `dependencies:` and `settings:` are automatically propagated to the platform families and platforms in
`@platform`-sections, using the following rules:

- Scalar values (strings, numbers etc.) are overridden by more specialized `@platform`-sections.
- Mappings and lists are appended.

Think of the rules like adding to Java/Kotlin Maps.

## Interoperability between languages

Kotlin Multiplatform implies smooth interoperability with platform languages, APIs, and frameworks.
There are three distinct scenarios where such interoperability is needed:

- Consuming: Kotlin code can use APIs from existing platform libraries, e.g. jars on JVM (later CocoaPods on iOS too).
  For Kotlin/Native, you can use raw C and Objective-C libraries via the [cinterop](advanced/native-interop.md) integration.
- Publishing: Kotlin code can be compiled and published as platform libraries to be consumed by the target platform's
  tooling; such as jars on JVM, frameworks on iOS (maybe later .so on linux).
- Joint compilation: Kotlin code be compiled and linked into a final product together with the platform languages, like
  JVM, Objective-C, and Swift.

Joint compilation is already supported for Java and Kotlin, with 2-way interoperability: Java code can reference Kotlin
declarations, and vice versa.
So Java code can be placed alongside Kotlin code in the same source folder that is compiled for JVM/Android:

```
├─ src/
│  ├─ main.kt
├─ src@jvm/
│  ├─ KotlinCode.kt
│  ├─ JavaCode.java
├─ src@android/
│  ├─ KotlinCode.kt
│  ├─ JavaCode.java
├─ src@ios/
│  ╰─ ...
╰─ module.yaml
```

In the future, Kotlin Native will also support joint Kotlin+Swift compilation in the same way,
but this is not the case yet.
At the moment, Kotlin code is first compiled into a single framework per `ios/app` module,
and then Swift is compiled using the Xcode toolchain with a dependency on that framework.
This means that Swift code can reference Kotlin declarations, but Kotlin cannot reference Swift declarations.
See more in the dedicated [Swift support](product-types/ios-app.md#swift-support) section.


### docs/src/user-guide/plugins/overview.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/overview.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/overview/

---
description: A bird-eye view of the Kotlin Toolchain plugins features and plans.
---
# Plugins in the Kotlin Toolchain

!!! tip "Important"
    1. It is a preview, and things are guaranteed to change. Try it out and give us your feedback!
    2. Support for KMP is limited; the current preview is focused on JVM-only projects mostly.
       We may cover KMP scenarios better as the plugin subsystem evolves.

You can read this functionality summary or jump right into the [Quick Start guide](quick-start.md).

## Ideas at the core of the preview

Conceptually, any Kotlin Toolchain plugin consists of two parts:

1. A **configurable** part that is quick to read and fully exempt from arbitrary code execution:
    - `plugin.yaml`
    - `@TaskAction` function signatures, `@Configurable` interfaces, and enums

2. An **executable** part that contains arbitrary task‑action implementation code:
    - Normal code in `src/`, including its dependencies — other local modules and libraries

The *configurable* part is used to quickly and safely build the project model for tooling in a _traceable_ way.
This way we can make **project import safe and nearly transparent** and
provide **user‑friendly, actionable diagnostics** that lead to **precise problem locations** —
for example, why tasks are wired the way they are, or why certain Maven dependencies are added one way or another.
Consequently, this part has limited expressiveness; we are exploring how minimal it can be while remaining useful.

On the other hand, the *executable* part is only needed at build execution time and has no significant restrictions.

## Summary of what is currently extensible

Plugins can currently extend the build with custom build actions — [tasks](topics/tasks.md).
Such tasks can receive [configuration](topics/configuration.md), consume file‑system locations (`Path`s), or produce them.
They can _contribute_ specific typed entities to the build and/or _consume_ them from the build.
Tasks can also serve as [checks](topics/checks.md) and [commands](topics/custom-commands.md).

Task actions can consume:

- [Typed contents](topics/tasks.md#consuming-things-from-the-build) from the build:
    - module sources/resources (via built‑in `ModuleSources` configurable, e.g., `${module.kotlinJavaSources}`/`${module.resources}`)
    - module compilation result (via built‑in `CompilationArtifact` configurable, e.g., `${module.jar}`)
    - module runtime/compilation classpath (via built‑in `Classpath` configurable, e.g., `${module.runtimeClasspath}`/`${module.compileClasspath}`)
    - resolve arbitrary Maven dependencies as an ad hoc classpath (via a custom `Classpath` configuration, like `myClasspath: [ "group:name:version", ... ]`)
- arbitrary file trees via specified paths

Task actions can produce:

- [Typed contents](topics/tasks.md#contributing-back-to-the-build) declared in the top‑level `generated:` block:
    - Kotlin/Java sources (via `generated.sources`)
    - resources (via `generated.resources`)
    - cinterop definition files (via `generated.cinteropDefinitions`)
- arbitrary file trees in specified paths

For more information on these features, see the KDocs on these built‑in configurable interfaces.

## Missing functionality

### Planned for upcoming releases

- Packaging and publishing plugins
- Bundled module templates in plugins to contribute to the configuration of the modules they are enabled in
- A simpler way of authoring trivial plugins consisting of a single task, template, etc.
- Dependencies between plugins

### We may consider providing solutions for

- Supporting conditionals/loops in the declarative configuration
- Alternatives to YAML as the configuration language

!!! question "Your requests and reports are welcome!"
    File us a plugins-related issue [here](https://youtrack.jetbrains.com/newIssue?project=KTC&c=Type+Bug&c=tag+amper-plugins-report).


### docs/src/user-guide/plugins/quick-start.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/quick-start.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/quick-start/

---
description: Get started with writing your own build plugins for the Kotlin Toolchain.
---
# Quick start

## How to write a plugin

Here we are going to learn how to write a toy build plugin in the Kotlin Toolchain
that exposes some *external* build‑time data to the application by generating sources.

Our plugin should be able to parse a `.properties` file and generate Kotlin properties out of it.
Later we may implement additional features.
We will name our plugin `build-config`.

The sources of the plugin are available in the [kotlin-toolchain-plugins-tutorial](https://github.com/JetBrains/kotlin-toolchain-plugins-tutorial)
repository on GitHub. You can clone it, checkout the initial revision, and follow the Git log to see the changes made step by step.

### Basic example

Let's start with the following project structure:

<!-- We use python here just to enable annotations -->
```python
<root>/
├─ app/
│  ╰─ module.yaml
├─ build-config/
│  ├─ src/
│  ├─ module.yaml
│  ╰─ plugin.yaml
├─ utils/
│  ╰─ module.yaml
├─ ... #(1)!
╰─ project.yaml
```

1.    Other project modules

The `project.yaml` looks like this:
```yaml title="project.yaml"
modules:
  - app   #(1)!
  - build-config #(2)!
  - utils #(3)!
  - ...   #(4)!

plugins: #(5)!
  - ./build-config
```

1.    Regular module, e.g., `jvm/app`
2.    Our plugin is also a normal module and needs to be listed here
3.    Regular module, e.g., `jvm/lib` that contains generic utilities useful for most modules in the project
4.    There may be other project modules
5.    This is a block where we list our plugin dependencies to [register](topics/structure.md#registering-plugins-in-the-project) in the project.

And the `build-config/module.yaml` looks like this:
```yaml title="build-config/module.yaml"
product: jvm/amper-plugin
```

This is already a valid (although incomplete) Kotlin Toolchain plugin.

It has a *plugin ID* which defaults to the plugin module name (`build-config`).
The plugin ID is the string used to refer to the plugin throughout the project, e.g., to enable/configure it.

Declaring the plugin in the `plugins` section of `project.yaml` is called _registering_ the plugin, and makes it
available to the project, but it is not yet *enabled in* (applied to) any of its modules.
Learn more about it [here](topics/structure.md#registering-plugins-in-the-project).
But it doesn't contain anything useful yet.

Let's start implementing our plugin by writing a [task action](topics/tasks.md#task-action-definition)
that would do the source generation based on the contents of the properties file.

```kotlin title="build-config/src/generateSources.kt"
package com.example

import org.jetbrains.amper.plugins.*

import java.nio.file.Path
import java.util.*
import kotlin.io.path.*

@TaskAction
@OptIn(ExperimentalPathApi::class)
fun generateSources(
    @Input propertiesFile: Path,
    @Output generatedSourceDir: Path,
) {
    // clean the old state if any is present from the previous invocation
    generatedSourceDir.deleteRecursively()

    val outputFile = generatedSourceDir / "properties.kt"

    if (!propertiesFile.isRegularFile()) {
        error("The file $propertiesFile does not exist")//(1)!
    }
    println("Generating sources")//(2)!

    val properties = propertiesFile.bufferedReader().use { reader ->
        Properties().apply { load(reader) }
    }.toMap()

    // need to ensure the output directory structure exists:
    // the Kotlin Toolchain doesn't pre-create it for us
    outputFile.createParentDirectories()

    val code = buildString {
        appendLine("package com.example.generated")
        appendLine("public object Config {")
        for ((key, value) in properties) {
            appendLine("    const val `$key`: String = \"$value\"")
        }
        appendLine("}")
    }
    outputFile.writeText(code)
}
```

1. Throwing an exception causes the task to fail
2. Simple [logging](topics/tasks.md#logging) (structured logging support comes later)

The code can be written in any Kotlin file in any package – there's no convention here.
`@TaskAction` is a marker for a top-level Kotlin function that can be registered as a task.
`@Input`/`@Output` are marker annotations required for `Path`‑referencing action parameters to tell the Kotlin Toolchain how to treat these paths.

!!! info
    The Kotlin Toolchain automatically uses task [execution avoidance](topics/tasks.md#execution-avoidance) based on the contents of `@Input`/`@Output`-annotated paths.

Declaring a task action does nothing by itself yet.
The task with the action must be _registered_ explicitly to become available in modules the plugin is enabled in.
To do that, we need a special file to register tasks and define how they use the plugin's configuration – `plugin.yaml`:

```yaml title="build-config/plugin.yaml"
tasks:
  generate: # (1)!
    action: !com.example.generateSources
      propertiesFile: ${module.rootDir}/config.properties # (2)!
      generatedSourceDir: ${taskOutputDir}
```

1.    Registers the `generate` task
2.    Specifies the conventional location for the source .properties file

Note that the task action's type is specified using the *type tag* — `!com.example.generateSources` — using the fully qualified function name.

As we see here, the `plugin.yaml` file allows [Kotlin Toolchain references](topics/references.md) with the syntax `${foo.bar.baz}`.
Here we use the built‑in reference‑only property `taskOutputDir` to direct our output to the unique task‑associated output directory that the Kotlin Toolchain provides for us.
And `module.rootDir` is the directory of the module the plugin is enabled in.
Learn more about [Kotlin Toolchain-provided reference-only properties](topics/references.md#reference-only-properties).

But we need to make the Kotlin Toolchain aware that our output is, in fact, generated Kotlin sources,
so the build tool can include them in the compilation, IDE can resolve symbols from them, etc.
To do that, we'll add a `generated.sources` block to our `plugin.yaml`:

```yaml hl_lines="7-10" title="build-config/plugin.yaml"
tasks:
  generate:
    action: !com.example.generateSources
      propertiesFile: ${module.rootDir}/config.properties
      generatedSourceDir: ${taskOutputDir}

generated:
  sources:
    - language: kotlin # (1)!
      directory: ${tasks.generate.action.generatedSourceDir}
```

1.    `java` is also possible here; for resources, use `generated.resources` instead

We've added an entry in `generated.sources` block, where we reference our `generatedSourceDir` path and state
that Kotlin sources will be located there after the task is run.

That's it with the plugin for now! Let's enable it in one of our modules (`app`):

```yaml hl_lines="1-2" title="app/module.yaml"
plugins:
  build-config: enabled # (1)!

# ... Other things, like settings, dependencies, etc.
```

1.    `#!yaml <plugin-id>: enabled` is a shorthand; </br>
      `#!yaml <plugin-id>: { enabled: true }` is the full form

If we now run the build, it will fail with an error from our `generateSources` task:
```
ERROR: Task ':app:generate@build-config' failed: java.lang.IllegalStateException: The file /path/to/project/app/config.properties does not exist
        at com.example.GenerateSourcesKt.generateSources(generateSources.kt:19)
```

That's because we haven't created the `config.properties` file yet, and the code of the task checks for that.
Let's fix it and create the file. As declared in the `plugin.yaml` above, the file is expected in
`${module.rootDir}/config.properties`:

```yaml hl_lines="4" title="build-config/plugin.yaml"
tasks:
  generate:
    action: !com.example.generateSources
      propertiesFile: ${module.rootDir}/config.properties
      generatedSourceDir: ${taskOutputDir}
      # ...the rest is omitted for brevity
```

In our case, it is `<root>/app/config.properties`. Let's create it with the following content:

```properties
APP_NAME=My Cool App
```

If we run the build again, we'll see that our generated `com.example.Config` object is present and is visible in the IDE,
and `"Generating sources"` is being logged to the console.

Now let's explore what else we can enhance about our plugin:

- Let's use a third-party library to generate Kotlin code instead of doing it manually.
- Our plugin should also accept values directly from the user configuration in their `module.yaml`, in addition to taking them from the properties file.
- Let's introduce a toy task that just prints all the generated sources to the stdout.

### Adding library dependencies

We often don't implement a plugin from scratch but rather use the existing tool or a library and wrap around it.
The Kotlin Toolchain plugins, being normal Kotlin modules, can depend on other modules and/or external libraries.
Let's use the `kotlin-poet` library to make our Kotlin code generation more robust and convenient.
In addition to that, let's assume we have a `utils` module in the project.
This module is a collection of some utilities that are used across the project – we'd like to use them in our plugin
implementation as well.

```yaml hl_lines="3-5" title="build-config/module.yaml"
product: jvm/amper-plugin

dependencies:
  - com.squareup:kotlinpoet:2.2.0 # (1)!
  - ../utils # (2)!
```

1.    Plugins support external Maven dependencies.
2.    Plugins support depending on another local module, unless this introduces a dependency cycle, see below.

(For the sake of brevity, we are not going to list the code written with `kotlin‑poet` APIs here,
as the exact code is largely irrelevant in our example.)

??? info "Info: no meta‑build in the Kotlin Toolchain — plugins can depend on regular modules"
    The Kotlin Toolchain doesn't have a notion of a _meta‑build_ (e.g., "included builds"/`buildSrc`, etc.).
    Plugin modules are built inside the same build as the other "production" modules.
    This way, plugins can easily depend on any other project modules (like `utils` in our example),
    as long as there are no physical cyclic dependencies between internal actions.
    !!! success "Example: Self‑documenting"
        A documentation plugin can technically be safely applied to itself (enabled in its own module), because when
        the documentation generation runs, the plugin's code itself can already be built and can be executed in a task
        to generate the docs for itself.
    !!! failure "Example: Can't generate resources for itself"
        If a plugin contributes anything to the compilation, it can't be applied to itself,
        because the cyclic dependency is detected:
        ```
        1. task `generateSources` in module `my-plugin` from plugin `my-plugin` (*)
           ╰───> depends on the compilation of its source code
        2. compilation of module `my-plugin` <───────────────╯
           ╰───> needs sources from ──────────────────╮
        3. source generation for module `my-plugin` <─╯
           ╰───> includes the directory `<project-build-dir>/tasks/_my-plugin_generateSources@my-plugin` generated by
        4. task `generateSources` in module `my-plugin` from plugin `my-plugin` (*) <───────────────────────────────╯
        ```

!!! warning
    Currently, Kotlin Toolchain plugins can't depend on other plugins meaningfully,
    other than to share some implementation pieces.
    This is not recommended anyway – use common utility modules instead.

### Adding plugin settings

Until now, our plugin just used the fixed values/paths, hardcoded within the plugin, with no ability to change them on the module level.
Here we'll describe a way to "parameterize" the plugin, so users can configure its behavior.

Suppose we want the user to be able to:

- customize the properties file name
- provide additional properties values

Let's whip up our public plugin settings definition:
```kotlin title="build-config/src/settings.kt"
package com.example

import org.jetbrains.amper.plugins.Configurable

@Configurable
interface Settings {
   /**
    * Properties file name (without extension)
    * that is located in the module root.
    */
   val propertiesFileName: String get() = "config"

   /**
    * Extra properties to generate in addition to the ones read from the
    * properties file.
    */
   val additionalConfig: Map<String, String> get() = emptyMap()
}
```

!!! tip inline end "Let's be nice and use KDocs!"
    The provided KDocs are going to be visible in the IDE in the tooltips for plugin settings in `module.yaml`.

Such an interface acts like a *YAML schema* to describe the configuration our plugin may receive from the user.
For that we need the `@Configurable`-annotated public interface with the properties of [*configurable* types](topics/configuration.md#configurable-types) and
optional [*default* values](topics/configuration.md#default-values), expressed as *default getter implementations*.

Now we need to tell the Kotlin Toolchain which of our [`@Configurable` declarations](topics/configuration.md#configurable-interfaces)
is the root of the plugin settings that users can configure in their module files.
In our case, it's `com.example.Settings`:
```yaml hl_lines="5-6" title="build-config/module.yaml"
product: jvm/amper-plugin

dependencies: # ...

pluginInfo:
  settingsClass: com.example.Settings
```

!!! tip
    It is good practice to provide reasonable defaults for *all* the plugin settings if possible,
    so the user still can use the plugin right away by simply having written `build-config: enabled`.

This way, we can now configure our plugin in the app's `module.yaml`:
```yaml hl_lines="3-6" title="app/module.yaml"
plugins:
  build-config:
    enabled: true # (1)!
    propertiesFileName: "konfig" # (2)!
    additionalConfig:
      VERSION: "1.0"
```

1.    We still need to enable our plugin explicitly.
2.    Overrides the default "config" value from Kotlin.

!!! warning
    It is not yet possible to use references (`${...}`) in `module.yaml` files or access the module configuration tree from `plugin.yaml`.
    We are planning on supporting this in some quality in the following releases.

But wait! We've added the plugin settings and even used them to customize the plugin behavior.
But we haven't wired them to our task! Let's fix that.

First on the Kotlin side:
```kotlin hl_lines="6" title="build-config/src/generateSources.kt"
// ...
@TaskAction
fun generateSources(
  @Input propertiesFile: Path,
  @Output generatedSourceDir: Path,
  additionalConfig: Map<String, String>, //(1)!
) {
  // ...
  // don't forget to process properties passed via the additionalConfig parameter
  // ...
}
```

1.    `additionalConfig: Map<String, String>` parameter does not require an `@Input` annotation,
      because all "plain data" (no references to `Path` within the type) parameters are already considered as task inputs.

And on the "declarative" side:
```yaml hl_lines="4-6" title="build-config/plugin.yaml"
tasks:
  generate:
    action: !com.example.generateSources
      propertiesFile:
        ${module.rootDir}/${pluginSettings.propertiesFileName}.properties
      additionalConfig: ${pluginSettings.additionalConfig}
      generatedSourceDir: ${taskOutputDir}

generated:
  sources:
    - language: kotlin
      directory: ${tasks.generate.action.generatedSourceDir}
```

`pluginSettings` is a global reference-only property that contains the configured plugin settings for each module the plugin is enabled in.
In our case the type of `pluginSettings` would be `com.example.Settings` which we specified in `pluginInfo.settingsClass`.

So, e.g., when the plugin is enabled in the `app` module in our example when we refer to the `${pluginSettings.propertiesFileName}` in `plugin.yaml`,
we would get the `"konfig"` value the user specified in their `plugins.build-config.propertiesFileName` in `app/module.yaml`

!!! tip
    Remember to rename the file `config.properties` to `konfig.properties`.

### Adding another task

As planned, let's now add another task to the plugin that simply reads the already generated sources and prints them to stdout.

```kotlin title="build-config/src/printSources.kt"
package com.example

// import ...

@TaskAction
fun printSources(
  @Input sourceDir: Path,
) {
  sourceDir.walk().forEach { file ->
    println(file.pathString)
    println(file.readText())
  }
}
```

```yaml hl_lines="7-9" title="build-config/plugin.yaml"
tasks:
  generate:
    action: !com.example.generateSources
      # ...
      generatedSourceDir: ${taskOutputDir}

  print:
    action: !com.example.printSources
      sourceDir: ${generate.action.generatedSourceDir}
```

In the line `sourceDir: ${generate.action.generatedSourceDir}` we reference an `@Output` path of another task.
In addition to automatic execution avoidance for individual tasks, the Kotlin Toolchain automatically infers task dependencies based on matching `@Input` paths with `@Output` paths.
In our example it means that if the task `generate` has a path `/generated/sources` in the `@Output` position, and the task `print` has the *matching* path in the `@Input` position, then `print` will depend on the `generate`.
More on [task dependencies here](topics/tasks.md).

!!! info
    If a task has no declared `@Output`s (like `print` in our example), then no execution avoidance is done for it — it will always run the action.
    This is done because tasks without outputs are almost always introduced for side effects, e.g., diagnostics or deployment.

Now we've added the `print` task, we'd like to use it.
Unlike the `generate` task, it doesn't declare any outputs that are contributed back to the build, so it won't be executed automatically when build/test/run is invoked.
So, to [run](topics/tasks.md#run-a-task) a task manually, one must use the following CLI command:

```shell
./kotlin task :app:print@build-config
```

That's it for this tutorial!
You can study some specific topics about Kotlin Toolchain plugins and/or go try to write one yourself.

## Learn more

!!! info "_Consuming things from_ the Kotlin Toolchain build"
    See the dedicated documentation [section](topics/tasks.md#consuming-things-from-the-build) with examples.

!!! tip
    There are plugins that we ourselves have implemented and are already [using in the Kotlin Toolchain]({{ repo_filetree_url }}/build-sources).
    Feel free to take a look!

    - Protobuf
    - Binary Compatibility Validator
    - a couple of purely internal ones, like `amper-distribution`

If you haven't already, check the more detailed reference on the specific topics:

- [Plugin Structure](topics/structure.md)
- [Configuration](topics/configuration.md)
- [References](topics/references.md)
- [Tasks](topics/tasks.md)


### docs/src/user-guide/plugins/topics/checks.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/topics/checks.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/topics/checks/

---
description: Checks are tasks that validate your application or the code base and report any issues found.
---
# Checks

Checks are tasks that validate your application or the code base and report any issues found.

## Running checks

To run checks, one can use the `check` command. If no arguments are provided, the command will launch all the tests
(similar to the `test` command) and all the checks registered in the plugins.

To run only a subset of checks, pass them as arguments to the `check` command:

```shell
$ ./kotlin check detekt apiCheck
```

!!! note
    To get the name of the checks available in the project run `./kotlin show checks`.

If you want to run all the checks except some, you can use the `--skip` option:

```shell
$ ./kotlin check --skip tests  # Will run all the checks except the built-in 'tests' checker
```

It is also possible to run checks only for some modules by passing the module name in the `--module` option (can be repeated):

```shell
$ ./kotlin check --module api --module core  # Will only run checks in the 'api' and 'core' modules
# or
$ ./kotlin check -m api -m core
```

## Create checks

To create a check, you need to [write a task](tasks.md) and register it as a check.

To register a task as a check, add it to the `checks` section of the `plugin.yaml`:

```yaml title="plugin.yaml"
tasks:
  lint:
    action: !kotlinJavaLint
      sources: ${module.kotlinJavaSources}

checks:
  - lint  # Can be called via `./kotlin check lint`

  # You can customize the name of the check using the full form
  - name: myLint  # Can be called via `./kotlin check myLint`
    performedBy: lint
```

!!! note
    To fail a check, the underlying task should throw an exception during the task execution.


### docs/src/user-guide/plugins/topics/configuration.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/topics/configuration.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/topics/configuration/

---
description: A guide to the Kotlin Toolchain's plugin configuration system.
---
# Configuration

This section provides details on how to configure tasks and plugin settings, how the schema works, default values and more.

!!! question "YAML?"
    The Kotlin Toolchain currently uses "Kotlin Toolchain-flavored" YAML as the configuration language.
    YAML is flexible, and it allowed us to move fast with prototyping solutions, plugins included.
    However, we are aware of YAML's shortcomings and are exploring the possibility of replacing YAML with a custom
    language tailored for our needs in the future.

## Configurable types

**Configurable types** are types that the Kotlin Toolchain allows in plugin and task configurations.
Their values are set in YAML configurations, and used in Kotlin _task actions_.

The following table lists the configurable types and their Kotlin and YAML representations:

| Configurable type             | Kotlin type                         | YAML structure                          |
|-------------------------------|-------------------------------------|-----------------------------------------|
| `string`                      | `kotlin.String`                     | scalar                                  |
| `boolean` (`true` \| `false`) | `kotlin.Boolean`                    | scalar                                  |
| `integer`                     | `kotlin.Int`                        | scalar                                  |
| `path`                        | `java.nio.file.Path`                | scalar                                  |
| `enum E`                      | `enum class E`                      | scalar                                  |
| `sequence [T]`                | `kotlin.collections.List<T>`        | sequence                                |
| `mapping {string : T}`        | `kotlin.collections.Map<String, T>` | mapping/sequence of pairs               |
| `object T`                    | `@Configurable interface T`         | mapping + [others](#shorthand-notation) |
| `T` \| `null`                 | `T?`                                | "null" scalar                           |

Task action parameters and properties in `@Configurable` interfaces are only allowed to be of _configurable_ types.

!!! note
    Currently, any custom configurable type — for example, a `@Configurable` interface or an enum —
    defined in plugin `A` cannot be reused in plugin `B`, even if the module of plugin `A` has module `B` as its dependency.
    The tool will issue an "Unexpected schema type" diagnostic.
    This restriction may be lifted in the future.

There are also built‑in [variant types](#variant-types), but the mechanism is not yet allowed in user code.

## Configurable interfaces

A configurable interface is a public Kotlin interface annotated with the `@Configurable` annotation.
The following restrictions apply to this interface:

- methods, superinterfaces, generics are not allowed
- it may only have read-only non-extension (`#!kotlin val`) properties
- all its properties must be of a _configurable type_ themselves
- its properties may have a default getter implementation, depending on their type.
  See the [Default values](#default-values) section.

```kotlin title="Valid configurable declarations"
@Configurable
interface MySettings {
    /**
    * Note: KDocs on configurable entities are visible to the tooling
    */
    val booleanSetting: Boolean
    val intSetting: Int
    val stringSetting: String
    val nested: Nested
    val pathSetting: Path
    val mapSetting: Map<String, String>
    val listSetting: List<Nested>
}

@Configurable
interface Nested {
    val enumSetting: MyEnum
    val nullableStringSetting: String?
}

enum class MyEnum { Hello, Bye }
```

### Plugin settings

A `@Configurable` interface may be specified in a plugin's `module.yaml` to expose it as user‑facing plugin settings:
```yaml title="module.yaml"
pluginInfo:
  settingsClass: com.example.MyPluginSettings
```

The property with the name `enabled` is reserved in such interfaces.

Then the object with this type (e.g., `com.example.MyPluginSettings | null`) becomes available under `plugins.<plugin-id>`
in every module in the project.
An additional synthetic boolean `enabled` [shorthand](#shorthand-notation) property is present in the object to control
if the plugin is enabled in the module or not.

## Enums

Generally, any enum is allowed in the configuration. You may want to specify custom names for the enum constants to be
used in configuration, using the `#!kotlin @EnumValue` annotation.
Otherwise, the `name` of the entry is used in the configuration.

=== "Kotlin"
    ```kotlin
    enum class MyEnum {
        Hello,
        @EnumValue("byeBye")
        Bye,
    }
    ```
=== "YAML"
    ```yaml
    myEnum1: Hello
    myEnum2: byeBye
    ```

## Default values

Properties and task action parameters are allowed to have default values specified in Kotlin.

Properties use _default getter implementation_ syntax. The getter must have an _expression body_:

```kotlin
@Configurable interface Settings {
    val myBoolean get() = false
    val myString get() = "default"
}
```

Task parameters use the regular default value syntax:

```kotlin
@TaskAction fun myAction(
    myBoolean: Boolean = false,
    myString: String = "default",
) { /*...*/ }
```

| Configurable type              | Supported explicit default values                     |
|--------------------------------|-------------------------------------------------------|
| `string`, `boolean`, `integer` | Kotlin constant expression of the appropriate type    |
| `enum E`                       | enum constant references, e.g., `E.Constant`          |
| `path`                         | not supported yet                                     |
| `sequence [T]`                 | `emptyList()`, `listOf(...)` with constant elements   |
| `mapping {string : T}`         | `emptyMap()`                                          |
| `T` \| `null`                  | `null` (not required - implicit default)              |
| `object T`                     | not supported (instantiated implicitly, see the note) |

!!! note "Defaults for properties of object types"
    Properties of an object type can't have an explicit default value.
    Instead, all objects are instantiated using the default values of their properties.
    If the object type has any properties without defaults itself, then it is **not** instantiated by default.

    !!! example "Example - SomeSettings"
        ```kotlin
        @Configurable interface SomeSettings {
            val foo: Foo  // has default - `Foo` can be instantiated by default
            val bar: Bar  // no default - `Bar` has required properties
        }

        @Configurable interface Foo {
            val quu1: String get() = "hello"  // (has default - optional in YAML)
        }

        @Configurable interface Bar {
            val quu2: String  // (no default - required in YAML)
        }
        ```

## Advanced

!!! info
    Although these features are present in the typing/configuration system and are used in some built‑in APIs,
    they are **not yet ready** to be used by plugin authors in their own Kotlin code.

You may read the following sections at your leisure if you seek to better understand
how dependency notation, task actions or "short forms" work in the Kotlin Toolchain.

### Shorthand notation

Some built‑in `@Configurable` interfaces, e.g., `Classpath`, allow the "shorthand" notation.
They have a property marked with the `#!kotlin @Shorthand` internal annotation.
This enables objects of the type to be constructed in a "short" form: not from the YAML mapping, but from the
value of the type that the shorthand property has. Other properties are then set to their default values.

For example, `#!yaml classpath: [ "foo:bar:1.0" ]` is a short form of
```yaml
classpath:
  dependencies: [ "foo:bar:1.0" ]
```
because the `dependencies` property is marked as a "shorthand".

!!! warning
    Shorthands do not currently work with references.
    E.g., if there's a property `foo` of the `sequence[Dependency]` type,
    then `#!yaml classpath: ${foo}` will not work. So, the expanded form `#!yaml classpath: { dependencies: ${foo} }` is
    required.

The special case for the shorthand notation is when the shorthand property is a boolean.
Then, instead of the `true` keyword, one needs to write the property name itself, e.g., `enabled`.
For example, [plugin settings](#plugin-settings) have an implicit synthetic `enabled` property which is a shorthand.

### Variant types

On the Kotlin side, they are modeled as a `@Configurable` `sealed` interface.
When a variant type is expected, there is a need to express which exact variant is being provided in the configuration.
This ability to express the exact type is not yet designed in the Kotlin Toolchain and generally looks unintuitive in YAML.

An example of variant type is the built‑in `Dependency` type, which can be a local module dependency (`Dependency.Local`)
or an external Maven dependency (`Dependency.Maven`). Each of these subtypes has a `@DependencyNotation`-annotated property.

The discrimination between the subtypes is done based on the value of that property:

- if the value starts with a `.`, it is read as a local module dependency
- otherwise, it is read as a Maven dependency

#### Task action types

Technically, task's `action` property also has a variant type.
This type is synthetic, and its variants are also synthetic types
that are based on all the signatures of all the `@TaskAction` functions in the plugin,
so all the task parameters become properties with the correspodning types.
And in this case an **explicit YAML type tag** is required to communicate the exact type.

### docs/src/user-guide/plugins/topics/custom-commands.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/topics/custom-commands.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/topics/custom-commands/

---
description: Custom commands are tasks that perform side effects extending the build capabilities.
---

# Custom commands

Custom commands are tasks that perform side effects extending the build capabilities. E.g., such tasks can print a report to the console,
update the linter baseline, upload artifacts to a custom repository, etc.

## Running custom commands

To run a command, one can use the `do` command followed by the command name.

```shell
$ ./kotlin do updateDetektBaseline
```

!!! note
    To get the name of the commands available in the project run `./kotlin show commands`.

It is also possible to run commands only for some modules by passing the module name in the `--module` option (can be repeated):

```shell
$ ./kotlin do updateDetektBaseline --module api --module core  # Will update baseline only for the 'api' and 'core' modules
# or
$ ./kotlin do updateDetektBaseline -m api -m core
```

## Create custom commands

To create a custom command, you need to [write a task](tasks.md) and register it as a command.

To register a task as a custom command, add it to the `commands` section of the `plugin.yaml`:

```yaml title="plugin.yaml"
tasks:
  updateBaseline:
    action: !runDetektForBaseline
      sources: ${module.kotlinJavaSources}
      outputFile: ${module.rootDir}/detekt/baseline.xml

commands:
  - updateBaseline  # Can be called via `./kotlin do updateBaseline`

  # You can customize the name of the command using the full form
  - name: updateDetektBaseline  # Can be called via `./kotlin do updateDetektBaseline`
    performedBy: updateBaseline
```

### docs/src/user-guide/plugins/topics/references.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/topics/references.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/topics/references/

---
description: Learn how to use Kotlin Toolchain references in YAML for effective plugin configuration wiring.
---
# References

The Kotlin Toolchain uses its own value‑reference system using the `${...}` syntax.
Throughout the documentation this syntax is referred to as **Kotlin Toolchain references** or simply **references**.
Currently, its usage is limited to plugin configuration files (`plugin.yaml`).

!!! info
    Standard YAML anchors (`&`) and aliases (`*`) are not supported in the Kotlin Toolchain.

## Syntax

References are specified using the `${...}` syntax.
Inside the braces a **property path** is specified — one or more dot‑separated reference parts, e.g., `${start.one.two.three}`

### String interpolation

One or more references can be embedded in YAML scalar values using **string interpolation**.
This works for properties that expect either `string` or `path` types.

- For strings: `prefix-${some.name}-suffix`
- For paths: `base/${something.dir}/${file.name}.name`

References pointing to values of `string`, `path`, `integer`, or `enum` can be used in string interpolation.

!!! note
    References inside mapping keys are not yet allowed.
    So constructions like this are not permitted:
    ```yaml
    myMap:
      ${module.name}: "value"
    ```

## Reference resolution

Assume we have a reference `${foo.bar.baz}`:

- `foo` is the _starting part_
- `bar` and `baz` are the remaining parts

Reference resolution is done relative to the location of the reference in the value tree.

1. The _starting part_ is resolved, i.e., the _property_ with the name matching the _starting part_ is found,
   **searching upward in the _lexical scopes_**.
2. The remaining parts are resolved consequently as member-properties against the starting value.

The _lexical scope_ consists of all property names in the given YAML mapping, including names that are implicitly present there.
Such implicit properties are:

- properties that are not specified explicitly but have [default values](configuration.md#default-values)
- [reference-only](#reference-only-properties) properties

!!! example "Example: how scopes are defined"
    ```yaml
    sibling-object:
      foo: 1
      bar: 4 # scopes here: (1)
    object:
      # foo: 1 (by default)
      # provided: 2 (reference-only)
      list:
        - quu: 'a'
          buu: 'b' # scopes here: (2)
      baz: 3
      bar: 4 # scopes here: (3)
    ```

    1.    (in the order of the lookup):

          1. `{foo, bar}`
          2. `{sibling-object, object}`

    2.    (in the order of the lookup):

          1. `{quu, buu}`
          2. `{foo, provided, list, baz, bar}`
          3. `{sibling-object, object}`

    3.    (in the order of the lookup):

          1. `{foo, provided, list, baz, bar}`
          2. `{sibling-object, object}`

Cyclic references are not allowed!
This includes references that ultimately point to each other or to a direct sub- or super-tree of each other.

!!! info
    There is no way to refer to the list element (using indexes or otherwise).
    So `${myList.0.foo}` is not possible.

!!! info
    Not every built‑in property in `plugin.yaml` can be referenced (be the final value that a reference resolves to).
    Some properties are there purely as configuration DSL/skeleton/sections, e.g., the `generated` block or the `tasks` map.
    Referencing these things directly makes no sense and is forbidden.
    They can, however, appear as the starting/intermediate reference part, e.g., `tasks.myTask.action.myInput`.

### Type compatibility

The resolved value's type must be assignable to the property's type:

- `null` values are assignable to nullable (`| null`) types.
- `string`, `path`, `integer`, and `enum` values are assignable to `string` properties.

## Reference-only properties

The properties below are available for referencing in `plugin.yaml` and are read‑only.
Their values are provided by the Kotlin Toolchain itself, and they are designed to provide the plugin author
with the necessary information to configure the plugin logic.

### Global

These properties are available in the root scope:

```yaml
# module: { ... }
# pluginSettings: { ... }

tasks:
  myTask: {...}
```

| Property path              | Type                                                          | Description                                                                                                           |
|----------------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| `pluginSettings`           | the type specified in `pluginInfo.settingsClass`              | The plugin’s settings object from the `plugins.<plugin-id>` block of the module the plugin is enabled in.             |
| `module.name`              | `string`                                                      | Module display name.                                                                                                  |
| `module.rootDir`           | `path`                                                        | Absolute path to the module root (where `module.yaml` is).                                                            |
| `module.runtimeClasspath`  | `Classpath`                                                   | Resolved runtime classpath (JVM, main).                                                                               |
| `module.compileClasspath`  | `Classpath`                                                   | Compile classpath plus the module’s compilation result.                                                               |
| `module.kotlinJavaSources` | `ModuleSources`                                               | Kotlin and Java sources (JVM, main).                                                                                  |
| `module.resources`         | `ModuleSources`                                               | Resources (JVM, main).                                                                                                |
| `module.jar`               | `CompilationArtifact`                                         | Compiled JAR (JVM, main).                                                                                             |
| `module.classes`           | `CompilationArtifact`                                         | Directory with the compiled classes (JVM, main).                                                                      |
| `module.self`              | `Dependency.Local`                                            | A dependency pointing to the module itself                                                                            |
| `module.settings.**`       | depends on the actual setting type: `string`, `boolean`, etc. | The settings of the module where the plugin is enabled. For example, `module.settings.publishing.version`.            |
| `project.rootDir`          | `path`                                                        | Absolute path to the project root where `project.yaml` (or `module.yaml`) is for multi- (or single-) module projects. |

!!! note
    * `pluginSettings` is defined only if a plugin has a [settings class](configuration.md#plugin-settings).
    * In a multiplatform module, `module.settings.**` provides access only to the `common` settings. Platform qualifiers, such as `@jvm`, are not yet visible to plugins.

### Task-scoped

These properties are available in the lexical scope for every task:

```yaml
tasks:
  myTask:
    # taskOutputDir
    action: {...}
```

| Property path    | Type   | Description                                   |
|------------------|--------|-----------------------------------------------|
| `taskOutputDir`  | `path` | Unique output directory for the given task.   |

!!! warning
    Sometimes a user‑defined property may clash with another one or with a reference‑only one.
    For example:
    ```yaml
    action: !myAction
      module: ${module.name}
    ```
    As the lookup of the starting part happens upwards rather than from the root,
    this will lead to a cyclic‑reference error.
    So instead of the reference-only `module` from the root scope the resolution will find the `module` property in the current scope.
    These reference resolution shortcomings are known;
    for now, avoid name clashes to prevent such situations.

### docs/src/user-guide/plugins/topics/structure.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/topics/structure.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/topics/structure/

---
description: Learn everything about the structure of Kotlin Toolchain plugin modules and how to use them in your project.
---
# Plugin structure

A plugin is a standard Kotlin module with the `jvm/amper-plugin` product type.
It has a regular `module.yaml` build file with an additional [`pluginInfo` section](../../../reference/module.md#plugininfo).

In addition, a plugin has a `plugin.yaml` file, where [tasks](tasks.md) are registered and configured.

The implementation of the tasks (the plugin's logic) is written in Kotlin in the `src` directory.

??? question "Planned: simple cases – simpler structure"
    There can be simpler cases for custom build logic for which having a full-blown plugin may be overkill.
    For example, a single ad-hoc task action that is only needed in one module.

    We are planning to improve UX for such cases and provide a more laconic way to express them.

Each plugin has an **ID**, which defaults to its module name.
The **plugin ID** is used across the project to refer to the plugin, e.g., when enabling it or in diagnostic messages.

??? info "The plugin ID can be customized"
    For example:
    ```yaml title="build-config/module.yaml"
    pluginInfo:
      id: "build-konfig"
    ```
    This changes the ID from the default `build-config` to `build-konfig`.

    :warning: Changing the default ID makes little sense if we are not sharing the plugin between projects, which is not supported yet.
    Currently, the ID string doesn't have a well-defined format, so leaving the ID at its default is a good idea.

## Registering plugins in the project

Kotlin Toolchain plugins are module-level plugins – they are enabled per module.
There is no such concept as a project-wide plugin in the Kotlin Toolchain.

To make a plugin available in the project, it must be _registered_ by listing
the dependency on it in the [`plugins` section](../../../reference/project.md#plugins) of the `project.yaml` file:
```yaml
modules:
  - ...
  - plugins/my-plugin

plugins:
  - ./plugins/my-plugin
```

Registered plugins are not yet _enabled_ anywhere.
One must enable them manually in each module where they are needed.

There may be cases where a plugin is developed as part of the project, but not needed _in the project itself_.
Then such a plugin is present in the `modules` list, but not included in the `plugins` list.

??? note "Similar to `apply false` in Gradle..."
    The Kotlin Toolchain's approach to registering plugins project-wide and enabling them per-module is somewhat similar to the
    recommended approach in Gradle. There one lists plugins at the project level with the `apply false` clause and
    then enables them where needed.

## Enabling plugins

Plugins can be enabled and [configured](configuration.md#plugin-settings) like this:

=== "module.yaml (shorthand)"

    Just to enable the plugin and leave the default configuration:
    ```yaml
    plugins:
      <plugin-id>: enabled
    ```

=== "module.yaml (expanded)"

    To enable the plugin and configure the plugin settings:
    ```yaml
    plugins:
      <plugin-id>:
        enabled: true
        # other options
    ```

!!! tip
    If many modules use the same plugin, potentially even using some common settings for it,
    then it may make sense to use a dedicated [module template](../../templates.md)
    that enables and configures the plugin.



### docs/src/user-guide/plugins/topics/tasks.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/plugins/topics/tasks.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/plugins/topics/tasks/

---
description: |
  Learn how to implement and register custom tasks in Kotlin Toolchain plugins, and how they are executed.
---
# Tasks

## Task action definition

Task actions are top-level Kotlin functions annotated with `@TaskAction`.
Restrictions for a task action function:

- must be a top-level, public function
- must return `Unit`
- must not be an extension, generic, `suspend`, `inline`, or have context parameters
- parameter types must be [configurable types](configuration.md#configurable-types)

Parameters are allowed to have default values as per [configurable defaults](configuration.md#default-values).

### Path parameters

Parameters of type `Path` require an explicit role:

- `@Input` if the path points to files/directories read by the action
- `@Output` if the path points to files/directories written by the action

The requirement applies transitively: if a parameter’s type contains a `Path` anywhere inside,
the parameter must still be marked with either `@Input` or `@Output`,
so the build tool knows their semantics.

!!! example
    Examples of types that require the parameters to be annotated with input/output marker:

    - `List<Path>`
    - `Map<String, Path>`
    - `Distribution`, defined as:
      ```kotlin
      @Configurable interface Distribution {
        val manifestPath: Path
        val binaryPath: Path
      }
      ```
    - built‑in configurable interfaces that request files, e.g., `ModuleSources`, `Classpath`, etc.

!!! info
    Special built‑in configurable interfaces that are used to request _files_ from the build — such as `ModuleSources`, `Classpath`, or `CompilationArtifact` —
    are **always required to be annotated with `@Input`**.

All non‑`Path`‑referencing parameters are considered **inputs** and do not require any additional annotations.

## Tasks runtime

Tasks are executed inside an isolated JVM environment, and no guarantees are made about the state of static globals from
one task action invocation to the other.

At the moment tasks are effectively executed inside the Kotlin Toolchain JVM using an isolated plugin classloader
that contains only the plugin's runtime classpath.
This concrete implementation is very much likely to change in the future, so it is advised not to rely on it.

### Runtime API

There is no currently available runtime API exposed for tasks, besides the configuration system.
So plugin authors are free to use whatever libraries they need to implement things.
In the future some runtime APIs that the Kotlin Toolchain can provide and support will be added.

#### Logging

Use `System.out/err`, the Kotlin Toolchain will associate the output with the task name in its build log.
Structured logging support is coming soon.

## Execution avoidance

The Kotlin Toolchain uses a built‑in execution‑avoidance mechanism for task actions by default.
When not disabled, the Kotlin Toolchain decides whether to rerun an action based on:

- the action execution classpath changes (if the action code is recompiled, tasks using the action need to be rerun)
- effective values of the action arguments that are non‑paths, including property values of configurable interfaces, recursively
- the state of all gathered file-tree inputs and file-tree outputs declared via `@Input`/`@Output`

!!! note
    Currently, only file attributes and modification time are inspected to compute if a file tree changed.
    No file content checking is performed.

This behavior is controlled per action by the `executionAvoidance` parameter of `@TaskAction` annotation:

- `ExecutionAvoidance.Automatic` (default) — compute up‑to‑dateness as described above. If a task action declares no outputs, it always re‑runs.
- `ExecutionAvoidance.Disabled` — always re‑run the action regardless of inputs/outputs.
   Use this if the task has side effects and/or its up‑to‑date state needs to be computed in a more complex way.

!!! tip
    When implementing the desired build logic as task actions, keep the execution avoidance in mind. For example, for
    a deployment plugin that builds and publishes a distribution, it is better to have two separate tasks: `build` and `publish`.
    The `build` task can be "incremental" and benefit from automatic execution avoidance because it's easy to declare its inputs and outputs;
    while `publish` task has undeclarable side effects and cannot be incremental at the build system level.

## Task Dependencies

Dependencies between user‑registered tasks are inferred automatically from matching `@Input` and `@Output` paths in their actions:

- If task A declares an `@Output` path and task B declares an `@Input` path that _matches_ it, the Kotlin Toolchain adds a dependency from B to A.
- Paths are considered _matching_ when they are either equal or one is an ancestor or descendant of the other.
  For example:

    - `/foo/bar` and `/foo/bar/out.txt` are matching
    - `/foo/bar` and `/foo/baz` are not matching

!!! info
    If an `@Input` points inside the build directory but no task produces a matching `@Output`, a warning is issued to help catch misconfigured paths.

There is no way to specify task dependencies **manually** for now.

### Disabling dependency inference for a particular input

Use `@Input(inferTaskDependency = false)` on a path parameter when you do not want a dependency to be inferred, even if another task writes to the same path.

!!! example
    This is needed for “baseline” files where an “update” task writes the baseline and a “check” task reads and compares it.
    If a dependency were inferred, “update” would always run before “check”, hiding problems.

    A good example of this case could be seen in the [Binary Compatibility Validator]({{ repo_filetree_url }}/build-sources/binary-compatibility-validator/plugin.yaml).

!!! note
    Disabling dependency inference on an input with `@Input(inferTaskDependency = false)` only affects task wiring.
    The file(s) pointed to by that input are still considered for execution‑avoidance decisions.

## Task Registration

Tasks are registered declaratively in the plugin’s `plugin.yaml` under the `tasks` map.
Each entry creates a task instance with a short name (the map key):

```yaml
tasks:
  myTaskName:
    action: !fully.qualified.function.name
      param1: ...
      param2: ...
```

The task action is specified using the `action` property.
This property requires an explicit YAML type tag, in this example `!fully.qualified.function.name`, to express
which exact action the task uses.
The tag starts with the bang (`!`) and then goes the fully qualified name of the Kotlin `@TaskAction` function.
There is a [note](configuration.md#task-action-types) on how this works on the configuration level.

The properties of the `action` object correspond to parameters of the Kotlin function.

The same task action can be registered multiple times under different task names and with different argument values.
Tasks are registered once in `plugin.yaml`, but they are instantiated per module where the plugin is enabled.

??? question "Why does the concept of a task feel split between Kotlin and YAML?"
    As we want to provide the best tooling and IDE assistance, we want the most information available "declaratively"
    so it can be easily traced and made available quickly and safely.

    The build tool still needs to preprocess Kotlin code to extract task signatures and configurable types.
    So we want to have the least amount of information in Kotlin, mostly only implementation.

    Custom task actions can be reused multiple times in different tasks.
    Also, there can be shared/built‑in universal task actions like `copy`, `download`, `unzip`, etc.

    So registering a new task can be as easy as dropping a few lines of YAML (for now) and reusing the ready task action.

    Now, inputs/outputs markup is done in Kotlin because it is inherently bound to the action itself
    (if the action reads from the file, it is an input),
    while declaring the kind of generated content in `generated:` is not necessarily so: a generic `unzip` action may be
    actually unzipping some sources, and only a concrete plugin may know that, so it needs to convey it at the registration site.

### Naming and addressing

The task name is local to the plugin. Different plugins may use the same task names without conflicts.

#### Internal name

In logs and in the CLI, a task is addressed as `:<module-name>:<task-name>@<plugin-id>`.
This is also what you see in tasks output and what you pass to the task command to [run a task manually](#run-a-task).

!!! info
    The plugin ID is part of the internal task name.
    By default, it is the plugin module name, unless overridden in `pluginInfo.id`
    (read more [here](structure.md#plugin-structure)).

The internal name of a task should not ideally be exposed and used externally. We are working on making it so.

## Contributing back to the build

There are a bunch of things the Kotlin Toolchain build can consume that can be produced by a custom task.
In order to contribute some typed files back to the build, we need the following:

1. To have a necessary path marked as an `@Output` in the task action
2. To add a `generated:` block at the top level of the `plugin.yaml`, declaring the kind of content and referencing the output path.

Currently supported kinds of generated content:

| Section                         | Description                                                                                                                                                          |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `generated.sources`             | A directory containing **sources** to be compiled together with the module (`language: kotlin` (default) or `language: java`)                                        |
| `generated.resources`           | A directory containing **resources** to be bundled together with the module                                                                                          |
| `generated.cinteropDefinitions` | A [`.def` file](https://kotlinlang.org/docs/native-definition-file.html) to be processed by the [`cinterop`](https://kotlinlang.org/docs/native-c-interop.html) tool |

!!! example
    ```yaml hl_lines="9-12"
    tasks:
      generate:
        action: !com.example.generateSources
          propertiesFile: ${module.rootDir}/config.properties
          generatedSourceDir: ${taskOutputDir} #(1)!

    generated:
      sources:
        - language: kotlin
          directory: ${tasks.generate.action.generatedSourceDir}
    ```

    1.    `generatedSourceDir` is `#!kotlin @Output generatedSourceDir: Path` in Kotlin

### Advanced
One can customize the platform and/or main/test scope the content is associated with using the `fragment` clause of each entry in the `generated.*` block.
It has two properties: `modifier: string` and `isTest: boolean`.
The `modifier` string has the same semantics as the suffix one can put after the `@` in the `module.yaml` configuration or
in the names of `src` directories. For example, having:
```yaml
generated:
  sources:
    - language: kotlin
      directory: ${tasks.generate.action.generatedSourceDir}
      fragment:
        isTest: true
        modifier: ios

  cinteropDefinitions:
    - defFile: ${tasks.provideNativeLibs.action.generatedDefFile}
      fragment: native
```
would make the Kotlin Toolchain treat the generated sources as if they were put into the `test@ios` directory.

## Consuming things from the build

!!! warning
    Currently, most of the built‑in configurables used to request things from the build are JVM‑only.

### Requesting layout-agnostic module sources

To request module sources, we can use the built‑in `org.jetbrains.amper.plugins.ModuleSources` configurable.
It should always be marked as `@Input`.
The `includeGenerated` property allows the task to depend on the other code generating steps in the build,
like other custom tasks or KSP, and include their results in `sourceDirectories` as well.

!!! example

    === "someKindOfLinter.kt"
        ```kotlin
        @TaskAction
        fun someKindOfLinter(
            @Input sources: ModuleSources,
            moduleName: String,
        ) {
            sources.sourceDirectories.forEach { dir ->
                println("Module `$moduleName` has $dir as its source directory")
            }
        }
        ```
    === "plugin.yaml (just user sources)"
        ```yaml
        tasks:
          lint:
            action: !someKindOfLinter
              moduleName: ${module.name}
              sources: ${module.kotlinJavaSources}
        ```
    === "plugin.yaml (including generated sources)"
        ```yaml
        tasks:
          lint:
            action: !someKindOfLinter
              moduleName: ${module.name}
              sources:
                from: ${module.self}
                includeGenerated: true
        ```

!!! tip
    Using `ModuleSources` even in the simple case is more robust than just referring to `${module.rootDir}/src`,
    because it takes module layout into account (and multiplatform source directories — coming soon).

### Requesting classpath/ad-hoc dependency resolution

The Kotlin Toolchain models a request to get a resolved classpath as the built‑in `org.jetbrains.amper.plugins.Classpath` configurable.
It also must always be an `@Input`.
There are a bunch of convenience reference‑only properties like `module.runtimeClasspath` or `module.compileClasspath`,
but one can also construct a `Classpath` spec to request an ad hoc dependency resolution.

!!! example

    === "packageClasspath.kt"
        ```kotlin
        @TaskAction
        fun packageClasspath(
            @Input appClasspath: Classpath,
            @Input extraClasspath: Classpath?,
        ) {
            appClasspath.resolvedFiles.forEach {  it.copyTo(...) }
            ...
        }
        ```
    === "plugin.yaml"
        ```yaml
        tasks:
          package:
            action: !packageClasspath
              appClasspath: ${module.runtimeClasspath} #(1)!
              extraClasspath: #(2)!
                - foo:bar:1.0
                - ${pluginSettings.extraDependency}
        ```

        1.    A convenience value for the `#!yaml { dependencies: [ ${module.self} ], scope: runtime }`
        2.    Resolves arbitrary dependencies (local, Maven) in the specified scope (`runtime` by default)

### Requesting a module compilation result

As opposed to the `runtimeClasspath`, sometimes we want to get just the JAR that is the result of the module's compilation.
To do that we can refer to the `${module.jar}` which has the `org.jetbrains.amper.plugins.CompilationArtifact` type.

!!! example
    === "copyJar.kt"
        ```kotlin
        @TaskAction
        fun copyJar(jar: CompilationArtifact) {
            jar.artifact.copyTo(...)
        }
        ```
    === "plugin.yaml"
        ```yaml
        tasks:
          copy:
            action: !copyJar
              jar: ${module.jar} #(1)!
        ```

        1.    A convenience value for the `#!yaml { from: ${module.self} }`


## Run a task

If the task [contributes](#contributing-back-to-the-build) something to the build,
it probably doesn't ever need to be invoked explicitly by hand. It is invoked automatically by the build system or tooling
to ensure that generated contents are up to date.

However, there are scenarios where it is necessary to run a task manually.
Currently, there are two use cases that we support: [checks](checks.md#create-checks) and [custom commands](custom-commands.md#create-custom-commands).

!!! note
    There is a way to run a task manually using the `task` command using its internal mangled name. We don't recommend doing that for purposes other than debugging.

    ```shell
    $ ./kotlin task :moduleName:taskName@pluginId
    ```

## Learn more

To see more practical examples of how to write tasks,
you are welcome to check out the [quick start guide](../quick-start.md) and our
plugin samples in the `build-sources` directory of the Kotlin project.


### docs/src/user-guide/product-types/android-app.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/android-app.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/android-app/

---
description: Learn how to use the `android/app` product type in a module to build an Android application.
---
# :android-head-flat: Android application

Use the `android/app` product type in a module to build an Android application.

!!! tip "Using IntelliJ IDEA?"

    Make sure to install the [:android-head-flat: Android plugin](https://plugins.jetbrains.com/plugin/22989-android) to
    get proper support for Android-specific features.

## Module layout

Here is an overview of the module layout for an Android application:

--8<-- "includes/module-layouts/android-app.md"

## Entry point

The application's entry point is specified in the `AndroidManifest.xml` file according to the
[official Android documentation](https://developer.android.com/guide/topics/manifest/manifest-intro):

```xml title="src/AndroidManifest.xml"
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <application>
    <activity android:name="com.example.myapp.MainActivity" android:exported="true">
      <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
      </intent-filter>
    </activity>
  </application>
</manifest>
```

## Running your application

You can run your application using the `kotlin run` command.

It installs and starts the application on a connected device or emulator, starting a new emulator if necessary.

There are no prerequisites for this. All the required tools, including the Android SDK, will be provisioned if not
present (you will need to accept licenses).

??? tip "Run in IntelliJ IDEA"

    IntelliJ IDEA with the Kotlin Toolchain plugin automatically detects the `android/app` product type and provides a run
    configuration for it:

    ![](../../images/ij-run-config-android.png)

## Packaging

You can use the `build` command to create an APK, or the `package` command to create an Android Application Bundle (AAB).

The `package` command will not only build the AAB, but also minify/obfuscate it with R8, and sign it when signing is
enabled. See the dedicated [signing](#signing) and [code shrinking](#code-shrinking) sections below to learn how to
configure this.

For example, build an AAB for the `android-app` module with:

```bash
kotlin package -m android-app
```

For an `android/app` module, the Android platform, AAB format, and release variant are selected automatically. The
command prints the path to the generated AAB. For a module named `android-app`, the default path, relative to the
project root, is:

```text
build/tasks/_android-app_bundleAndroid/gradle-project-release.aab
```

!!! note

    This path is temporary: the build artifact layout will be revised in a future release. Use the path printed by the
    command to locate your bundle.

### Resolving duplicate Java resources

Dependencies can package Java resources under the same path. If Android packaging fails in `MergeJavaResWorkAction`
with an error such as `2 files found with path ...`, use `settings.android.resourcePackaging` to tell the Android
packager how to handle the conflict.

For example, the following configuration excludes a duplicated resource from the APK:

```yaml
settings:
  android:
    resourcePackaging:
      excludes:
        - META-INF/versions/9/OSGI-INF/MANIFEST.MF
```

Choose the rule that matches the resource's semantics:

* `excludes` omits matching resources from the APK.
* `pickFirsts` packages only the first matching resource.
* `merges` concatenates all matching resources into a single APK entry.

The values are glob patterns accepted by Android's
[`Packaging.Resources`](https://developer.android.com/reference/tools/gradle-api/com/android/build/api/dsl/Resources)
API. See the [`resourcePackaging` reference](../../reference/module.md#settingsandroidresourcepackaging) for all
available options.

### Filtering native library ABIs

An Android package may carry pre-compiled native libraries (`.so` files) grouped by
[ABI](https://developer.android.com/ndk/guides/abis)s, and by default it carries every ABI it can find.

Native libraries come from two sources: the module's own [`jniLibs` directory](#module-layout), and those
dependencies of the module that contain native libraries, each bringing the ABIs it was built for. Most dependencies
contain none at all, but the ones that do could have different ABIs coverage.

This matters because Android picks a single ABI per installation: it takes the first entry of the device's supported
ABI list that is present in the package, and then only that one `lib/<abi>/` directory is used. If an ABI doesn't
carry every mandatory native library that the other ABIs carry, the app might fail at runtime with `UnsatisfiedLinkError` on every
device that selects it.

The Kotlin Toolchain **warns** when it packages ABIs with inconsistent native libraries, reporting which ABI is
missing which library.

Use `settings.android.abiFilters` to package only the ABIs that all of your native libraries support:

```yaml
settings:
  android:
    abiFilters: [ arm64-v8a, x86_64 ]
```

Only the listed ABIs are packaged; any other `lib/<abi>/` directory is dropped. Narrowing the list to ABIs whose
native libraries are all present makes the package consistent, which silences the warning.

Sometimes an ABI is incomplete on purpose because the missing library is optional: your code guards the call to
`System.loadLibrary` and degrades gracefully when it isn't there. Only you can know that, which is why this is
reported as a warning rather than an error.

The check runs whether or not you selected the ABIs yourself, since selecting them says nothing about the
consistency of the libraries behind them: a dependency you add later can make a previously fine selection
incomplete.

### Code shrinking

When creating a release build with the Kotlin Toolchain, R8 will be used automatically, with minification and shrinking enabled.
This is equivalent to the following Gradle configuration:

```kotlin
// Gradle equivalent of the Kotlin Toolchain's defaults
isMinifyEnabled = true
isShrinkResources = true
proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"))
```

You can create a `proguard-rules.pro` file in the module folder to add custom rules for R8.

```
├─ src/
├─ test/
├─ proguard-rules.pro
╰─ module.yaml
```

It is automatically used by the Kotlin Toolchain if present.

An example of how to add custom R8 rules can be found [in the android-app module]({{ examples_base_url }}/compose-multiplatform/android-app/proguard-rules.pro) of the `compose-multiplatform` example project.

## Signing

Enable signing in `android-app/module.yaml` to sign the release AAB during `kotlin package -m android-app`:

```yaml title="android-app/module.yaml"
settings:
  android:
    signing: enabled
```

Create `android-app/keystore.properties` next to `android-app/module.yaml`:

```text
android-app/
├─ module.yaml
╰─ keystore.properties  # create this file
```

Add the signing details to that file. Set `storeFile` to the name of the keystore to create in the same module directory:

```properties title="android-app/keystore.properties"
storeFile=release.keystore
storePassword=REPLACE_WITH_STRONG_STORE_PASSWORD
keyAlias=alias
keyPassword=REPLACE_WITH_STRONG_KEY_PASSWORD
```

Replace both password placeholders with your own strong passwords before generating the keystore.

From the `android-app` directory, generate the keystore using the values in `keystore.properties`:

```bash
kotlin tool generate-keystore --properties-file keystore.properties
```

The tool creates `android-app/release.keystore`; do not create it beforehand. When you build the AAB, the signing
configuration reads `android-app/keystore.properties` and uses `android-app/release.keystore` to sign the bundle. A
relative `storeFile` path is resolved from the module directory, so run `generate-keystore` from there as shown above.

!!! warning "Keep the signing files secure"

    Add `release.keystore` and `keystore.properties` to your Git ignore rules. Never commit either file to version
    control. Back up both files in a secure location.
    Losing the upload key requires an upload-key reset in Google Play Console.

!!! note

    You can also pass in these details to `generate-keystore` as command line arguments. Invoke the tool with `--help`
    to learn more.

## Publishing

See the [Publishing an Android application](../publishing/android-application.md) guide to publish your application
to Google Play.

## Parcelize

If you want to automatically generate your `Parcelable` implementations, you can enable
[Parcelize](https://developer.android.com/kotlin/parcelize) as follows:

```yaml
settings:
  android:
    parcelize: enabled
```

With this simple toggle, the following class gets its `Parcelable` implementation automatically without spelling it out
in the code, just thanks to the `@Parcelize` annotation:
```kotlin
import kotlinx.parcelize.Parcelize

@Parcelize
class User(val firstName: String, val lastName: String, val age: Int): Parcelable
```

While this is only relevant on Android, sometimes you need to share your data model between multiple platforms.
However, the `Parcelable` interface and `@Parcelize` annotation are only present on Android.
But fear not, there is a solution described in the
[official documentation](https://developer.android.com/kotlin/parcelize#setup_parcelize_for_kotlin_multiplatform).
In short:

* For `android.os.Parcelable`, you can use the `expect`/`actual` mechanism to define your own interface as typealias of
  `android.os.Parcelable` (for Android), and as an empty interface for other platforms.
* For `@Parcelize`, you can simply define your own annotation instead, and then tell Parcelize about it (see below).

For example, in common code:
```kotlin
@Target(AnnotationTarget.CLASS)
@Retention(AnnotationRetention.BINARY)
annotation class MyParcelize

expect interface MyParcelable
```
Then in Android code:
```kotlin
actual typealias MyParcelable = android.os.Parcelable
```
And in other platforms:
```kotlin
// empty because nothing is generated on non-Android platforms
actual interface MyParcelable
```

You can then make Parcelize recognize this custom annotation using the `additionalAnnotations` option:

```yaml
settings:
  kotlin:
    # for the expect/actual MyParcelable interface
    freeCompilerArgs: [ -Xexpect-actual-classes ]
  android:
    parcelize:
      enabled: true
      additionalAnnotations: [ com.example.MyParcelize ]
```


## Core library desugaring

Java 8+ APIs, such as `java.time` or `java.util.stream`, are not available on older Android versions.
[Core library desugaring](https://developer.android.com/studio/write/java8-support) makes them available by
rewriting their usages to a backported implementation bundled into the app. Enable it as follows:

```yaml
settings:
  android:
    desugaring: enabled
```

The bundled [desugar_jdk_libs](https://github.com/google/desugar_jdk_libs) library can be replaced with the
`library` option, see the [settings reference](../../reference/module.md#settingsandroiddesugaring)
for details. In libraries, enabling desugaring also declares the requirement for the
applications that consume them, so those applications are asked to enable desugaring as well.


## Google Services and Firebase

To enable the [`google-services` plugin](https://developers.google.com/android/guides/google-services-plugin), place
your `google-services.json` file in the module containing an `android/app` product, next to `module.yaml`.

```
╰─ androidApp/
   ├─ src/
   ├─ google-services.json
   ╰─ module.yaml
```

This file will be found and consumed automatically.


### docs/src/user-guide/product-types/ios-app.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/ios-app.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/ios-app/

---
description: Learn how to use the `ios/app` product type in a module to build an iOS application.
---
# :simple-apple: iOS application

Use the `ios/app` product type in a module to build an iOS application.

!!! tip "Using IntelliJ IDEA?"

    Make sure to install the
    [:jetbrains-kotlin-multiplatform: Kotlin Multiplatform plugin](https://plugins.jetbrains.com/plugin/14936-kotlin-multiplatform)
    to get proper support for Kotlin/Native and iOS.

## Module layout

Here is an overview of the module layout for an iOS application:

--8<-- "includes/module-layouts/ios-app.md"

## Entry point

For iOS applications, the entry point is expected to be a `@main` struct in any Swift file in the `src` folder.

<div class="grid" markdown>
``` hl_lines="2"
├─ src/
│  ├─ main.swift
│  ╰─ ...
├─ module.yaml
╰─ module.xcodeproj
```

```swift title="src/main.swift"
...
@main
struct iosApp: App {
   ...
}
```
</div>

This is not customizable at the moment.

## Running your application

You can run your application using the `kotlin run` command.

Prerequisite: [Xcode](https://developer.apple.com/xcode/) must be installed, and the first launch must have been run
already (this is a one-time operation that can also be done via the command `xcodebuild -runFirstLaunch`).

## Xcode Project

Currently, an Xcode project is required to build an iOS application in the Kotlin Toolchain.
It has to be named `module.xcodeproj` and located in the `ios/app` module root directory.

Normally, when the Kotlin project is created via `kotlin init` or via the IDE's Wizard, the appropriate Xcode project is
already there. This is currently the recommended way of creating projects that have an iOS app module.

However, if the Kotlin project is created from scratch, the default buildable Xcode project will be created automatically
after the first project build.
This project can later be customized and checked into a VCS.

If you want to migrate an existing Xcode project so it has Kotlin Toolchain support, you must manually ensure that:

1. it is named `module.xcodeproj` and is located in the root of the `ios/app` module
2. it has a single iOS application target
3. the target has `Debug` & `Release` build configurations, each containing `KOTLIN_CLI_WRAPPER_PATH = <relative path to Kotlin wrapper script>`.
   The path is relative to the Kotlin module root.
4. the target has a script build phase called `Build Kotlin` with the code:
   ```bash
    # !KOTLIN INTEGRATION STEP!
    # This script is managed by the Kotlin Toolchain, do not edit manually!
    "${KOTLIN_CLI_WRAPPER_PATH}" tool xcode-integration
   ```

Changes to the Xcode project that do not break these requirements are allowed.

So the iOS app module layout looks like this:
```
├─ src/
│  ├─ KotlinCode.kt      # optional, if all the code is in the libraries
│  ├─ EntryPoint.swift
│  ├─ Info.plist
├─ module.yaml           # ios/app
╰─ module.xcodeproj      # xcode project
```

!!! tip

    The Xcode project can be built normally from the Xcode IDE, if needed.

## Swift support

!!! info

    Swift sources are only fully supported in the `src` directory of the `ios/app` module.

While swift sources are, strictly speaking, managed by the Xcode project and, as such,
can reside in arbitrary locations, it's not recommended to have them anywhere outside the `src` directory - the tooling
might not work correctly.

To use Kotlin code from Swift, one must import the `KotlinModules` framework.
This framework is built from:

1. the code inside the `ios/app` module itself
2. the modules that `ios/app` module depends on (e.g. `- //shared`)
3. all the external dependencies, transitively

!!! note

    All declarations from the source Kotlin code are accessible to Swift, but external dependencies are not.

## Packaging

On macOS, `kotlin package` (or `kotlin package --format=ipa`) archives the application with `xcodebuild archive` and
exports a signed `.ipa` with `xcodebuild -exportArchive`. The `.ipa` is placed at
`build/packages/ipa/<module-name>-<variant>.ipa`, for example `build/packages/ipa/ios-app-release.ipa`.

A development team must be selected in the Xcode project (**Signing & Capabilities**). The signing style (automatic or
manual) is taken from the Xcode project settings, and `-allowProvisioningUpdates` is always passed so that
automatic signing can create or refresh provisioning profiles.

Use `--ipa-export-options-plist-path` to supply an existing `ExportOptions.plist` file. The file is passed unchanged to
`xcodebuild -exportArchive`, so it can configure the export method, signing, and other Xcode export options. For example:

```bash
kotlin package --format=ipa --ipa-export-options-plist-path=ios-app/ExportOptions.plist
```

Manual signing requires `--ipa-export-options-plist-path`; provide a plist with the provisioning profile mappings for your app.
Without this option, development export options (`method=debugging`, `destination=export`) are generated for automatic
signing from the Xcode project signing settings. Development exports work with a free Apple ID (Personal Team) for installing on local devices;
App Store Connect and ad hoc exports require a paid Apple Developer Program team.

For headless, cloud-managed signing, set the following environment variables:

| Environment variable                  | Description                                                |
|---------------------------------------|------------------------------------------------------------|
| `KOTLIN_TOOLCHAIN_ASC_KEY_PATH`        | Path to the App Store Connect API private key (`.p8` file). |
| `KOTLIN_TOOLCHAIN_ASC_KEY_ID`          | App Store Connect API key ID.                               |
| `KOTLIN_TOOLCHAIN_ASC_KEY_ISSUER_ID`   | App Store Connect API key issuer ID.                        |

These variables must be provided together when IPA packaging is selected; other package formats ignore them.
This is the recommended setup for App Store Connect exports and CI.
Without them, the Apple account signed into Xcode is used.

## Publishing

See the [Publishing an iOS application](../publishing/ios-application.md) guide to publish your application
to App Store Connect and TestFlight.


### docs/src/user-guide/product-types/js-app.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/js-app.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/js-app/

---
description: |
  Learn how to use the `js/app` product type in a module to build a JavaScript application using the Kotlin/JS
  technology.
---
# :material-language-javascript: Kotlin/JS application

Use the `js/app` product type in a module to build a JavaScript application using the
[Kotlin/JS](https://kotlinlang.org/docs/js-overview.html) technology.
These applications can be run in browsers or Node.js.

!!! warning "Incomplete preview"

    The support for this product type is currently in an incomplete preview state.

    For example, running a JavaScript application is not supported out of the box at the moment like other application
    types, and needs some manual work (see the [Running your application](#running-your-application)).

    We're eager to hear more about your use cases and how we can improve this experience!
    Please let us know in a [:jetbrains-youtrack: YouTrack](https://youtrack.jetbrains.com/issues/KTC) issue, or in
    our [:material-slack: Slack channel](https://kotlinlang.slack.com/archives/C062WG3A7T8).

!!! tip "Using IntelliJ IDEA?"

    Make sure to install the
    [:jetbrains-kotlin-multiplatform: Kotlin Multiplatform plugin](https://plugins.jetbrains.com/plugin/14936-kotlin-multiplatform)
    to get proper support for Kotlin/JS.

## Module layout

Here is an overview of the module layout for a JavaScript application:

```
my-module/
├─ src/
│  ├─ main.kt
│  ╰─ Util.kt
├─ test/
│  ╰─ UtilTest.kt
╰─ module.yaml
```

## Entry point

The entry point of a Kotlin/JS application is a top-level `main` function in the `src` folder.

Multiple `main` functions are not supported. If you have multiple main functions, the one chosen by the compiler as
an entry point is unspecified.

## Running your application

!!! warning "Kotlin/JS applications cannot be run directly by the Kotlin CLI at the moment."

To run your application, you need to:

1. Install a JavaScript runtime (e.g., Node.js or a browser)
2. Build your module with `kotlin build`
3. Run the `.mjs` file produced by your module using your JavaScript runtime.
   See the [Packaging](#packaging) section below to know where this file is located.

## Packaging

You can use the `build` command to compile your code to a JavaScript module file (`.mjs`) for your application.
It cannot be run directly by the Kotlin CLI, but you can run it using Node.js or in a browser via an HTML page.

The `.mjs` file is produced in the `build/tasks/_<module-name>_linkJs` folder at the moment, but this is subject to
change.

There is no extra packaging facilities at the moment, and the `package` command is not supported for this product type.


### docs/src/user-guide/product-types/jvm-app.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/jvm-app.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/jvm-app/

---
description: Learn how to use the `jvm/app` product type in a module to build a JVM console or desktop application.
---
# :intellij-java: JVM application

Use the `jvm/app` product type in a module to build a JVM console or desktop application.

## Module layout

Here is an overview of the module layout for a JVM application:

--8<-- "includes/module-layouts/jvm-app.md"

!!! note "Maven compatibility layout for JVM-only modules"

    If you're migrating from Maven, you can also configure the [Maven-like layout](../advanced/maven-like-layout.md)

## Entry point

By default, the entry point of JVM applications (the `main` function) is expected to be in a `main.kt` file
(case-insensitive) in the `src` folder.
The `main` function must either have no parameters or one `Array<String>` parameter (representing the command line arguments).

This can be overridden by specifying a main class explicitly in the module settings:
```yaml
product: jvm/app

settings:
  jvm:
    mainClass: org.example.myapp.MyMainKt
```

!!! note

    In Kotlin, unlike Java, the `main` function doesn't have to be declared in a class, and is usually at the top level
    of the file. However, the JVM still expects a main class when running any application. Kotlin always compiles
    top-level declarations to a class, and the name of that class is derived from the name of the file by capitalizing
    the name and turning the `.kt` extension into a `Kt` suffix.

    For example, the top-level declarations of `myMain.kt` will be in a class named `MyMainKt`.

## Running your application

You can run your application using the `kotlin run` command.

There are no prerequisites for this command. It will automatically:

* download dependencies
* provision a JDK (see how to configure this in the [JDK provisioning](../advanced/jdk-provisioning.md) section)
* compile the module and its local dependencies
* start the JVM with your main class (see the [entry point](#entry-point) section above)

## Packaging

You can use the `build` command to produce a regular JAR of your application's code, or the `package`
command to produce an [Executable JAR](https://docs.spring.io/spring-boot/specification/executable-jar/index.html).

The executable JAR format is developed by the [Spring](https://spring.io/) team, hence why you might see the
`spring-boot-loader` embedded in it.
That being said, this format is a universal packaging solution suitable for any JVM application.
It provides a convenient, runnable self-contained deployment unit that includes all necessary dependencies.

!!! question "Why not create an Über JAR (a.k.a Fat JAR)?"

    The usual "Über JAR" (a.k.a "Fat JAR") format is quite popular: it just contains the contents of all your dependency
    JARs, merge with your own classes and resources. This approach has issues that stem from this unpacking/repacking of
    JARs. For example:

      * signature files are no longer valid after the merge, which can render some security libraries invalid
      * `META-INF/MANIFEST.MF` files are duplicated in many JARs, and thus need to be discarded or merged
      * service loader resources also may have conflicting names and need to be merged
      * any other duplicate class/resource file need to be handle in custom ways, which have to be configurable

    The executable JAR format doesn't have these problems because it keeps the original JARs intact – it just embeds
    them and loads them on-demand.


### docs/src/user-guide/product-types/jvm-lib.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/jvm-lib.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/jvm-lib/

---
description: Learn how to use the `jvm/lib` product type in a module to build a JVM library.
---
# :intellij-java: JVM library

Use the `jvm/lib` product type in a module to build a JVM library.

## Module layout

Here is an overview of the module layout for a JVM library:

```shell
my-module/
├─ resources/ # (1)!
│  ╰─ logback.xml # (2)!
├─ src/
│  ├─ lib.kt
│  ╰─ Util.java # (3)!
├─ test/
│  ╰─ LibTest.java # (4)!
│  ╰─ UtilTest.kt
├─ testResources/
│  ╰─ logback-test.xml # (5)!
╰─ module.yaml
```

1. Resources placed here are copied into the resulting JAR.
2. This is just an example resource and can be omitted.
3. You can mix Kotlin and Java source files in a single module, all in the `src` folder.
4. You can test Java code with Kotlin tests or Kotlin code with Java tests.
5. This is just an example resource and can be omitted.

!!! note "Maven compatibility layout for JVM-only modules"

    If you're migrating from Maven, you can also configure the [Maven-like layout](../advanced/maven-like-layout.md)

## Packaging

The `kotlin package` command isn't defined _by default_ for JVM libraries.

If [publishing](../publishing/libraries.md) to Maven Central is enabled, then `kotlin package` creates a Maven Central ZIP bundle
that is ready to be uploaded to the Central Portal.
More specifically, enabling Maven Central publication provides the `maven-central-bundle` packaging format, and because
it's the only one, it means the `kotlin package` command is effectively `kotlin package --format=maven-central-bundle`.

## Publishing

The `kotlin publish <repository>` command can be used to publish the library to a Maven repository.
Read more about this in the [publishing](../publishing/libraries.md) guide.


### docs/src/user-guide/product-types/kmp-lib.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/kmp-lib.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/kmp-lib/

---
description: Learn how to use the `kmp/lib` product type in a module to build a Kotlin Multiplatform library.
---
# :jetbrains-kotlin-multiplatform: Kotlin Multiplatform library

Use the `kmp/lib` product type in a module to build a
[Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform/get-started.html) library.

!!! tip "Using IntelliJ IDEA?"

    Make sure to install the
    [:jetbrains-kotlin-multiplatform: Kotlin Multiplatform plugin](https://plugins.jetbrains.com/plugin/14936-kotlin-multiplatform)
    to get proper support for Kotlin Multiplatform.

## Module layout

Here is an overview of the module layout for a KMP library:

--8<-- "includes/module-layouts/kmp-lib.md"

Read more about multiplatform topics in the general [Multiplatform modules](../multiplatform.md) section.

## Publishing

The `kotlin publish <repository>` command can be used to publish the library to a Maven repository.
Read more about this in the [publishing](../publishing/libraries.md) guide.

### docs/src/user-guide/product-types/native-app.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/native-app.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/native-app/

---
description: Learn how to build Kotlin/Native applications for the Linux, macOS, and Windows platforms using the Kotlin Toolchain.
---
# :fontawesome-solid-microchip: Kotlin/Native application

Native applications are applications that run on the host operating system.
There are several product types for the supported target platforms:

- `linux/app` - a native Linux application
- `macos/app` - a native macOS application
- `windows/app` - a native Windows application

!!! tip "Using IntelliJ IDEA?"

    Make sure to install the
    [:jetbrains-kotlin-multiplatform: Kotlin Multiplatform plugin](https://plugins.jetbrains.com/plugin/14936-kotlin-multiplatform)
    to get proper support for Kotlin/Native.

## Module layout

Here is an overview of the module layout for a Kotlin/Native application:

```shell
my-module/
├─ src/
│  ├─ main.kt #(1)!
│  ╰─ Util.kt
├─ test/
│  ╰─ UtilTest.kt
╰─ module.yaml
```

1. This is the conventional entry point location (contains a top-level `fun main()`).
   See [Entry point](#entry-point) below.

## Entry point

By default, the entry point of a Kotlin native application is expected to be a top-level `main` function in a `main.kt`
file (case-insensitive) in the `src` folder.

If you don't want to follow this convention, you can specify the fully qualified name of the entry point function
explicitly in the module settings:

```yaml
product: linux/app

settings:
  native:
    entryPoint: org.example.myapp.myMainFun # (1)!
```

1. The fully qualified name of the entry point function.

The entry point function must either have **no parameters or one `Array<String>` parameter** (representing the command
line arguments).

## Running your application

You can run your application using the `kotlin run` command.

There are no prerequisites for this command. It will automatically:

* download dependencies
* compile the module and its local dependencies
* link your application into a binary executable (see the [entry point](#entry-point) section above)
* launch your executable

## Packaging

You can use the `build` command to compile and link a native executable for your application (a `.exe` on Windows, or
`.kexe` otherwise).

There is no extra packaging facilities at the moment, and the `package` command is not supported for these native
product types.


### docs/src/user-guide/product-types/overview.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/overview.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/overview/

---
description: |
  Learn about the different product types supported by the Kotlin Toolchain:
  JVM, mobile, or native applications; JVM or KMP libraries, etc.
---
# Product types

Each module has a product type defined by the `product` field in `module.yaml`, indicating what is created when building
this module.

This section contains subsections describing the specific aspects of each product type.
Here is the list of supported product types:

| Product type(s)                                      | Description                                                                                                         |
|------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| [`jvm/lib`](jvm-lib.md)                              | A JVM library                                                                                                       |
| [`jvm/app`](jvm-app.md)                              | A JVM console or desktop application                                                                                |
| [`kmp/lib`](kmp-lib.md)                              | A Kotlin Multiplatform library                                                                                      |
| [`windows/app`](native-app.md)                       | A Kotlin/Native mingw-w64 application                                                                               |
| [`linux/app`](native-app.md)                         | A Kotlin/Native Linux application                                                                                   |
| [`macos/app`](native-app.md)                         | A Kotlin/Native macOS application                                                                                   |
| [`android/app`](android-app.md)                      | An Android application                                                                                              |
| [`ios/app`](ios-app.md)                              | An iOS application                                                                                                  |
| [`js/app`](js-app.md)                                | A JavaScript application using the Kotlin/JS technology                                                             |
| [`wasm-js/app`](wasm-js-app.md)                      | A WebAssembly application with browser APIs                                                                         |
| [`wasm-wasi/app`](wasm-wasi-app.md)                  | A WebAssembly application with WASI APIs                                                                            |
| [`jvm/amper-plugin`](../plugins/topics/structure.md) | A [Kotlin Toolchain plugin](../plugins/overview.md), to extend the Kotlin Toolchain build with custom functionality |


### docs/src/user-guide/product-types/wasm-js-app.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/wasm-js-app.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/wasm-js-app/

---
description: Learn how to use the `wasm-js/app` product type in a module to build WebAssembly applications that run in browser.
---
# :simple-webassembly: Kotlin/Wasm web application

Use the `wasm-js/app` product type in a module to build a WebAssembly application that can run in browsers using the
[Kotlin/Wasm](https://kotlinlang.org/docs/wasm-overview.html) technology.

## Module layout

Here is an overview of the module layout for a Kotlin/Wasm application:

```shell
my-module/
├─ resources # (1)!
│  ╰─ index.html # (2)!
├─ src/
│  ├─ main.kt
│  ╰─ Util.kt
├─ test/
│  ╰─ UtilTest.kt
╰─ module.yaml
```

1. Resources placed here are packaged together with the resulting application
2. `index.html` is the entrypoint for your web application. It is optional to include it—see [index.html configuration](#indexhtml-configuration) for more details

## Entry point

The entry point of a Kotlin/Wasm application is a top-level `main` function in the `src` folder.

Multiple `main` functions are not supported. If you have multiple main functions, the one chosen by the compiler as
an entry point is unspecified.

### `index.html` configuration

By default, the Kotlin Toolchain provides a minimal `index.html` for the application.
It is the entry point that the browser should load to open the application.
If you want to customize it (e.g., to add an analytics script or CSS), you can put your own version of it
under the `resources` folder of the module.
There are several template variables that are available for use in the `index.html`:

- `{% raw %}{{kotlin.moduleName}}{% endraw %}` — the name of the module
- `{% raw %}{{kotlin.moduleFile}}{% endraw %}` — the name of the `mjs` wrapper that loads your Wasm application
- `{% raw %}{{kotlin.scripts}}{% endraw %}` — the minimal required set of scripts to properly load your application.
  Includes `{% raw %}{{kotlin.moduleFile}}{% endraw %}` and import map loader for loading third-party dependencies.

The default `index.html` looks like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <style> /*(1)!*/
        html, body {
            width: 100%;
            height: 100%;
            margin: 0;
            padding: 0;
            overflow: hidden;
        }
    </style>
    <title>{% raw %}{{kotlin.moduleName}}{% endraw %}</title>
    {% raw %}{{kotlin.scripts}}{% endraw %}
</head>
<body>

</body>
</html>
```

1. Styles required for the content to fill the entire screen. See [Compose Multiplatform documentation](https://kotlinlang.org/docs/multiplatform/compose-css-styles.html) for explanation.

## Dependencies

Currently, defining direct NPM dependencies for your application is not supported. However, if you use a Kotlin
Multiplatform library that requires such a dependency (e.g., `@js-joda/core` for `kotlinx-datetime`), the dependency will
be downloaded and packed together with your application.

## Running your application

You can run your application in a browser using the `kotlin run` command.

There are no prerequisites for this command. It will automatically:

* download Maven dependencies and their transitive npm dependencies
* provision the Skiko Wasm runtime
* compile the module and its local dependencies
* generate all the relevant files (see the [packaging](#packaging) section below)
* start a local server to serve those files
* launch a browser with the `/index.html` file

## Packaging

Using the `build` command packages your application under the `build/tasks/_<module-name>_buildWasmJsAppWasmJs<Debug|Release>`
folder, but this is subject to change.

The package includes:

- a `<module-name>.wasm` file with your app module's code
- a set of `.mjs` files to load it
- all required JS dependencies
- the Skiko Wasm runtime
- the `index.html` page that serves as the entrypoint of the application

There are no extra packaging facilities at the moment, and the `package` command is not supported for this product type.

## Testing

Tests targeting Wasm JS target are not supported yet, but we are [working on it](https://youtrack.jetbrains.com/issue/KTC-5576).


### docs/src/user-guide/product-types/wasm-wasi-app.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/product-types/wasm-wasi-app.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/product-types/wasm-wasi-app/

---
description: Learn how to use the `wasm-wasi/app` product types in a module to build WebAssembly applications that run using WASI.
---
# :simple-webassembly: Kotlin/Wasm WASI application

Use the `wasm-wasi/app` product type in a module to build a WebAssembly application that can run using [WASI](https://wasi.dev/) using the
[Kotlin/Wasm](https://kotlinlang.org/docs/wasm-overview.html) technology.
These applications can be run using runtimes like [Node.js](https://nodejs.org/en), [Deno](https://deno.com/), [WasmEdge](https://wasmedge.org/), and others.

!!! warning "Incomplete preview"

    The support for the Wasm-WASI target is currently in an incomplete preview state.

    For example, running a WASI application is not supported out of the box at the moment like other application
    types, and needs some manual work (see [Running your application](#running-your-application) below).

    We're eager to hear more about your use cases and how we can improve this experience!
    Please let us know in a [:jetbrains-youtrack: YouTrack](https://youtrack.jetbrains.com/issues/KTC) issue, or in
    our [:material-slack: Slack channel](https://kotlinlang.slack.com/archives/C062WG3A7T8).

## Module layout

Here is an overview of the module layout for a Kotlin/Wasm application:

```shell
my-module/
├─ src/
│  ├─ main.kt
│  ╰─ Util.kt
├─ test/
│  ╰─ UtilTest.kt
╰─ module.yaml
```

## Entry point

The entry point of a Kotlin/Wasm application is a top-level `main` function in the `src` folder.

Multiple `main` functions are not supported. If you have multiple main functions, the one chosen by the compiler as
an entry point is unspecified.

## Running your application

!!! warning "Kotlin/Wasm application targeting WASI cannot be run directly by the Kotlin CLI at the moment."

To run WASI application, you need to:

1. Install a runtime that supports WebAssembly (e.g., Node.js, Deno, WasmEdge, ...).
2. Build your module with `kotlin build`
3. Using your runtime, run the `.mjs` wrapper file that calls the `.wasm` code produced by your module.
   See the [Packaging](#packaging) section below to know where this file is located.

## Packaging

Using the `build` command compiles your code to WebAssembly (`.wasm` file) and generates a JavaScript wrapper file
(`.mjs`) to load it.

These files are produced in the `build/artifacts/CompiledWebArtifact/<module-name>wasmWasi<debug|release>` folder
at the moment, but this is subject to change.

There are no extra packaging facilities at the moment, and the `package` command is not supported for this product type.


### docs/src/user-guide/publishing/android-application.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/publishing/android-application.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/publishing/android-application/

---
description: Learn how to publish an Android application to Google Play.
---
# Publishing an Android application

Publish an `android/app` module to Google Play as a signed Android App Bundle (AAB). You need a Google Play Console
developer account.

## Configure the application

Set a unique application ID and an initial version in `android-app/module.yaml`:

```yaml title="android-app/module.yaml"
product: android/app

settings:
  android:
    applicationId: com.example.myapp
    versionCode: 1
    versionName: "1.0"
```

The `applicationId` uniquely identifies the application in Google Play and cannot be changed after you upload the
first artifact.

Before uploading the application:

1. [Prepare signing](../product-types/android-app.md#signing): create `android-app/keystore.properties` and generate
   the upload key in `android-app/release.keystore`.
2. [Package the application](../product-types/android-app.md#packaging) with `kotlin package -m android-app`.
   This produces a signed release AAB and prints its path. Use that AAB for the upload.

## Upload the bundle

If you haven't created the application yet, open [Google Play Console](https://play.google.com/console/) and select
**Create app** to set it up before uploading your first bundle.

Open the application in Google Play Console, go to **Test and release**, and select the appropriate testing or
production track. Create a release and upload the generated `.aab` file.

Google Play validates and processes the bundle before making the release available to testers or users.

!!! note "For future uploads"

    Increase `versionCode` in `android-app/module.yaml` before every new upload: Google Play rejects bundles with a
    previously used version code. Update the user-facing `versionName` when publishing a new application version.

## Build from IntelliJ IDEA or Android Studio

Generating a signed bundle from **Build | Generate Signed App Bundle or APK** is not supported for Kotlin Toolchain
projects yet. Use the Kotlin CLI to create the AAB.


### docs/src/user-guide/publishing/ios-application.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/publishing/ios-application.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/publishing/ios-application/

---
description: Learn how to publish an iOS application to App Store Connect and TestFlight.
---
# Publishing an iOS application

You need a Mac with Xcode and an [Apple Developer Program](https://developer.apple.com/programs/) membership.

## Publish with `kotlin publish testflight`

!!! info "Preview"

    `kotlin publish testflight` is in preview, and is likely to change. Don't hesitate to
    [share your feedback](https://youtrack.jetbrains.com/newIssue?project=KTC)!

The special `testflight` repository ID publishes an `ios/app` module to App Store Connect and TestFlight. It is built
into `kotlin publish` and does not need to be declared in the project's repositories. For example:

```bash
kotlin publish testflight
```

If the project has more than one iOS app module, `-m <ios-module-name>` is required to specify which module to publish.
The command checks for Xcode, ensures automatic signing is selected,
registers the bundle ID if needed, and uploads a release build. If the App Store Connect app record does not exist, the
command guides you through creating it. Apple then processes the uploaded build for TestFlight.

The command requires an App Store Connect team API key with API access and an Admin role for automatic provisioning.
The key is configured with the following environment variables:

| Environment variable                 | Description                                                 |
|--------------------------------------|-------------------------------------------------------------|
| `KOTLIN_TOOLCHAIN_ASC_KEY_PATH`      | Path to the App Store Connect API private key (`.p8` file). |
| `KOTLIN_TOOLCHAIN_ASC_KEY_ID`        | App Store Connect API key ID.                               |
| `KOTLIN_TOOLCHAIN_ASC_KEY_ISSUER_ID` | App Store Connect API key issuer ID.                        |

In an interactive terminal session, all of these values can be specified interactively instead. The command then
offers a wizard-like setup that guides you through the necessary steps when you publish for the first time: it prompts
for the `.p8` key path, Key ID, and Issuer ID, saves them in `app-store-connect-auth.properties` in the module
directory, and adds that file to `.gitignore`. It also asks you to confirm or fix other parts of the setup, such as the
bundle ID, the app record, or the encryption declaration.

When running non-interactively (for example, on CI), nothing is asked. The credentials are taken from the
`app-store-connect-auth.properties` file in the module directory if it exists (for example, saved by an earlier
interactive run), and from the environment variables otherwise. Values from the file take precedence over the
environment variables. The command exits with an error if something is missing or wrong at any stage of the setup.

!!! warning "Automatic signing only"

    `kotlin publish testflight` supports automatic signing for straightforward setups and is intended to help you get
    started. It does not cover manual signing or more complex publishing workflows. For those scenarios, use another
    tool such as [fastlane](https://docs.fastlane.tools/getting-started/ios/setup/), which can integrate directly with
    the Xcode project.

## Publish manually

Given that there is a regular [Xcode project](../product-types/ios-app.md#xcode-project) for an `ios/app` module,
you can use it to configure signing, create a release archive, and upload the application to App Store Connect manually.

### Prepare the application

Open the `module.xcodeproj` file of the iOS application module in Xcode, for example:

```bash
open ios-app/module.xcodeproj
```

In the project navigator, select the project and then the application target. Configure the following settings before
creating an archive:

1. Under **Signing & Capabilities**, select your development team and replace the default bundle identifier with a
   unique identifier for your application.
2. Under **General | Minimum Deployments**, select the oldest iOS version that your application supports.
3. Under **Info | Custom iOS Target Properties | Supported interface orientations**, keep only the orientations your
   application supports.
4. Add an `AppIcon` asset catalog under the module's `src` directory and provide the application icon. A 1024×1024
   image is sufficient when the asset uses Xcode's single-size app icon format.
5. Under **General | Identity**, set the public-facing **Version** and the unique **Build** number.

!!! warning "Use a new build number for every upload"

    App Store Connect rejects another upload with the same version and build number. Increase the **Build** value
    (`CFBundleVersion`) before every upload. Increase **Version** (`CFBundleShortVersionString`) when publishing a new
    application version.

Register the same bundle identifier in
[Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/bundleId/add/bundle),
then [create the application in App Store Connect](https://appstoreconnect.apple.com/apps). The bundle identifier in
Xcode, the registered identifier, and the App Store Connect application must match.

### Distribute from the command line

You can ask your coding agent to archive and upload the iOS application to TestFlight, or run the commands below
manually. Run them from the Kotlin project root and replace the module path and scheme if they differ in your project.
You can list the available schemes with:

```bash
xcodebuild -list -project ios-app/module.xcodeproj
```

Create a release archive:

```bash
xcodebuild \
  -project ios-app/module.xcodeproj \
  -scheme app \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  -archivePath build/release/ios-app.xcarchive \
  -allowProvisioningUpdates \
  archive
```

Create `ios-app/ExportOptions.plist` to configure an App Store Connect upload:

```xml title="ios-app/ExportOptions.plist"
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store-connect</string>
    <key>destination</key>
    <string>upload</string>
    <key>signingStyle</key>
    <string>automatic</string>
</dict>
</plist>
```

Export and upload the archive:

```bash
xcodebuild -exportArchive \
  -archivePath build/release/ios-app.xcarchive \
  -exportOptionsPlist ios-app/ExportOptions.plist \
  -exportPath build/release/export \
  -allowProvisioningUpdates
```

With `destination` set to `upload`, the export command uploads the application to App Store Connect. After Apple
finishes processing the build, it becomes available in App Store Connect and can be assigned to TestFlight testers.

### Distribute from Xcode

You can perform the same archive and upload steps in Xcode:

1. In the macOS menu bar, select **Product | Archive**.
2. After the archive is created successfully, Xcode opens the Organizer window. Select the new archive and click
   **Distribute App**.
3. Select **App Store Connect**, then follow the upload flow.

After Apple finishes processing the build, continue in App Store Connect to distribute it through TestFlight or submit
it for App Store review.


### docs/src/user-guide/publishing/libraries.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/publishing/libraries.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/publishing/libraries/

---
description: |
  Learn how to publish a library to Maven Central or another Maven repository, including PGP signing, sources and
  javadoc JARs, and Central Portal credentials.
---
# Publishing libraries

!!! info "The publishing feature is in preview, and is likely to change. Don't hesitate to share your feedback!"

Library modules inside your project are useful for modularization, but you can take it one step further by publishing
your libraries so they can be used by other projects.

With a little bit of configuration, you'll be able to publish using the `kotlin publish` command.

## Supported components

All library modules (JVM and multiplatform) can be published to Maven repositories.
All Kotlin platforms are supported, as well as Compose Resources.

Libraries that bind to native C libraries are covered as well: the `cinterop` bindings are published both in their
commonized form, for use from common code, and per platform, so your users get the same C API you compiled against
without setting up interop themselves.

## Interoperability with Maven/Gradle

The Kotlin Toolchain's publication format is compatible with other build tools that consume libraries from Maven
repositories. This includes Maven and Gradle, but also any build tools that understands the same format.

Your consumers don't need to use the Kotlin Toolchain to depend on your published libraries.

## Publishing to a regular Maven repository

To publish to a Maven repository, you essentially need 3 things:

* the publication configuration
* the target repository's URL
* the credentials to publish

This is how your `module.yaml` should look like:

```yaml title="module.yaml"
product: jvm/lib

repositories:
  - id: someIdOfYourChoosing #(1)!
    url: https://maven.pkg.github.com/my-org/my-repo #(2)!
    publish: true #(3)!
    credentials:
      file: creds.properties # a properties file containing your credentials
      usernameKey: username # not the username, but the name of the property containing it
      passwordKey: password # not the password, but the name of the property containing it

settings:
  publishing:
    enabled: true
    group: org.example # enter your own groupID here
    version: 1.0.0
    # artifactId is optional, and defaults to your module's name
```

1. This is the ID you will use in the `publish` command when you want to publish to this repository:
   ```
   kotlin publish <id>
   ```

2. The URL of your custom repository

3. Enables publishing to this repository via the `kotlin publish <repoId>` command

You must then also create a `creds.properties` file (or whichever name you chose above), with two properties for the
username and password to use for publishing:

```
username=adele
password=imRollingInTheDeep
```

Once everything is set up, use the following command to publish all modules that enabled publishing (and that have
configured a repository with ID `someIdOfYourChoosing`):

```
kotlin publish someIdOfYourChoosing
```

If you only want to publish some specific modules, use the `-m`/`--module` option (which can be repeated to select
multiple modules). Add the `--transitive` option to also publish the local modules that the selected modules depend on:

```
kotlin publish -m my-lib --transitive someIdOfYourChoosing
```

!!! note "Don't forget to publish your dependencies"

    If your module depends on other local modules, you must enable publishing for these other modules too.
    We recommend using a template to share the publishing configuration across all your published modules.

## Publishing to the local Maven repository

To install your library into your local Maven repository, declare it with the special
`mavenLocal` URL:

```yaml title="module.yaml"
repositories:
  - url: mavenLocal
    publish: true
```

Then publish with `kotlin publish mavenLocal`. No credentials are needed.
This is the quickest way to try your library out in another project on your machine.

## Publishing to Maven Central

Maven Central is the most popular Maven repository. Most OSS libraries are published there.
Publishing your library to Maven Central makes it easier for your users to consume it.

### Prerequisites

To publish to Maven Central, you need to have:

* a Central Portal [account](https://central.sonatype.org/register/central-portal/)
* a Central Portal [namespace](https://central.sonatype.org/register/namespace/)
* a Central Portal [user token](https://central.sonatype.org/publish/generate-portal-token/) - remember the username and password parts.

### Configuration

There are a handful of requirements[^1] imposed by Sonatype to publish to Maven Central:

[^1]: You can learn more about them [on the official website](https://central.sonatype.org/publish/requirements/)

* javadocs and sources JARs must be published
* checksums for all artifacts must be published[^2]
* artifacts need to be signed with a PGP signature
* some mandatory metadata about the module must be present

[^2]: By default, the Kotlin Toolchain publishes the checksums required by Maven Central (`md5` and `sha1`) for each
artifact. You can customize this list using `settings.publishing.checksums`, with any combination of `md5`, `sha1`,
`sha256`, and `sha512`.

You can satisfy all of these requirements with a little bit of configuration:

```yaml
product: jvm/lib

description: A meaningful description for this specific module #(1)!

settings:
  publishing:
    enabled: true
    group: com.example #(2)!
    version: 1.0.0
    # artifactId is optional, and defaults to your module's name
    mavenCentral: enabled
    signArtifacts: true
    publishSources: true
    pom:
      url: https://example.com
      scm: https://github.com/my-org/example.git #(3)!
      developers:
        - name: Joffrey Bion
      licenses:
        - name: MIT
          url: https://opensource.org/license/mit
```

1. The module `description` is used as the POM description by default.
   If you need a different text in the POM, set `settings.publishing.pom.description` instead (in that case the module
   `description` is not required for Maven Central publication).
2. The `group` should correspond to the `groupId` of your Maven Central
   [namespace](https://central.sonatype.org/register/namespace/)
3. This is a shorthand for `pom.scm.url`.
   The `pom.scm.connection` and `pom.scm.developerConnection` are automatically derived from it using the value `scm:git:$url`.
   If this default doesn't work for you, you can set these properties explicitly to any value.

!!! note "Empty JavaDoc jar"

    At the moment, an empty JavaDoc JAR is added to the publication by default. We will soon add more control over this.

### Passing credentials

In order to publish using `kotlin publish mavenCentral`, you'll need to provide credentials in the form of environment
variables (usually done on the CI):

| Variable                                  | Description                                                                                                                                                            |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `KOTLIN_TOOLCHAIN_MAVEN_CENTRAL_USERNAME` | The `username` part of your Central Portal [user token](https://central.sonatype.org/publish/generate-portal-token/).                                                  |
| `KOTLIN_TOOLCHAIN_MAVEN_CENTRAL_PASSWORD` | The `password` part of your Central Portal [user token](https://central.sonatype.org/publish/generate-portal-token/).                                                  |
| `KOTLIN_TOOLCHAIN_SIGNING_KEY`            | The ASCII-armored PGP signing key to use to sign artifacts. You can export a private key in this format using the `gpg --export-secret-keys --armor <KEY_ID>` command. |
| `KOTLIN_TOOLCHAIN_SIGNING_KEY_PASSPHRASE` | (optional) The passphrase to unlock the PGP key, if there is one.                                                                                                      |
| `KOTLIN_TOOLCHAIN_SIGNING_KEY_ID`         | (optional) The ID of the signing (sub-)key to use, if `KOTLIN_TOOLCHAIN_SIGNING_KEY` contains several usable ones. See [Using a signing subkey](#using-a-signing-subkey). |

!!! note "Signing and Maven Local"

    Artifacts published to Maven Local are never signed, so you don't need a signing key for `kotlin publish mavenLocal`.
    To check the signatures locally, build the Maven Central bundle with `kotlin package --format=maven-central-bundle`.

!!! question "How do I get a PGP signing key?"

    If you have never needed a PGP signing key before, it might not be obvious to get started.
    Follow the instructions to [create and prepare a key](https://central.sonatype.org/publish/requirements/gpg) on the
    Maven Central website.

#### Using a signing subkey

A PGP key can contain several subkeys. Artifacts are signed with the only signing-capable subkey that carries its
secret key material, so you usually don't have to configure anything.

In particular, you can keep your primary key offline or on a hardware token, and only export the signing subkey:

```shell
gpg --export-secret-subkeys --armor '<SUBKEY_ID>!'
```

Such an export also contains the primary key, but only as a stub without any secret key material. Stubs are never
used for signing.

If several signing subkeys of your key can be used, publication fails with an error listing them, and you must pick
one explicitly with `KOTLIN_TOOLCHAIN_SIGNING_KEY_ID`. All the forms printed by `gpg --list-keys` are accepted: a
short key ID, a long key ID, or a full fingerprint.

!!! warning "Avoid subkeys for Maven and Nexus"

    Maven and the Nexus Repository Manager can only verify signatures against primary keys.
    Avoid signing with a subkey if you want to make sure these tools recognize your signature.

### Publishing command

Use the following command to publish all modules that have `mavenCentral` publication enabled:

```
kotlin publish mavenCentral
```

This is usually done in a CI job.

### Publishing mode

The Kotlin Toolchain provides 2 modes for publishing:

* `manual` (default): in this mode, the `kotlin publish` command uploads the bundle, then waits for its validation, and
   then stops for manual verification. Once you're ready, you can use the
   [Central Portal UI](https://central.sonatype.com/publishing/deployments) to manually publish (release) your
   artifacts.
* `auto`: the `kotlin publish` command does everything automatically from end to finish. This is useful when you want
   to fully automate your publications.

By default, the Kotlin Toolchain uses the `manual` mode, to avoid surprises.
Once the first deployment is successful, you might want to streamline the publication by switching to `auto` mode.
This can be done using `settings.publishing.mavenCentral.publishingMode: auto`.

!!! warning "One does not simply remove artifacts from Maven Central"

    When using the `auto` mode, you will not get a chance to look at the published artifacts before they are released to
    the public and set in stone in Maven Central. If there is a mistake in your publication, you will not be able to
    remove artifacts from Maven Central, because Sonatype has a strict policy about this.

### Notifying klibs.io

If you are publishing Kotlin Multiplatform modules, you can make sure developers can easily find and use your library
by setting `settings.publishing.mavenCentral.notifyKlibsIo: true`. This will automatically notify
[klibs.io](https://klibs.io) about your publication, so your project can be listed on the platform without waiting
for the regular Maven Central scan.

Example configuration:

```yaml
settings:
  publishing:
    mavenCentral:
      enabled: true
      notifyKlibsIo: true
```

You can check the indexing status of your library on klibs.io by visiting
`https://klibs.io/package/<GROUP_ID>/<ARTIFACT_ID>/<VERSION>/status`.
Note that for your artifacts to be indexed, they must meet the
[klibs.io criteria](https://klibs.io/faq#how-do-i-add-a-project).

!!! note "Don't forget to release your artifacts"

    If you are using the default `manual` publishing mode, you must later confirm the publication on the
    [Maven Central Publisher Portal](https://central.sonatype.com/publishing/deployments) for it to be released.
    If you don't do it within **4 days**, klibs.io will treat the notification as invalid and will not process it.

By default, notifications are sent to the `https://api.klibs.io/notify/artifacts` endpoint. If you need to use a
different URL, you can override it by setting the `KOTLIN_TOOLCHAIN_KLIBS_IO_API_URL` environment
variable.

### docs/src/user-guide/templates.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/templates.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/templates/

---
description: This page describes how to use templates to share configuration between modules in the project.
---
# Templates

In modularized projects, some parts of the configuration are usually the same for some or all modules.
The most common are the JDK version, the Kotlin version, compiler arguments, repositories, and publishing configuration.

The Kotlin Toolchain offers a way to extract whole sections or their parts into reusable template files.

## Basics

Template files are named `<name>.module-template.yaml` and have the same structure as `module.yaml` files.

!!! note

    Template files cannot have a `product:` section, but `@platform`-qualifiers are supported.

A template is applied to a `module.yaml` file by listing it in the `apply:` section.
The [path](basics.md#path-notation) to a template usually starts with `//` and is relative to the project root directory
(where `project.yaml` is located).

<div class="grid" markdown>
<div class="annotate">
```yaml title="module.yaml"
product: jvm/app

apply:
  - //common.module-template.yaml

dependencies:
  - io.ktor:ktor-client:3.5.1
```
</div>

<div class="annotate">
```yaml title="//common.module-template.yaml"
repositories:
  - https://my.company/maven

settings:
  kotlin:
    version: 2.4.10
‎
```
</div>
</div>

When doing this, the contents of the template are merged with that of the module file, to give an effective
configuration that looks like this:

```yaml title="Effective module config"
product: jvm/app

repositories:
  - https://my.company/maven

dependencies:
  - io.ktor:ktor-client:3.5.1

settings:
  kotlin:
    version: 2.4.10
```

You can see the effective configuration of a module using the `show settings` command:

```shell
kotlin show settings --module=my-module
```

## Nested templates

It is possible to apply templates to other templates by using the same `apply` section in the template files:

```yaml title="java.module-template.yaml"
settings:
  jvm:
    release: 11
```

```yaml title="spring.module-template.yaml"
apply:
  - //java.module-template.yaml

settings:
  springBoot: enabled
```

```yaml title="module.yaml"
product: jvm/app

apply:
  - //spring.module-template.yaml
```

The resulting effective module is:

```yaml title="Effective module.yaml"
product: jvm/app

settings:
  jvm:
    release: 11
  springBoot: enabled
```

## Resolution rules

### Precedence

The precedence is determined between entire files (`module.yaml` and templates).
The position of the `apply` section within a file doesn't matter.

The basic rules are simple:

* The `module.yaml` always takes precedence over the templates that it applies.
* A template takes precedence over the other templates that it applies (and so on, transitively).

Some pairs of templates do not apply each other even transitively, so they don't have any precedence over each other.
If such templates happen to disagree on the value of a property in the configuration, we may have a _conflict_
(see [conflict resolution](#conflict-resolution) below).

The `module.yaml` and templates essentially form a graph via `apply:`.
To respect the rules above, the effective configuration is constructed by starting from the deepest nested template(s),
and merging the contents by going level by level in that graph (topological order), following the
[merging rules](#merging-rules) (see below).

For example:

```mermaid
flowchart TD
    common["common template"]
    android["android template<br><sub>apply: common</sub>"]
    metro["metro template<br><sub>apply: common</sub>"]
    module["module.yaml<br><sub>apply: [android, metro]</sub>"]

    android --> common
    metro --> common
    module --> android
    module --> metro
```

1. the contents of the `common` templates are a starting point
2. the contents of `android` and `metro` are merged on top. They have precedence over `common`, but they don't have
   precedence over each other, so their order doesn't matter here. If they try to set the same property to different
   values, we have a conflict (see [conflict resolution](#conflict-resolution) below).
3. the contents of the `module.yaml` file are added last.

### Merging rules

Templates are applied using the same merging rules as
[platform-specific dependencies and settings](multiplatform.md#dependencysettings-propagation):

- Scalar values (strings, numbers etc.) are **overridden**.
- Mappings and lists are **appended**.

To determine who overrides who, we use the precedence rules defined in the previous section.
Here is an example:

<div class="grid" markdown>
<div class="annotate">
```yaml title="module.yaml"
product: jvm/app

apply:
  - //common.module-template.yaml

dependencies:
  - //jvm-util

settings:
  kotlin:
    version: 2.3.21
  jvm:
    release: 17
```
</div>

<div class="annotate">
```yaml title="common.module-template.yaml"
dependencies:
  - //shared

settings:
  kotlin:
    version: 2.4.10
  compose: enabled
```
</div>
</div>

After applying the template, the resulting effective module is:

```yaml title="Effective module.yaml"
product: jvm/app

dependencies:  # lists appended
  - //shared
  - //jvm-util

settings:  # objects merged
  kotlin:
    version: 2.3.21  # module.yaml value takes precedence
  compose: enabled   # from the template
  jvm:
    release: 17      # from the module.yaml
```

Each template is applied to the resulting module only once even if it is applied in multiple templates used in a module. E.g.:

```yaml title="common.module-template.yaml"
dependencies:
  - //core-lib
```

<div class="grid" markdown>
<div class="annotate">
```yaml title="client.module-template.yaml"
apply:
  - //common.module-template.yaml

dependencies:
  - //client-lib
```
</div>

<div class="annotate">
```yaml title="server.module-template.yaml"
apply:
  - //common.module-template.yaml

dependencies:
  - //server-lib
```
</div>
</div>

```yaml title="module.yaml"
product: jvm/app

apply:
  - //client.module-template.yaml
  - //server.module-template.yaml
```

will result in the effective module:

```yaml title="module.yaml"
product: jvm/app

dependencies:
  - //core-lib   # core-lib is added to the list only once
  - //client-lib
  - //server-lib
```

### Conflict resolution

If two templates define different scalar values for the same property and neither template has precedence over the other
in the `apply` graph, the Kotlin Toolchain reports a conflict.

<div class="grid" markdown>
<div class="annotate">
```yaml title="java17-compatible.module-template.yaml"
settings:
  jvm:
    release: 17
```
</div>

<div class="annotate">
```yaml title="java21-compatible.module-template.yaml"
settings:
  jvm:
    release: 21
```
</div>
</div>

With only `java17-compatible` and `java21-compatible`, `settings.jvm.release` is conflicting (`17` vs `21`)
because these templates are siblings.

```yaml title="module.yaml"
product: jvm/app

apply:
  - //java17-compatible.module-template.yaml
  - //java21-compatible.module-template.yaml

# Error: Conflicting values for property `release`
```

You can solve the conflict by explicitly setting the property value in the module applying both templates:

```yaml title="module.yaml"
product: jvm/app

apply:
  - //java17-compatible.module-template.yaml
  - //java21-compatible.module-template.yaml

settings:
  jvm:
    release: 21 #(1)!
```

1. The explicitly set value `21` takes precedence over conflicting values,
   and no conflict is reported

If you still want to keep the setting as a template, you can resolve it by introducing a template that applies both
conflicting templates __and__ defines the final value.

```yaml title="java-runtime-policy.module-template.yaml"
apply:
  - //java17-compatible.module-template.yaml
  - //java21-compatible.module-template.yaml

settings:
  jvm:
    release: 21
```

```yaml title="module.yaml"
product: jvm/app

apply:
  - //java-runtime-policy.module-template.yaml #(1)!
```

1. The value of `jvm.release` coming from `java-runtime-policy` template takes precedence over conflicting values
   from `java17` and `java21` templates, and no conflict is reported


### docs/src/user-guide/testing.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/testing.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/testing/

---
description: This page describes how tests work in the Kotlin Toolchain.
---
# Testing

Test code is located in the `test/` folder:

```
├─ src/            # production code
├─ test/           # test code
│  ├─ MainTest.kt
│  ╰─ ...
├─ testResources/  # test resources
╰─ module.yaml
```

Resources that should only be available to test code go into the `testResources/` folder.
In multiplatform modules, platform-specific test resources can be placed in `testResources@platform/` folders,
just like `src@platform/` folders for sources.

By default, the [Kotlin test](https://kotlinlang.org/api/latest/kotlin.test/) framework is preconfigured for each
platform.

!!! note "JUnit version"

    On the JVM and Android platforms, tests run with JUnit, and JUnit 5 is used by default.
    You can change this with the `settings.junit` setting, which accepts `junit-5`, `junit-4`, or `none`.
    This setting also selects which flavor of the Kotlin test library is added automatically:
    `kotlin-test-junit5`, `kotlin-test-junit`, or just `kotlin-test`, respectively.
    See the [`settings.junit` reference](../reference/module.md#settingsjunit) for more details.

Additional test-only dependencies should be added to the `test-dependencies:` section of your module
configuration file:

```yaml title="module.yaml"
product: jvm/app

# these dependencies are available in main and test code
dependencies:
  - io.ktor:ktor-client-core:2.2.0

# additional dependencies for test code
test-dependencies:
  - io.ktor:ktor-server-test-host:2.2.0
```

To add or override [toolchain settings](basics.md#settings) in tests, use the `test-settings:` section:
```yaml title="module.yaml"
# these dependencies are available in main and test code
settings:
  kotlin:
    ...

# additional test-specific setting
test-settings:
  kotlin:
    ...
```

Test settings and dependencies by default are inherited from the main configuration according to the
[configuration propagation rules](multiplatform.md#dependencysettings-propagation).
Example:
```
├─ src/
├─ src@ios/
├─ test/           # Sees declarations from src/. Executed on all platforms.
│  ├─ MainTest.kt
│  ╰─ ...
├─ test@ios/       # Sees declarations from src/, src@ios/, and `test/`. Executed on iOS platforms only.
│  ├─ IOSTest.kt
│  ╰─ ...
╰─ module.yaml
```

```yaml title="module.yaml"
product:
  type: kmp/lib
  platforms: [android, iosArm64]

# these dependencies are available in main and test code
dependencies:
  - io.ktor:ktor-client-core:2.2.0

# dependencies for test code
test-dependencies:
  - org.jetbrains.kotlin:kotlin-test:1.8.10

# these settings affect the main and test code
settings:
  kotlin:
    languageVersion: 2.1

# these settings affect tests only
test-settings:
  kotlin:
    languageVersion: 2.2 # overrides settings.kotlin.languageVersion 2.1
```


### docs/src/user-guide/yaml-primer.md

- Raw: https://raw.githubusercontent.com/JetBrains/kotlin-toolchain/cfb9126615ffd3adedafb203fb58ed9edfd70a6f/docs/src/user-guide/yaml-primer.md
- HTML: https://kotlin-toolchain.org/dev/user-guide/yaml-primer/

---
description: A brief introduction to the YAML language used in Kotlin Toolchain configuration files.
---
# Brief YAML primer

The Kotlin Toolchain uses (a subset of) the YAML language for configuration files.

YAML describes a tree of mappings and values.
Mappings have key-value pairs and can be nested.
Values can be scalars (string, numbers, booleans) and sequences (lists, sets).
YAML is indent-sensitive.

Here is a [cheat-sheet](https://quickref.me/yaml.html) and [YAML 1.2 specification](https://yaml.org/spec/1.2.2/).

Strings can be quoted or unquoted. These are equivalent:

```yaml
string1: foo bar
string2: "foo bar"
string3: 'foo bar'
```

Mapping:

```yaml
mapping-name:
  field1: foo bar
  field2: 1.2
```

List of values (strings):

```yaml
list-name:
  - foo bar
  - "bar baz"
```

List of mapping:

```yaml
list-name:
  - named-mapping:
      field1: x
      field2: y
  - field1: x
    field2: y
```
