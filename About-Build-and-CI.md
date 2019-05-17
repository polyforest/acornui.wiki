# About Acorn UI Build and CI Support

Acorn UI build is meant to ease development and CI pipelines and get developers up and running as fast as possible.

### Uses Gradle  
> Acorn UI uses Gradle and its own Acorn UI Gradle plugins to automate tasks for development and build environments.
 
### Sane defaults out of the box  
> Acorn UI build provides sane defaults for configuration _(i.e. Default Kotlin version will be the latest compatible with Acorn UI)_.

### Common **Configurable** Conventions  
> When it comes to workflow pipelines, Acorn UI build tries to be agnostic and only implement common conventions that cover most use cases.  Automation is implemented to keep build actions discrete, one task per one action, so that existing pipelines can be altered or whole new ones can be made.

### CI/CD Server Agnostic
> Since everything is runnable from the command line, build code is encapsulated and decoupled while providing ubiquitous compatibility with existing CI/CD servers.

### Portable
> Sometimes CI is overkill or not possible because of various constraints.  Acorn UI build **does not yet** guarantee total portability, but it currently favors implementation options that acknowledge a developer might be using CI tasks from their development environment, a shared environment, or simply one that isn't easy to setup/tear down (i.e. platform agnostic solutions are favored where possible, cross-platform solutions are strived for where agnostic solutions are unavailable, and Acorn UI build favors isolating solutions that do not pollute things such as global Node installations, and it does bootstrapping of all tools used in Gradle run tasks on demand)

### Not Reproducible Builds
> Currently, Acorn UI builds do not provide out of the box configuration to make builds reproducible.  This pretty much means that some non-deterministic aspects of the build process even if it was provided all of the same inputs (i.e. non-md5checksum equivalent).

### Not Fully Cross-Platform Build Environments
> While dev environments are currently guaranteed to be compatible with Windows and macOS (*nix distros untested), Acorn UI build might try to do things like setup Node via platform specific ways (e.g. `wget`) and does not run in a container.

## Responsibility

The list here is meant to be a high-level overview to help engineers understand what they need to provide vs what they can expect from Acorn UI build.

Check out the terms table at the bottom of this section.*

Acorn UI build...
* _**does** provide_ compiling/building
* _**does** provide_ common resource merging/processing
* _**does** provide_ a way to launch and run tests
* _**allows for**_ CI/CD/automation server integration via the command line
* _**allows for**_ publishing/consuming artifacts to/from artifact repositories
* _**does not** provide_ environment/machine provisioning
* _**does not** provide_ general build environment bootstrapping, but it does bootstrap all tools used inside Gradle tasks on demand  
  _(e.g. if your automation gets the code in the right place, the build shouldn't fail because it, say, was expecting to be able to use Node for a task you requested Gradle to run)_
* _**does not** provide_ code or artifact deployment (to build machine or environments)

\* This section uses the following terms/phrases...

| Term | Meaning |
|-----|----------|
| **will** provide | Does not yet provide this, but highly likely to in the future. |
| **does** provide | Already provides this. |
| **with configuration** | Not enabled by default.  May require configuration beyond opting in to work. |
| **allows for** | Not enabled by default and not provided for by Acorn UI build, but doesn't close the door on existing Gradle plugins or wholly custom work. |

## Build Machine Requirements

Acorn UI does not handle code deployment, machine provisioning, or machine configuration in any sense.

* Gradle - **not** required due to the use of the [Gradle Wrapper](#gradle-wrapper)
* `git` - **only required** if using git to deploy code to the build machine
* OS/distro - Anything that supports the above should provide a sane environment (see Gradle and Git documentation for requirements)
