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

The Update Tick step invokes `update()` on the Stage. The Render step invokes `render()` on the Stage. `update()` and `render()` will be called every [`stepTime`](https://acornui.com/docs/com.acornui.core/-app-config/index.html) ms, but may be less depending on performance. Update and render are _only_ called if a window render has been requested, or if [`Window.continuousRendering`](https://acornui.com/docs/com.acornui.core.graphic/-window/index.html) is true.

The time driver, however, will always try to catch up to the frame rate if performance is causing less than perfect frame times. This means that it may be called multiple times per tick. This is important in order to keep animations smooth and independent of validation and render frame rate. For example if each frame takes 10% longer to execute, the time driver will accumulate time until it requires an extra update call.

> The time driver is always invoked with the [`AppConfig.stepTime`](https://acornui.com/docs/com.acornui.core/-app-config/index.html). 

By default the time driver will not try to catch up to the framerate if it is behind by more than 10 frames.

> The application's tick may suspend on certain platforms if the window is not active.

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

To add a dependency that isn't platform specific, there's an easier way. See [[creating a new scope|Dependency Injection#creating-a-new-scope]]. 

