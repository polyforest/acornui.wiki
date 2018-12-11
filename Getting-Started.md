Under Construction...

# With Demos
- In Intellij, Open the text-demo project root directory and ensure the following:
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

### Import Gradle Project
1.  Click the event log in the lower right corner of the IDE (speech bubble icon).
2.  Click the `Import Gradle project` link in the event log.
3.  In the `Import Module from Gradle` dialog, select `Use gradle 'wrapper' task configuration`.
4.  Click `OK`.
5.  Project should sync and a Gradle toolbar should appear in the rightmost tool tray.  
_If you experience an afterEvaluate error in the sync output or see red waves under some modules in the Gradle toolbar, these are known and do not affect the functionality of build output._

## Troubleshooting
TBD