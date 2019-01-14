# Development Environment Setup
1. [Download and install](https://www.jetbrains.com/idea/download) Intellij IDEA _(optional/recommended)_  
    _Both Ultimate and Community editions work with Acorn UI, however, Ultimate has better JS Debugging support._
2. [Clone Acorn UI](https://github.com/polyforest/acornui.git)
3. [Download and install](https://www.azul.com/downloads/zulu/) OpenJDK for your platform (1.8)
4. [Configure](#configure-project-structure) Project Structure in Intellij IDEA
5. Setup an `ACORNUI_HOME` Path Variable to the `acornui` project root.  
   _(Settings/Preferences > Appearance & Behavior > Path Variables)_
6. Get dependencies  
   _(Run > Run… > getDependencies.kts)_

## Create Acorn UI Project
TBD

## Work With An Existing Acorn UI Project
Given a functioning [Acorn UI dev environment](#development-environment-setup), simply [configure](#configure-project-structure) Project Structure in Intellij IDEA.

### Configure Project Structure
1. Open the root project folder in Intellij IDEA.
2. Ensure the following in the Project's Structure:
3. In Intellij IDEA, Open the project's root directory and ensure the following:
    - Via `File > Project Structure > SDKs | Kotlin SDK` is listed.  
    ...see [Install Kotlin SDK in IDE](#install-kotlin-sdkin-ide)
    - Via `File > Project Structure > Project | Project SDK` is `1.8`.  

### Install Kotlin SDK in IDE
Kotlin SDK is bundled with Intellij IDEA's Kotlin plugin.  Check the project's readme for the target version.
1. Via `File > Project Structure > SDKs`...
2. Click the `+` icon.
3. Select `Kotlin SDK`.

### Configure OpenJDK in IDE
The Poly Forest team uses the Zulu distribution for development.  Check the project's readme for the target version (typically 1.8).
1. [Download and install](https://www.azul.com/downloads/zulu/) OpenJDK for your platform (1.8)
2. In Intellij, via `File > Project Structure > SDKs`...
3. Click the `+` icon.
4. Select `JDK`.
5. In the file dialog, browse to select the root directory of your zulu OpenJDK installation.
    - Windows > point to `C:\Program Files\Java\<jdk-root>`
    - MAC > point to `/Library/Java/JavaVirtualMachines/<jdk-root>/Contents/Home`
6. Still in the `Project Structure` dialog, go to the `Project` pane and set the `Project SDK` to the one just configured.