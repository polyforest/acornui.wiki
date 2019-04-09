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
  
    - [jabba](#what-is-jabba)\**

\* Acorn UI officially supports JDKs 1.9-1.11.x  
The Poly Forest team uses the official Oracle distribution for development (11.0.2), but it should be compatible with OpenJDK as well.  The preferred OpenJDK distribution is Zulu.

\** MAC users are encouraged to ease installation by using [Homebrew](#homebrew) to install [jabba](#what-is-jabba).

## Setup Acorn UI Project

1. [Clone Acorn UI](https://github.com/polyforest/acornui.git)  
    `git clone https://github.com/polyforest/acornui.git`
2. Open the project in Intellij IDEA  
   _(File > Open... > select `acornui` directory)_
3. [Configure](#how-to-configure-the-project-structure-in-intellij) Project Structure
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

[Configure](#how-to-configure-the-project-structure-in-intellij) the app project's Project Structure in Intellij IDEA.

# Troubleshooting Reference
If you experience any issues, this section should help you through it.  If what you've experienced isn't here, please contribute!

---

# Miscellaneous Reference
The sections below are typically used by sections above to break down certain tasks.





