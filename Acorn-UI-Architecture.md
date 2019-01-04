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

These dependencies are then provided via dependency injection to Acorn components. 

## Dependency Injection

Acorn UI uses a very simple approach to dependency injection. There is a dependency injector, which is a map of interfaces to implementations, and that injector is passed as a constructor argument to all classes that require it. 

This approach means that components do not require an "initialization phase", and all required dependencies are available during construction. 

Dependency injectors are simply maps, but with the possibility for hierarchy. That is, it is possible to create a "scope" where only part of your application receives (or overrides) a certain dependency.


