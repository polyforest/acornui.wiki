The Acorn UI [Application](https://acornui.com/docs/com.acornui.core/-application-base/index.html) is responsible for creating all application dependencies, then starting the application/game loop.

The application can be configured via the [AppConfig](https://acornui.com/docs/com.acornui.core/-app-config/index.html).

An Acorn UI Application has the following lifecycle:

* Application Bootstrap
  * Loop
    * Poll Events
    * Time Driver
    * Update Tick
    * Render
* Application Disposal

The Update Tick step invokes `update()` on the Stage. The Render step invokes `render()` on the Stage. `render()` will be called at most [AppConfig#frameRate](https://acornui.com/docs/com.acornui.core/-app-config/index.html) times per second, but may be less depending on performance. `update()`, however, will always try to match the frame rate. This may mean that it will be called multiple times per tick. This is important in order to keep animation speeds independent of frame rate. 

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

To add or override a platform-specific dependency, you can extend the Application and override or add a boot task.  

Example:
```kotlin
fun main(args: Array<String>) {
	object : LwjglApplication() {
		override val interactivityTask by BootTask {
			// Your own interactivity manager.
			set(InteractivityManager, MyInteractivityManager(get(MouseInput), get(KeyInput), get(FocusManager)))
		}

		private val yourAddedTask by BootTask {
			set(MyDependency, MyDependencyImpl(get(InteractivityManager)))
		}
	}.start(config) {
		stage.addElement(Main(this))
	}
}
```

To add a dependency that isn't platform specific, there's an easier way -- creating a new scope. 
Scopes are hierarchical, so it's easy to create a scope that contains all the dependencies of its owner. 

```kotlin
class Main(owner: Owned) : StackLayoutContainer(owner) {
    
    init {
        createScope(MyDependency to MyDependencyImpl) {
            +yourComponent() // YourComponent will have access to MyDependency via inject(MyDependency)
        }
    }
}
```

