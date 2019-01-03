# Troubleshooting Gradle
## Gradle JVM Option is incorrect
When importing a gradle project, if you get this error, it means the project's JDK was not setup before importing the project.

1.  Click `OK` to clear the error.
2.  Click `Cancel` to cancel the Gradle Import.
3.  Follow directions in [Download & Install OpenJDK](#download-&-install-openjdk).
4.  Restart Intellij.
5.  Follow directions in [Import Gradle Project](#import-gradle-project).

## Loads of `Problems` in Project Structure
While this will not affect your build, this can be annoying and is usually due to not having a Kotlin SDK setup before importing a Gradle project.  Below is the quickest way to make your IDE happy.

1.  Follow directions in [Install Kotlin SDK](#install-kotlin-sdk).
2.  Restart Intellij.

The other issues there might be are from Intellij wanting the user to configure the modules that the IDE could not resolve correctly when importing/syncing the composite build.  These will not cause any functional issues, but if they do, please submit a ticket.

## Unable to get Gradle home directory
Sometimes, when opening a build.gradle.kts file, "Unable to get Gradle home directory" error is given at the top of the file momentarily, even if the project was never configured using a local installed gradle distribution.

1.  Close all project files in Intellij.
2.  `File > Invalidate Caches / Restart`