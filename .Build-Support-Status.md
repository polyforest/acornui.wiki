Good news!  Gradle migration has passed the internal dogfooding phase at Poly Forest.

Gradle migration will roll out iteratively so that first-line users of Acorn UI can have strong agency in how build support shapes up.

For general context on the Gradle migration at any given time, check out the following sections:

- [Current Status](#current-status) is what it says.  If there's a massive evolution in Acorn UI build, 
- [The Future](#the-future) highlights direction the migration will take in the future, but it isn't written in stone.

## Current Status

#### Goals
- Confirm existing build logic while addressing critical client feedback and concerns.
- Build and prioritize a backlog to get non-critical needs met as migration progresses (and beyond).

#### Status

- Suitable for development iteration.
- May be missing nice-to-haves.

#### Features

- Removes CI dependency on the IDE to build.

#### Limitations

- Still requires users to have a local clone of Acorn UI
- Still requires ACORNUI_HOME path variable in the IDE

#### Implementation Context

In its initial rollout, Acorn UI Gradle support is implemented in what are called pre-compiled script plugins in order to allow for rapid iteration on feedback.  This means there are a few plugins where as in the future there ought to be less:

- app-root - only used for the root build script
- app - only used for the actual acorn app entry point module
- app-basic - use this for adding regular modules
- builder - used for the module that helps with some building of Acorn UI (temporary)

## The Future
All of these are subject to change per demands.

Prep Acorn UI build process to be used easily in many projects
- All dependencies on a local Acorn UI repo removed
- Easier way to add a new module (module file template)
- Easier way to start new projects with Intellij (project template)
- Configure plugin(s) via the DSL

## Get Started!
Developers should head over to the [[getting started guide for Gradle migration|Gradle-Migration-Getting-Started]] to setup a new development environment, or migrating an existing one.

Build engineers will probably want to skip to the [[Streamlined CI Reference|Streamlined-CI-Reference]]. It provides a
quick reference for critical information when integrating CI into an Acorn UI app project.
