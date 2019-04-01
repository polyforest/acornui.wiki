# Acorn UI & CI

Acorn UI uses Gradle to automate dev and CI environment tasks that are common to most projects.

Build engineers will likely want to customize or augment the basic offering to suit the specific needs of their product and/or organization, but such modification is not covered in this guide.

Acorn UI **does not** provide configuration for various CI servers.  Instead, it provides the typical tasks that can be called on a command line which is ubiquitously supported by most CI servers.

# Prep
Because Acorn UI releases and snapshot artifacts are not published to a repository yet, a local clone of Acorn UI targeting the commit desired is still required.

1. Clone of `polyforest/acornui` and checkout the target commit desired.
2. Clone of the Kapali repo.
3. Put `ACORNUI_HOME=<full path to acornui project>` in global Gradle properties  
   _(Global gradle properties are stored in `GRADLE_USER_HOME`, which defaults to `<HOME_DIRECTORY>/.gradle` when unset)_
   
    1. Windows => `%USERPROFILE%/.gradle/gradle.properties`
    2. *nix => `~/.gradle/gradle.properties`

# Reference

### Gradle Wrapper

All CLI commands use the Gradle wrapper.  This means that build machines do not require to be bootstrapped with a Gradle installation!

Please consult the following table for invoking the Gradle wrapper on a particular platform:

| Windows                       | *nix Systems               |
|-------------------------------|----------------------------|
| `gradlew.bat <task commands>` | `./gradlew <task command>` |

### Supported Tasks
For documentation simplicity, all CLI commands use the *nix Gradle wrapper invocation and assume the app module has not been renamed.  All gradle commands should be run from `Kapali/Application/Frontend/`.

| Goal | CLI Command | Output Location(s) |
|---|---|---|
| Build a fat jar*      | `./gradlew clean app:jvmFatJar`            | Jar - `<project-root>/app/build/libs/app-jvm-<version-num>.jar`<br><br>Directory - `<project-root>/app/build/processedResources/allMain/dev` |
| Build development JS | `./gradlew clean populateWebDirectory`     | Directory - `<project-root>/app/www`     |
| Build production JS  | `./gradlew clean populateProdWebDirectory` | Directory - `<project-root>/app/wwwDist` |

\* Coming soon

### Notes Addendum
**Build a fat jar** - Performs a clean, then builds a self-executing jar that contains all source dependencies and prepares a working directory of resources to be used with it at runtime.  **Does not** set execution rights necessary for the target platform (e.g. chmod).

**Build development JS** - Performs a clean and then builds directory of processed dev sources and resources suitable for deployment to a web server.

**Build production JS** - Performs a clean and then builds directory of processed production sources and resources suitable for deployment to a web server.

## Non-Standard Projects
Note the commands above assume a standard Acorn UI project setup, but some projects may change the name of their app module or support multiple apps in a single Gradle multi-project.

### Multiple apps

1.  Multiple Gradle Multi-Projects  
    Usually used when wanting to work on lots of Acorn UI apps in a single repo, but not necessarily build them together.
    
    Identifying factors?  No `settings.gradle.kts` in the root of the project + Multiple `settings.gradle.kts` scripts in different subdirectories.
    
    Requires a Gradle Wrapper invocation per Gradle project root (`settings.gradle.kts` directories).
    
    In this case, simply adjust the paths accordingly.
2.  Multiple Apps in a Single Gradle Multi-Project  
    Usually used when wanting to work on several related Acorn UI apps in a single repo that share a lot of configuration.  Allows building multiple apps with a single Gradle Wrapper invocation.
    
    **Not supported yet!**
