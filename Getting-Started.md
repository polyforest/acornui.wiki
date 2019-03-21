# Development Environment Setup

Acorn UI currently requires to build an app's Acorn UI depedencies locally, so this guide will walk through setting up this aspect before moving on to either [creating a new app project](#create-a-new-app-project) or [working with a pre-existing app project](#open-pre-existing-app-project).

## Install an IDE
_(optional/recommended)_

[Download and install](https://www.jetbrains.com/idea/download) Intellij IDEA*  
_Both Ultimate and Community editions work with Acorn UI, however, Ultimate has better JS debugging support._
    
\* Other IDEs besides Intellij are untested and not recommended unless a contributor has a passion for increasing support for their favorite IDE

## Install a JDK

Download a JDK for your platform (1.9+)\*
    - [Oracle's JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
    - [Zulu OpenJDK](https://www.azul.com/downloads/zulu/)  
  
      _or just use_  
  
    - [jabba](#jabba)\**

\* Acorn UI officially supports JDKs 1.9-1.11.x  
The Poly Forest team uses the official Oracle distribution for development (11.0.2), but it should be compatible with OpenJDK as well.  The preferred OpenJDK distribution is Zulu.

\** MAC users are encouraged to ease installation by using [Homebrew](#homebrew) to install [jabba](#jabba).

## Setup Acorn UI Project

1. [Clone Acorn UI](https://github.com/polyforest/acornui.git)  
    `git clone https://github.com/polyforest/acornui.git`
2. Open the project in Intellij IDEA  
   _(File > Open... > select `acornui` directory)_
3. [Configure](#configure-project-structure) Project Structure
4. Setup an `ACORNUI_HOME` Path Variable to the `acornui` directory  
   _(Settings/Preferences > Appearance & Behavior > Path Variables)_
5. Get Acorn UI dependencies  
   _(Run > Run… > getDependencies.kts)_

---

Now that the Acorn UI project is configured, it's possible to [create a new app project](#create-a-new-app-project) or [work with a pre-existing app](#open-pre-existing-app-project).

## Create a New App Project
_Given a functioning [Acorn UI dev environment](#development-environment-setup)..._

TBD

## Open Pre-Existing App Project
_Given a functioning [Acorn UI dev environment](#development-environment-setup)..._

[Configure](#configure-project-structure) the app project's Project Structure in Intellij IDEA.

# Troubleshooting Reference
If you experience any issues, this section should help you through it.  If what you've experienced isn't here, please contribute!

---

# Miscellaneous Reference
The sections below are typically used by sections above to break down certain tasks.

### Configure Project Structure

1. Open the root project folder in Intellij IDEA.
2. Ensure the following in the Project's Structure:
3. In Intellij IDEA, Open the project's root directory and ensure the following:
    - Via `File > Project Structure > SDKs | Kotlin SDK` is listed  
    ...see [Install Kotlin SDK in IDE](#install-kotlin-sdk-in-ide) if it isn't
    - Via `File > Project Structure > Project | Project SDK` is the project's target JDK version  
    ...see [Configure JDK in IDE](#configure-jdk-in-ide) if it isn't

#### Install Kotlin SDK in IDE
Kotlin SDK is bundled with Intellij IDEA's Kotlin plugin.  Check the project's readme for the target version.

1. Via `File > Project Structure > SDKs`...
2. Click the `+` icon.
3. Select `Kotlin SDK`.

#### Configure JDK in IDE

1. In Intellij, via `File > Project Structure > SDKs`...
2. Click the `+` icon
3. Select `JDK`
4. In the file dialog, browse to select the root directory of your JDK installation
    - Windows > point to `C:\Program Files\Java\<jdk-root>`
    - MAC > point to `/Library/Java/JavaVirtualMachines/<jdk-root>/Contents/Home`
    - [jabba](#jabba) > Refer to jabba documentation on where jabba stores JDKs for your platform
5. Still in the `Project Structure` dialog, go to the `Project` pane and set the `Project SDK` to the one just configured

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
