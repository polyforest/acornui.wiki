# Development Environment Setup
1. [Download and install](https://www.jetbrains.com/idea/download) Intellij IDEA _(optional/recommended)_  
    _Both Ultimate and Community editions work with Acorn UI, however, Ultimate has better JS Debugging support._
2. [Clone Acorn UI](https://github.com/polyforest/acornui.git)  
    `git clone https://github.com/polyforest/acornui.git`
3. Download and install a JDK for your platform (1.9+)\*
    - [Oracle's JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
    - [Zulu OpenJDK](https://www.azul.com/downloads/zulu/)  
  
      _or just use_  
  
    - [jabba](#jabba)\**
4. [Configure](#configure-project-structure) Project Structure in Intellij IDEA
5. Setup an `ACORNUI_HOME` Path Variable to the `acornui` project root.  
    _(Settings/Preferences > Appearance & Behavior > Path Variables)_
6. Get dependencies  
    _(Run > Run… > getDependencies.kts)_

\* Acorn UI officially supports 1.9-1.11.x

\** MAC users are encouraged to ease installation by using [Homebrew](#homebrew) to install [jabba](#jabba).

## Create Acorn UI Project
TBD

## Work With An Existing Acorn UI Project
Given a functioning [Acorn UI dev environment](#development-environment-setup), simply [configure](#configure-project-structure) Project Structure in Intellij IDEA.

### Configure Project Structure
1. Open the root project folder in Intellij IDEA.
2. Ensure the following in the Project's Structure:
3. In Intellij IDEA, Open the project's root directory and ensure the following:
    - Via `File > Project Structure > SDKs | Kotlin SDK` is listed.  
    ...see [Install Kotlin SDK in IDE](#install-kotlin-sdk-in-ide)
    - Via `File > Project Structure > Project | Project SDK` is `1.9`.  

### Install Kotlin SDK in IDE
Kotlin SDK is bundled with Intellij IDEA's Kotlin plugin.  Check the project's readme for the target version.
1. Via `File > Project Structure > SDKs`...
2. Click the `+` icon.
3. Select `Kotlin SDK`.

### Configure JDK in IDE
The Poly Forest team uses the Zulu distribution for development.  Check the project's readme for the target version (typically 1.8).
1. In Intellij, via `File > Project Structure > SDKs`...
2. Click the `+` icon.
3. Select `JDK`.
4. In the file dialog, browse to select the root directory of your zulu OpenJDK installation.
    - Windows > point to `C:\Program Files\Java\<jdk-root>`
    - MAC > point to `/Library/Java/JavaVirtualMachines/<jdk-root>/Contents/Home`
    - [jabba](#jabba) > Refer to jabba documentation on where jdks are stored by jabba for your platform
5. Still in the `Project Structure` dialog, go to the `Project` pane and set the `Project SDK` to the one just configured.

---

### Homebrew
[Homebrew](https://brew.sh/) is a package manager for MACOS.

#### Install

_From a [terminal](#mac-os-terminal)..._

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

#### Quick Reference

_From a [terminal](#mac-os-terminal)..._

* **install**  
    `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* **uninstall**  
    `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall)"`
* **update Homebrew**  
    `brew update`
* **update all outdated packages**  
    `brew upgrade`

### jabba
[jabba](https://github.com/shyiko/jabba) is a *cross-platform* JDK/JRE manager.

It aids in downloading, installing/uninstalling official Oracle or OpenJDK distros side-by-side, and switching out `JAVA_HOME` and its interaction with `PATH`.

#### Install - MAC OS

_From a [terminal](#mac-os-terminal)..._

      brew install jabba

#### Install - Other Platforms
See [jabba](https://github.com/shyiko/jabba) documentation for easy installation.

### MAC OS Terminal

_To bring up a terminal..._
    `CMD+SPACEBAR` --> `Terminal` (and autocomplete)
