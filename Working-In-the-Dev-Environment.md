## Responsibilities

The dev environment uses Gradle for managing dependencies, post-processing source code (i.e. JS production code minification), and resource processing.

It leans on the IDE for actual compilation as it is much faster for iteration due to the IDE build system's support for partial compiling based on tracking individual changes.

Currently, JVM is recommended for rapid iteration since JS only uses Gradle for all dev environment building.

### Example Flow

![Legend](images/Build_Flow_Legend.diag.png "Legend")

<br>

![Running the JVM App](images/Running_JVM_App.diag.png "Running the JVM App")

![Running the JS App](images/Running_JS_App.diag.png "Running the JS App")

![Running App Tests](images/Running_App_Tests.diag.png "Running App Tests")

## Common Iteration Tasks

Given Gradle tasks follow their own naming conventions and the mixed environment responsibilities, run configs have been generated for all tasks to simplify developer interaction.

Run configs are pretty self explanatory and will run all intermediate tasks to accomplish the goal on the tin.  For example, `Run JVM` will build the source, gather and process resources, then launch the app.
   
Developers are encouraged to inspect them for more detailed information:

+ Run JVM
+ Run JVM Mac
+ Run JS
+ Run JS Prod

- There is no Build JVM run config - Just use the IDE's `Build Project`, though it will build both JS and JVM.
- Build App JS - Everything Run JS does, but doesn't launch the app.

+ Run All Tests - Run all tests for all platforms for all modules.
+ Run All Tests JVM - Run all tests for all JVM modules.
+ Run All Tests JS - Run all tests for all JS modules.

- Clean

**'\[CI Build\]' Annotated Run Configs** - Gradle only flows.  They are not documented here individually.
CI Build run configs allow developers to test exactly what CI will build.  This is a slower way of building and not recommended for iteration.  JS does not have one because the developer and CI environments build JS the same way.
 
**Note** - It's recommended to clean when switching between CI and non-CI building since it can cause extra long build times if the IDE and Gradle interfere with each other's caches.

## Uncommon Tasks
Uncommon tasks, if implemented, have been left to be run directly from the Gradle Tooling window (i.e. generating documentation).

_None exist so far._
