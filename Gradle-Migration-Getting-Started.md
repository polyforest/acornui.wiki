_**Note**: This guide is explicitly for developers who are going to be or are working on an **existing** project that has migrated to Gradle._

# Starting Out

There are two possible starting points:

- [Fresh Environment](#setting-up-a-fresh-environment) - If you are new to the project or are able to work off fresh clones of Acorn UI and the target app project's repo.  This is the cleanest experience.
- [Pre-Existing Environment](#migrating-a-pre-existing-environment) - People who work on the project or have local repos for Acorn UI or the target app project (partial or complete dev environment setups) who **cannot** simply start fresh with new clones.

**Reading Tip!** This document makes extensive use of hiding detail via collapsed sections and inner-document links, so it is best viewed on Github where collapsing functionality works and the user can simply go 'back' in their browser to get to the previous sections after completing a more detailed step that has been broken out.

An example of how collapsible sections are rendered has been included below.
 
 <details><summary><i><b>Context For Context</b></i></summary>
 
Context is provided as a convenience since official documentation on a given topic is either unpublished, difficult to understand, and/or difficult to find.
 </details>

## Setting Up a Fresh Environment

1. Complete [Development Environment Setup](Getting-Started#Development-Environment-Setup) to prep a local Acorn UI repo
    
    1. In step 4...  
    <**DO NOT**> install and configure the Kotlin SDK  
    <**DO**> install and configure the JDK the project uses
    2. In step 6...  
    <**DO**> skip this step entirely as Gradle will be fetching dependencies
    
2. Setup the target app project

    1. Clone the app's repo
    2. [Make sure the project is configured correctly](Getting-Started.md#configure-project-structure)  
       <**DO NOT**> install and configure the Kotlin SDK
    3. If applicable, configure the app project to [use starter resources](#using-starter-resources)
    4. [Link the IDE project to Gradle](#import-gradle-project)

3.  See [Supplemental Reading](#supplemental-reading) for next steps such as material on running various targets
    
## Migrating a Pre-Existing Environment

Before proceeding, the user must have setup a local clone of Acorn UI and the App via [non-Gradle instructions](Getting-Started.md).

### Pre-Existing Acorn UI Project

<!-- TODO | Link to the branch -->
1. Checkout the `polyforest/acornui/dogfood-gradle` branch
2. With the IDE closed, delete the following:  
   -`acornui/.idea/modules.xml`  
   -`acornui/.idea/modules` directory
<!-- TODO | Remove after snapshot captured -->
> Please zip up a copy of the `.idea` directory as I believe there might be more things that need clearing out
2. Open the project in the IDE  
   _(Note that there will be IDE errors present until this process is finished)_
3. [Link the Gradle project](#import-gradle-project)
<!-- TODO | Remove after snapshot captured -->
> Please restart the IDE and zip up another copy of the `.idea` directory.  Again, this will help me identify any stragglers, though after Gradle import+IDE do their thing as they might handle some of the cruft present in the before snapshot
4. [Publish Acorn UI modules locally](#publish-acorn-ui-locally)

### Pre-Existing App Project

1. Follow the directions for migrating a [pre-existing Acorn UI project](#pre-existing-acorn-ui-project)

    - For all steps, target the App project instead.  
    _(e.g. In step 1, checkout the app's `dogfood-gradle` branch)_
    
2. If applicable, configure the app project to [use starter resources](#using-starter-resources)

3. Next Steps?  See [Supplemental Reading](#supplemental-reading) to get familiar with performing common tasks such as running the app

# Supplemental Reading

- [Working in the Development Environment](Working-In-the-Dev-Environment.md) - How do I do basic things like run the JVM app?  What is responsible for what in the build process when I do run the app?
- [Streamlined CI Reference](Streamlined-CI-Reference.md) - Provides a quick reference for critical information when integrating CI into an Acorn UI app project.

---
---

# Miscellaneous Reference

### Import Gradle Project

<details><summary><i><b>Context</b></i></summary>

In order for users to be able to use Gradle with an IDE project, the IDE must import and link the Gradle project.  When a Gradle project is imported, the IDE populates various settings, Project Structure, etc by evaluating and gleaning information from the Gradle project.

It also makes the Gradle Tool Window available _(see [Refreshing Gradle Provided Data](#refreshing-gradle-provided-data) for a screenshot)_.  When a user runs a task from this window directly, Gradle will always be the runner, regardless of the [build action delegation setting](#configuring-gradle-runner-settings).
  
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

### Refreshing Gradle Provided Data

<details><summary><i><b>Context</b></i></summary>

Each time a piece of Gradle project provided data changes, the IDE will need to import those changes for them to have any effect on the IDE.  For IDE projects that are already linked to a Gradle project, this process is usually called refresh or sync.
</details>

**To sync Gradle changes to the IDE:**

Open the Gradle Tool Window to the right and click the refresh button pictured below.

![GradleRefreshIDE](images/GradleRefreshIDE.png "Gradle Refresh")

<details><summary><i><b>Note!</b></i></summary>

_Many actions cause Gradle project refresh/sync to run automatically and most developers won't need to do this manually in the course of normal iteration._

_**However**, if a developer alters build code or they add a new module, they should refresh the Gradle project so the IDE can be aware of new dependencies or other things that can affect the IDE's JVM compilation.  JS would be unaffected as Gradle handles JS compilation_
</details>

### Refresh Dependencies Manually

<details><summary><i><b>Context</b></i></summary>

Usually all that is necessary is to [sync the Gradle project](#refreshing-gradle-provided-data), but sometimes code shows up red in the editor after certain actions and a sync will not cut it.

On some projects, syncing the entire project can be costly because the entire build must be evaluated by Gradle and the IDE instead of just the dependencies.
</details>

**To refresh dependencies manually, just select `Refresh dependencies` from the the right-click drop-down menu off of the root node in the Gradle Tool Window:**

![GradleRefreshDependenciesManually](images/GradleRefreshDependenciesManually.png "Manually Refresh Dependencies")

### Refresh Dependencies Automatically

It's always convenient to opt into the IDE auto-loading dependencies.  This setting can only be set when the IDE detects a dependency change and places a small ribbon style pop-up in the top of the current editor tab.

<!-- TODO | Get screenshot of dependency refresh auto-load and review language of surrounding material for accuracy  -->
<!-- TODO | Show how to set this globally for future Gradle projects? -->
    screenshot coming!

### Configuring Gradle Runner Settings
To support IDE building, ensure that building is not being delegated to Gradle in the IDE `Settings`/`Preferences` for the current project.

![GradleRunnerSettings](images/GradleRunnerSettings.png "Gradle Runner IDE Settings") 

### Publish Acorn UI Locally
Since the IDE treats Acorn UI dependencies as external in app projects, those dependencies' artifacts must be published somewhere.

Given Acorn UI isn't yet publishing its artifacts to an artifact repository, developers are required to publish them to their local Maven repository.  This is trivial with Gradle.

**To publish Acorn UI locally, run the `publishToMavenLocal` task found in the `publishing` group from the Gradle Tool Window**  
_(to run, double-click the task located at `acornui > acornui > Tasks > publishing > publishToMavenLocal`)_

### Using Starter Resources
Starter resources are available to get started with an Acorn UI app project quickly.  Colloquially, these are referred to as packs, but they are simply a directory that contain a resources directory and, optionally, tools for working with those resources.  They are opt-in.

Currently, `basic` is the only available starter resource pack.

Acorn UI build will not install tools into app projects automatically.  To install, it's recommended to copy/paste the tool from the resource pack to a destination in your project relative to resource directories that override starter assets with custom assets.

_(e.g. `basic/BasicAssets.fla` which is a sibling to `basic/resources` would usually be copied to `<app-root>/<app-module>/src/commonMain` as this will make it a sibling of `<app-root>/<app-module>/crc/commonMain/resources`)_

### Configure An App Project To Use Basic Starter Resources
Given starter resource packs are simply stored in Acorn UI's VCS repo currently, Gradle needs to know where the local Acorn UI git repository is.

We will only need to set the required property once for the entire machine since we'll use global Gradle properties.

1. Put `ACORNUI_HOME=<full path to acornui project>` in global Gradle properties  
   _(Global gradle properties are stored in `GRADLE_USER_HOME`, which defaults to `<HOME_DIRECTORY>/.gradle` when unset)_
   
    1. Windows => `%USERPROFILE%/.gradle/gradle.properties`
    2. *nix => `~/.gradle/gradle.properties`  
    <**DO**> Create the `gradle.properties` file if it doesn't exist already  
    <**DO NOT**> Use platform symbolic path variables in `ACORNUI_HOME` such as `%USERPROFILE%` or `~`
    
2. Ensure `USE_BASIC_ASSETS=true` appears in the app project's properties `<APP_PROJECT>/gradle.properties`

3. [Refresh the Gradle project](#refreshing-gradle-provided-data)  
   _([Refreshing dependencies](#refresh-dependencies-manually) may be required)_  

### Overriding a Starter Resource

<details><summary><i><b>Context</b></i></summary>

Resource packs are nothing more than directories.

For reference, check out all of the available starter resource packs [here](https://github.com/polyforest/acornui/tree/master/skins/)

During a build that has opted to use starter resources, all of the files found in the `resources` subdirectory of the pack are merged with the app's resources.

If there's a conflict on a file by file basis, app resources win out over starter resources and platform specific resources win out over common resources for their respective target builds.
</details>

**To override an individual resource**, simply create a file with the same name in the same location relative to the resources subdirectory within the pack, but instead within one of the app's resource directories.  It's best illustrated by example.
 
_(e.g. to replace `<starter_root>/resources/foo.txt` for all platforms, simply make `<project_root>/<app_module>/src/commonMain/resources/foo.txt`)_
