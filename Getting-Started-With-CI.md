# CI Getting Started

The prime example for getting started targets building the webgl backed web app but is written so it may be adapted to various [available tasks](#available-tasks) such as building another target or running tests.

1. [Ensure build machine requirements](About-Build-and-CI#build-machine-requirements)
2. [Deploy](#deploy-required-code) code required for the build machine/environment
3. [Build](#build-artifacts) artifacts and/or run specific tasks**
4. [Deploy](#deploy-artifacts) the artifacts

\** Also If you don't want to build something, this is a good step to substitute any task as Gradle will automatically trigger dependent tasks to run.

## Deploy Required Code

In order to build an Acorn UI app, it's important to get the code onto the build environment so it can be built.  This is expected.  But there can also be other scenarios which require more code to be deployed if those dependencies cannot be consumed by Gradle.*

Acorn UI and Acorn UI build artifacts are not available from public artifact repos yet, so we will run through the easiest way to handle this problem below using git to pull the code onto a single build environment and build them from source.\**

1. Prep the Acorn UI Gradle plugins

    1. Clone [`polyforest/acornui-gradle-plugin`](https://github.com/polyforest/acornui-gradle-plugin.git)
    2. Checkout/use latest (recommended)

2. Prep Acorn UI

    1. Clone [`polyforest/acornui`](https://github.com/polyforest/acornui.git)
    2. Checkout/use desired target commit
    3. Build and publish to the machine's local Maven repository  
    _with the root Gradle project directory as the working directory (<base-path>/acornui), execute the following_  
       ```
       ./gradlew publishToMavenLocal
       ```

3. Prep the App project

    1. Clone of the app repo
    2. Checkout/use desired target commit

4. Put `ACORNUI_HOME=<full path to acornui project>` in global Gradle properties
   _(Global gradle properties are stored in `GRADLE_USER_HOME`, which defaults to `<HOME_DIRECTORY>/.gradle` when unset)_
      
    1. Windows => `%USERPROFILE%/.gradle/gradle.properties`
    2. *nix => `~/.gradle/gradle.properties`

    ```properties
     # <DO NOT> Use platform symbolic path variables such as `%USERPROFILE%` or `~`
     ACORNUI_HOME=<absolute-path-to-acornui-project-directory>
     ```

<details>
  <summary><i>Footnotes</i></summary>

\* Two common scenarios are when needing to support heavily modified forked libraries that **can't** be published or simply if the artifact is not yet available from a repository (e.g. locally stored on file system, internally hosted repo on a network or managed environment, or from a public repository such as Maven Central or JCenter).  The easiest way to use Gradle is to allow it to download and manage dependencies for you by retrieving them from an artifact repository.

\** Although this is by no means the most efficient method of solving this problem, it's the easiest and most self-contained.  Developers are more than welcome to host their own artifact repositories to help speed up the build process in certain scenarios or comply with organizational security requirements, but doing so is out of the scope of this documentation.
</details>

## Build Artifacts

_or run any [available task](#available-tasks)_

Build and publish to the machine's local Maven repository  
      
```bash
// By Acorn UI and Gradle convention, the "root Gradle project directory" is also the project's directory.
// For unconventional projects, look for the topmost settings.gradle.kts script within the project directory.
// That is the "root Gradle project directory"
//
// For example, acornui-gradle-plugin follows convention, so it's Gradle root is ->
//     <base-path>/acornui-gradle-plugin

// Just for display.  Contains newlines.
cd <any-base-path>/acornui-gradle-plugin && ./gradlew clean publishToMavenLocal 
  && 
cd <any-base-path>/acornui && ./gradlew clean publishToMavenLocal 
  && 
cd <any-base-path>/$APP_PROJECT_DIRECTORY && ./gradlew clean app:populateWebDirectory

// For copying/editing to adapt.  Does not contain newlines
cd <any-base-path>/acornui-gradle-plugin && ./gradlew clean publishToMavenLocal && cd <any-base-path>/acornui && ./gradlew clean publishToMavenLocal && cd <any-base-path>/$APP_PROJECT_DIRECTORY && ./gradlew clean app:populateWebDirectory
```

The last bash command above equates to the Gradle wrapper running the `clean` task first, then the `populateWebDirectory` task on the `app` Gradle subproject all within the same Gradle jvm instance.*

One thing of note is that this command could easily be parametrized like `./gradlew $TASK_HOOK` to allow for one or multiple commands in different CI jobs.  See the [Gradle command line task execution documentation](https://docs.gradle.org/current/userguide/command_line_interface.html#sec:command_line_executing_tasks) for more details on just what Gradle can do and how multiple tasks in a single Gradle command are run.

\* This behavior might be different depending on how Gradle is configured or what kinds of features Gradle develops.

## Deploy Artifacts

Acorn UI currently does not provide any automated mechanisms for deploying artifacts or packaging, installing, etc JVM applications (fatjar or otherwise).

- JS  -> produces a directory of flat files suitable for deployment to a web server
- JVM -> by default, non-fat jars are produced in each module's build directory

Looking for where these are and what tasks produce them? Check out the section on [available tasks](#available-tasks).

---
---

# Reference

## Gradle Wrapper

All CLI commands use the Gradle wrapper.  This means that build machines do not require to be bootstrapped with a Gradle installation!

Please consult the following table for invoking the Gradle wrapper on a particular platform:

| Windows                       | *nix Systems               |
|-------------------------------|----------------------------|
| `gradlew.bat <task commands>` | `./gradlew <task command>` |

## Available Tasks

For documentation simplicity, all CLI commands use the *nix Gradle wrapper invocation and assume the app module has not been renamed.  All Gradle Wrapper commands should use the root Gradle project directory as the working directory (see [the code example comments for info on how to determine this](#build-artifacts)).

| Goal | CLI Command | Output Location(s) |
|---|---|---|
| Build a fat jar*      | `./gradlew clean app:jvmFatJar`            | Jar - `<project-root>/app/build/libs/app-jvm-<version-num>.jar`<br><br>Directory - `<project-root>/app/build/processedResources/allMain/dev` |
| Build development JS | `./gradlew clean populateWebDirectory`     | Directory - `<project-root>/app/www`     |
| Build production JS  | `./gradlew clean populateProdWebDirectory` | Directory - `<project-root>/app/wwwDist` |

\* Not implemented but planned

### Goal Addendum

**Build a fat jar** - Performs a clean, then builds a self-executing jar that contains all source dependencies and prepares a working directory of resources to be used with it at runtime.  **Does not** set execution rights necessary for the target platform (e.g. chmod).

**Build development JS** - Performs a clean and then builds directory of processed dev sources and resources suitable for deployment to a web server.

**Build production JS** - Performs a clean and then builds directory of processed production sources and resources suitable for deployment to a web server.
