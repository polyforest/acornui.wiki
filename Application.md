The Acorn UI [Application](https://acornui.com/docs/com.acornui.core/-application-base/index.html) is responsible for creating all application dependencies, then starting the application/game loop.

An Acorn UI Application has the following lifecycle:

* Application Bootstrap
  * Loop
    * Poll Events
    * Time Driver
    * Update Tick
    * Render
* Application Disposal

## Bootstrap
The bootstrap is responsible for creating the Application's system dependencies. 
An incomplete list includes:

* Configuration Settings
* The Window
* OpenGL Abstraction
* Vertex Batching
* The Stage component
* Pop-up Manager
* Focus Manager
* Cursor Manager
* Time Driver
* Keyboard Input
* Mouse Input
* REST Services
* Asset Management
* I18N
* Bitmap Fonts

These dependencies are then provided via [[Dependency Injection]] to Acorn components. 



