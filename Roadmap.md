# Roadmap



# Stability of Different Components

Acorn UI borrows the same conventions as [Kotlin](https://kotlinlang.org/docs/reference/evolution/components-stability.html) for indicating the different levels of stability. 

*   **Moving fast (MF)**: no compatibility should be expected between even incremental releases, any functionality can be added, removed or changed without warning.

*   **Additions in Incremental Releases (AIR)**: things can be added in an incremental release, removals and changes of behavior should be avoided and announced in a previous incremental release if necessary.

*   **Stable Incremental Releases (SIR)**: incremental releases are fully compatible, only optimizations and bug fixes happen. Any changes can be made in a feature release.

*   **Fully Stable (FS)**: incremental releases are fully compatible, only optimizations and bug fixes happen. Feature releases are backwards compatible.

***

While Acorn UI is in pre-alpha state, everything is considered to be in the _moving fast_ state.  As we move toward a release and fill out documentation and examples, we will start to mark features and classes with these tags, based on how much exposure they have had to production applications.

## 2019 Q1-Q2

The first half of 2019 we are focusing on usability. This includes documentation, build scaffolding, examples, a new project setup tool, and formalizing the Acorn UI codebase.

## 2019 Q3-Q4

The second half of 2019 we will be focusing on expanding our supported platforms such as native mobile and WebASM. 