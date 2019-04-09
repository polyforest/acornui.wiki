# Development Environment Setup

All platforms follow the same main steps and platform specific methods are provided where necessary.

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

<details>
  <summary>...what Poly Forest uses</summary>

  The Poly Forest team uses the official Oracle distribution for development (11.0.2), but it should be compatible with OpenJDK as well.  The preferred OpenJDK distribution is Zulu.
</details>

\** MAC users are encouraged to ease installation by using [Homebrew](./FAQ#what-is-homebrew) to install [jabba](./FAQ#what-is-jabba).

## Create a New App Project

TBD

## Open Pre-Existing App Project

1. [Clone Acorn UI](https://github.com/polyforest/acornui.git)*  
    `git clone https://github.com/polyforest/acornui.git`
2. [Setup global Gradle properties](./FAQ#how-to-setup-global-gradle-properties)*
3. Clone the app's repo
4. Open the project in Intellij IDEA  
   _(File > Open... > select the app's root directory)_
5. [Make sure the project is configured correctly](./FAQ#how-to-configure-the-project-structure-in-intellij)  
6. Configure the app project to [use starter resources](./FAQ#what-are-starter-resources)*
7. [Link the IDE project to Gradle](./FAQ#how-to-import-a-gradle-project)
8. [Set Intellij Project settings to **not** delegate build actions to Gradle](./FAQ#how-to-configure-gradle-delegation-settings)

_\* **Optional** - Only required if app uses starter resources and only required once per machine.  
Please see app project's documentation to see if it uses starter resources._

# Supplemental Reading

- [[Working in the Development Environment|Working-In-the-Dev-Environment]] - How do I do basic things like run the JVM app?  What is responsible for what in the build process when I do run the app?
- [[FAQ|FAQ]] - The [build section](./FAQ#build---general) holds a lot of one-off reference documentation breaking down common IDE+Gradle configuration tasks.  Some highly recommended, but optional entries are listed below:
  - [How to enable dependency auto-reloading in Intellij](./FAQ#how-to-auto-re-load-dependencies-as-intellij-detects-differences)
  - [How to turn on easu access to buried tasks in the Gradle Tool window](./FAQ#how-to-show-inherited-tasks-from-sub-projects-in-gradle-tool-window)
- [[Streamlined CI Reference|Streamlined-CI-Reference]] - Provides a quick reference for critical information when integrating CI into an Acorn UI app project.
