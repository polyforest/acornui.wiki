# Setting Up a New Project

## Install Intellij IDEA
_(Optional / Recommended)_
- [Download Ultimate](https://www.jetbrains.com/idea/download/download-thanks.html?platform=mac)
- [Download Community](https://www.jetbrains.com/idea/download/download-thanks.html?platform=mac&code=IIC)

## Create Acorn UI project
- [Clone AcornUi](https://github.com/polyforest/acornui.git).
- Open a terminal at the root directory of the `acornui` project.
- Run the `newProject` task...
    - Windows: `gradlew.bat newProject`
    - MAC & *nix:  `./gradlew newProject`
- Follow the prompts and then proceed with setting up the new project in Intellij via [instructions for demo projects](#with-demos)

_`newProject` task will not be enabled until it is ready for public use_

## With Demos
These instructions can be used for any project that needs to be setup in Intellij.
- In Intellij, Open the project's root directory and ensure the following:
    - Via `File > Project Structure > SDKs | Kotlin SDK` is listed.  
    ...see [Install Kotlin SDK](#install-kotlin-sdk)
    - Via `File > Project Structure > Project | Project SDK` is `1.8`.  
    ...see [Download & Install OpenJDK](#download-&-install-openjdk)
- Import/link the Gradle project using custom task wrapper.  
...see [Import Gradle Project](#import-gradle-project)
- Run `runJvm` gradle task.  
...see [Running a Gradle Task](#running-gradle-tasks)
- Follow any remaining setup instructions provided by build and re-run `runJvm` gradle task.

### Install Kotlin SDK
Kotlin SDK is bundled with Intellij's Kotlin plugin.  Check the project's readme for the target version.
1. Via `File > Project Structure > SDKs`...
2. Click the `+` icon.
3. Select `Kotlin SDK`.

### Download & Install OpenJDK
The Poly Forest team uses the Zulu distribution for development.  Check the project's readme for the target version (typically 1.8).
1.  [Download and install OpenJDK for your platform](https://www.azul.com/downloads/zulu/).
2.  In Intellij, via `File > Project Structure > SDKs`...
3.  Click the `+` icon.
4.  Select `JDK`.
5.  In the file dialog, browse to select the root directory of your zulu OpenJDK installation.
6.  Still in the `Project Structure` dialog, go to the `Project` pane and set the `Project SDK` to the one just configured.

### Import Gradle Project
1.  Click the event log in the lower right corner of the IDE (speech bubble icon).
2.  Click the `Import Gradle project` link in the event log.
3.  In the `Import Module from Gradle` dialog, select `Use gradle 'wrapper' task configuration`.
4.  Click `OK`.
5.  Project should sync and a Gradle toolbar should appear in the rightmost tool tray.

_If you experience an afterEvaluate error in the sync output or resolution errors accompanied by red waves under some modules in the Gradle toolbar, these are known and do not affect the functionality of build output._

### Running Gradle Tasks
There are many ways to run Gradle tasks.  Below is just one way, so feel free to consult Intellij's documentation for this.

In Poly Forest supported builds, relevant tasks have been put into groups prefixed with `.ap.` on the root project module.

To run the `runJvm` task...
1.  Open the Gradle toolbar menu to the right.
2.  Expand the menu item (module) that says `(root)` next to it.
3.  Expand the `Tasks` sub-menu.
4.  Expand the `ap.application` group.
5.  Double-click `runJvm`

#### Running in Debug
There are several ways to run a task in debug, but two that really matter.

When running a Gradle task, Intellij will auto-generate a temporary run/debug configuration based on the Gradle configuration template.


*   After running a Gradle task, one can select the debug button for the auto-generated configuration that just ran.
*   Right click the task in the Gradle toolbar and select to run it as debug.

According to Intellij, the second method can sometimes work on forked processes where the first method might fail.

-----
If breakpoints in Gradle core code are desired, ensure that the `all` distribution was retrieved in the `gradle/gradle-wrapper.properties` file (this is the default).

There is a known limitation right now that the debugger will not stop on breakpoints set on top level elements in kotlin scripts.  A common work around is to temporarily embed what is being debugged in an object declaration.

## Troubleshooting
### Gradle JVM Option is incorrect
When importing a gradle project, if you get this error, it means the project's JDK was not setup before importing the project.

1.  Click `OK` to clear the error.
2.  Click `Cancel` to cancel the Gradle Import.
3.  Follow directions in [Download & Install OpenJDK](#download-&-install-openjdk).
4.  Restart Intellij.
5.  Follow directions in [Import Gradle Project](#import-gradle-project).

### Loads of `Problems` in Project Structure
While this will not affect your build, this can be annoying and is usually due to not having a Kotlin SDK setup before importing a Gradle project.  Below is the quickest way to make your IDE happy.

1.  Follow directions in [Install Kotlin SDK](#install-kotlin-sdk).
2.  Restart Intellij.

The other issues there might be are from Intellij wanting the user to configure the modules that the IDE could not resolve correctly when importing/syncing the composite build.  These will not cause any functional issues, but if they do, please submit a ticket.

### Unable to get Gradle home directory
Sometimes, when opening a build.gradle.kts file, "Unable to get Gradle home directory" error is given at the top of the file momentarily, even if the project was never configured using a local installed gradle distribution.

1.  Close all project files in Intellij.
2.  `File > Invalidate Caches / Restart`
