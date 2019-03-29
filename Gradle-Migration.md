# Gradle Migration
Good news!  Gradle migration has passed the internal dogfooding phase at Poly Forest.

Gradle migration will roll out iteratively so that first-line users of Acorn UI can have strong agency in how build support shapes up.

For general context on the Gradle migration at any given time, check out the following sections:

- [Current Status](#current-status) is what it says.  If there's a massive evolution in Gradle Migration, come here to always get some bearings.
- [The Future](#the-future) highlights direction the migration will take in the future, but it isn't written in stone.

## Current Status

##### Goals
- Confirm existing build logic while addressing critical client feedback and concerns.
- Build and prioritize a backlog to get non-critical needs met as migration progresses (and beyond).

##### Status

- Suitable for development iteration.
- May be missing nice-to-haves.
- Opinionated customization is not recommended.*  
*See [Implementation Context](#implementation-context) for details.

##### Features

- Removes CI dependency on the IDE to build.

##### Limitations

- Still requires users to have a local clone of Acorn UI
- Still requires ACORNUI_HOME path variable in the IDE

##### Implementation Context

In its initial rollout, Acorn UI Gradle support is implemented solely via the Gradle DSL (Kotlin DSL) in order to allow for rapid iteration on feedback.

Using the DSL for features that will be standard for all Acorn UI app projects is not scalable past a single project.*  Because of this, highly opinionated customization is not recommended, though it is possible.  Check out the risks below for **tightly coupled** opinionated customization:

- Slow down development of an Acorn UI Gradle Plugin
- Slow down app migration to that plugin
- Increase bugs for **both** plugin development and app plugin migration

*Past Gradle integration attempts used modular DSL techniques to make DSL code more maintainable, but these actually ended up creating unacceptable performance losses and brittleness when integrating with the IDE.

## The Future
All of these are subject to change per demands.

Prep Acorn UI build process to be used easily in many projects
- Acorn UI Gradle plugin will replace all of the Acorn UI framework-owned build logic (easy application & customization)
- All dependencies on a local Acorn UI repo removed
- Simplified, updated IDE module file templates designed to work with the new plugin
- Intellij project template to kickstart new Acorn UI app projects

## Get Started!
Developers should head over to the [getting started guide for Gradle migration](Gradle-Migration-Getting-Started.md) to setup a new development environment, or migrating an existing one.

Build engineers will probably want to skip to the [Streamlined CI Reference](Streamlined-CI-Reference.md).  It provides a quick reference for critical information when integrating CI into an Acorn UI app project.
