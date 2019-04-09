## Build - General

<!-- Inline Anchors | Must create custom anchors in summary elements because headings css cannot be overwritten to use "display: inline;".  This means the arrow and the heading render on separate lines. -->
<details>
  <summary><b><a name="how-to-configure-the-project-structure-in-intellij"></a>How to Configure the Project Structure in Intellij</b></summary>

  1. Open the root project folder in Intellij IDEA.
  2. Ensure the following in the Project's Structure:
      - Via `File > Project Structure > SDKs | Kotlin SDK` is listed*  
      ...see [Install Kotlin SDK in IDE](#how-to-install-kotlin-sdk-in-intellij) if it isn't
      - Via `File > Project Structure > Project | Project SDK` is the project's target JDK version  
      ...see [Configure JDK in IDE](#how-to-configure-jdk-in-intellij) if it isn't

  \* Step might be unnecessary, test without
</details>


<details>
  <summary><b><a name="how-to-install-kotlin-sdk-in-intellij"></a>How to Install Kotlin SDK in Intellij</b></summary>

  Kotlin SDK is bundled with Intellij IDEA's Kotlin plugin.  Check the project's readme for the target version.

  1. Via `File > Project Structure > SDKs`...
  2. Click the `+` icon.
  3. Select `Kotlin SDK`.
</details>

<details>
  <summary><b><a name="how-to-configure-jdk-in-intellij"></a>How to Configure JDK in Intellij</b></summary>

  1. In Intellij, via `File > Project Structure > SDKs`...
  2. Click the `+` icon
  3. Select `JDK`
  4. In the file dialog, browse to select the root directory of your JDK installation
      - Windows > point to `C:\Program Files\Java\<jdk-root>`
      - MAC > point to `/Library/Java/JavaVirtualMachines/<jdk-root>/Contents/Home`
      - [jabba](#what-is-jabba) > Refer to jabba documentation on where jabba stores JDKs for your platform
  5. Still in the `Project Structure` dialog, go to the `Project` pane and set the `Project SDK` to the one just configured
</details>

<details>
  <summary><b><a name="what-is-homebrew"></a>What is Homebrew</b></summary>

  [Homebrew](https://brew.sh/) is a package manager for MACOS.

  #### How do I Install Homebrew

  _From a [terminal](#how-to-bring-up-a-terminal-on-mac)..._

      /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

  #### What Are the Basic Commands of Homebrew

  _From a [terminal](#how-to-bring-up-a-terminal-on-mac)..._

  * **install**  
      `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
  * **uninstall**  
      `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall)"`
  * **update Homebrew**  
      `brew update`
  * **update all outdated packages**  
      `brew upgrade`
</details>

<details>
  <summary><b><a name="what-is-jabba"></a>What is Jabba</b></summary>

  [jabba](https://github.com/shyiko/jabba) is a *cross-platform* JDK/JRE manager.

  It aids in downloading, installing/uninstalling official Oracle or OpenJDK distros side-by-side, and switching out `JAVA_HOME` and its interaction with `PATH`.

  #### How to Install jabba on MAC

  _From a [terminal](#how-to-bring-up-a-terminal-on-mac)..._

        brew install jabba

  #### How to Install jabba on a PC
  See [jabba](https://github.com/shyiko/jabba) documentation for easy installation.
</details>

<details>
  <summary><b><a name="how-to-bring-up-a-terminal-on-mac"></a>How to Bring Up a Terminal on MAC</b></summary>

  _To bring up a terminal..._
      `CMD+SPACEBAR` --> `Terminal` (and autocomplete)
</details>

## Build - Gradle & Intellij

<details>
  <summary><b><a name="how-to-setup-global-gradle-properties"></a>How To Setup Global Gradle Properties</b></summary>

  <details>
    <summary><i>Context</i></summary>

    Global Gradle properties affect **all** projects on the machine.  As such this only needs to be done once per machine. See [Gradle Documentation](https://docs.gradle.org/current/userguide/build_environment.html) for more information.
  </details>

  **To setup Gradle's global properties:**
  _(only necessary if setting up a project to [use starter resources](#how-to-configure-an-app-to-use-basic-starter-resources)_

  1. Open up the global `gradle.properties` file to edit  
     _(stored at `GRADLE_USER_HOME/gradle.properties`,  
     defaults to `<HOME_DIRECTORY>/.gradle/gradle.properties` when `GRADLE_USER_HOME` is unset)_

      1. Windows => `%USERPROFILE%/.gradle/gradle.properties`
      2. For MAC/*nix => `~/.gradle/gradle.properties`  
      <**DO**> Create the `gradle.properties` file if it doesn't exist already

  2. Add the following property entries
  
     ```properties
     # <DO NOT> Use platform symbolic path variables such as `%USERPROFILE%` or `~`
     ACORNUI_HOME=<absolute-path-to-acornui-project-directory>
     ```
</details>

<details>
  <summary><b><a name="how-to-import-a-gradle-project"></a>How to Import a Gradle Project</b></summary>

  <details>
    <summary><i>Context</i></summary>

    In order for users to be able to use Gradle with an IDE project, the IDE must import and link the Gradle project.  When a Gradle project is imported, the IDE populates various settings, Project Structure, etc by evaluating and gleaning information from the Gradle project.

    It also makes the Gradle Tool Window available _(see [Refreshing Gradle Provided Data](#how-to-refresh-gradle-provided-data-in-intellij) for a screenshot)_.  When a user runs a task from this window directly, Gradle will always be the runner, regardless of the [build action delegation setting](#how-to-configure-gradle-delegation-settings).

    Importing a Gradle project links the IDE project with the Gradle project which basically means now the IDE will remember all of the settings derived from Gradle, and make the Gradle Tool Window available automatically when the IDE project is re-opened.
  </details>

  **To import/link a Gradle project:**

  1. Go to the event log tool window  
     _(View > Tool Windows > Event Log)_
  2. Click the `Import Gradle project` link in the Event Log Tool Window:  
  ![LinkGradleProject](images/LinkGradleProject.png "Link Gradle Project")
  3. In the `Import Module from Gradle` dialog, use the following settings:  
  ![GradleImportIDE](images/GradleImportIDE.png "Import Gradle Project Settings")
  4. Click `OK`.
  5. Project should sync and a Gradle toolbar should appear in the rightmost tool tray.
</details>

<details>
  <summary><b><a name="how-to-refresh-gradle-provided-data-in-intellij"></a>How to Refresh Gradle Provided Data in Intellij</b></summary>

  <details><summary><i>Context</i></summary>

  Each time a piece of Gradle project provided data changes, the IDE will need to import those changes for them to have any effect on the IDE.  For IDE projects that are already linked to a Gradle project, this process is usually called refresh or sync.
  </details>

  **To sync Gradle changes to the IDE:**

  Open the Gradle Tool Window to the right and click the refresh button pictured below.

  ![GradleRefreshIDE](images/GradleRefreshIDE.png "Gradle Refresh")

  <details>
    <summary><i><b>Note!</b></i></summary>

    _Many actions cause Gradle project refresh/sync to run automatically and most developers won't need to do this manually in the course of normal iteration._

    _**However**, if a developer alters build code or they add a new module, they should refresh the Gradle project so the IDE can be aware of new dependencies or other things that can affect the IDE's JVM compilation.  JS would be unaffected as Gradle handles JS compilation_
    </details>
  </details>
</details>

<details>
  <summary><b><a name="how-to-refresh-gradle-dependencies-manually-in-intellij"></a>How to Refresh Gradle Dependencies Manually in Intellij</b></summary>

  <details>
    <summary><i>Context</i></summary>

    Usually all that is necessary is to [sync the Gradle project](#how-to-refresh-gradle-provided-data-in-intellij), but sometimes code shows up red in the editor after certain actions and a sync will not cut it.

    On some projects, syncing the entire project can be costly because the entire build must be evaluated by Gradle and the IDE instead of just the dependencies.
  </details>

  **To refresh dependencies manually, just select `Refresh dependencies` from the the right-click drop-down menu off of the root node in the Gradle Tool Window:**

  ![GradleRefreshDependenciesManually](images/GradleRefreshDependenciesManually.png "Manually Refresh Dependencies")
</details>

<details>
  <summary><b><a name="how-to-auto-re-load-dependencies-as-intellij-detects-differences"></a>How to Auto Re-load Dependencies as Intellij Detects Differences</b></summary>

  It's always convenient and recommended to opt into the IDE auto-loading dependencies when they change.
  
  However, this setting can only be set when the IDE detects a dependency change and places a small blue ribbon dialog in the top of the current editor tab.

  <!-- TODO | Get screenshot of dependency refresh auto-load and review language of surrounding material for accuracy  -->
  <!-- TODO | Show how to set this globally for future Gradle projects? -->
      screenshot coming!
</details>

<details>
  <summary><b><a name="how-to-configure-gradle-delegation-settings"></a>How to Configure Gradle Delegation Settings</b></summary>

  To support IDE building, ensure that building is not being delegated to Gradle in the IDE `Settings`/`Preferences` for the current project.

  ![GradleRunnerSettings](images/GradleRunnerSettings.png "Gradle Runner IDE Settings")
</details>

<details>
  <summary><b><a name="how-to-show-inherited-tasks-from-sub-projects-in-gradle-tool-window"></a>How to Show Inherited Tasks From Sub-Projects in Gradle Tool Window</summary>
  
  While not always available, this setting is recommended.  It allows users to execute tasks only found in sub-projects (non top-level nodes in the Gradle Tool window) from the root node.
  
  Then users do not have to hunt down obscure tasks in various sub-projects to run them.
  
  The only way it is accessible is by searching for `Display tasks inherited from sub-projects` via `Help > Find Action...`.  Simply click the `ON|OFF` toggle button next to the option in the action search results.
  
  ![ShowTasksFromGradleSub-ProjectsInIntellij](images/Show_Tasks_From_Gradle_Sub-Projects_In_Intellij.png "Show Tasks From Gradle Sub-Projects In Intellij")
</details>

<details>
  <summary><b><a name="how-to-publish-acorn-ui-locally"></a>How to Publish Acorn UI Locally</b></summary>

  Since the IDE treats Acorn UI dependencies as external in app projects, those dependencies' artifacts must be published somewhere.

  Given Acorn UI isn't yet publishing its artifacts to an artifact repository, developers are required to publish them to their local Maven repository.  This is trivial with Gradle.

  **To publish Acorn UI locally, run the `publishToMavenLocal` task found in the `publishing` group from the Gradle Tool Window**  
  _(to run, double-click the task located at `acornui > acornui > Tasks > publishing > publishToMavenLocal`)_
</details>

<details>
  <summary><b><a name="what-are-starter-resources"></a>What Are Starter Resources</b></summary>

  Starter resources are available to get started with an Acorn UI app project quickly.  Colloquially, these are referred to as packs, but they are simply a directory that contain a resources directory and, optionally, tools for working with those resources.  They are opt-in.

  Currently, `basic` is the only available starter resource pack.

  Acorn UI build will not install tools into app projects automatically.  To install, it's recommended to copy/paste the tool from the resource pack to a destination in your project relative to resource directories that override starter assets with custom assets.

  _(e.g. `basic/BasicAssets.fla` which is a sibling to `basic/resources` would usually be copied to `<app-root>/<app-module>/src/commonMain` as this will make it a sibling of `<app-root>/<app-module>/crc/commonMain/resources`)_
</details>

<details>
  <summary><b><a name="how-to-configure-an-app-to-use-basic-starter-resources"></a>How to Configure an App to Use Basic Starter Resources</b></summary>

  Given starter resource packs are currently stored in Acorn UI's VCS repo, Gradle needs to know where the local Acorn UI git repository is.

  We will only need to set the required property once for the entire machine since we'll use global Gradle properties.

  1. Put `ACORNUI_HOME=<full path to acornui project>` in global Gradle properties  
     _(Global gradle properties are stored in `GRADLE_USER_HOME`, which defaults to `<HOME_DIRECTORY>/.gradle` when unset)_

      1. Windows => `%USERPROFILE%/.gradle/gradle.properties`
      2. *nix => `~/.gradle/gradle.properties`  
      <**DO**> Create the `gradle.properties` file if it doesn't exist already  
      <**DO NOT**> Use platform symbolic path variables in `ACORNUI_HOME` such as `%USERPROFILE%` or `~`

  2. Ensure `USE_BASIC_ASSETS=true` appears in the app project's properties `<APP_PROJECT>/gradle.properties`

  3. [Refresh the Gradle project](#how-to-refresh-gradle-provided-data-in-intellij)  
     _([Refreshing dependencies](#how-to-refresh-gradle-dependencies-manually-in-intellij) may be required)_
</details>

<details>
  <summary><b><a name="how-to-override-a-starter-resources"></a>How to Override a Starter Resource</b></summary>

  <details>
    <summary><i>Context</i></summary>

    Resource packs are nothing more than directories.

    For reference, check out all of the available starter resource packs [here](https://github.com/polyforest/acornui/tree/master/skins/)

    During a build that has opted to use starter resources, all of the files found in the `resources` subdirectory of the pack are merged with the app's resources.

    If there's a conflict on a file by file basis, app resources win out over starter resources and platform specific resources win out over common resources for their respective target builds.
  </details>

  **To override an individual resource**, simply create a file with the same name in the same location relative to the resources subdirectory within the pack, but instead within one of the app's resource directories.  It's best illustrated by example.
 
  _(e.g. to replace `<starter_root>/resources/foo.txt` for all platforms, simply make `<project_root>/<app_module>/src/commonMain/resources/foo.txt`)_
</details>
