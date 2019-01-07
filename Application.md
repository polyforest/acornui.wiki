The Acorn UI [Application](https://acornui.com/docs/com.acornui.core/-application-base/index.html) is responsible for creating all application dependencies, then starting the application/game loop.

The application can be configured via the [AppConfig](https://acornui.com/docs/com.acornui.core/-app-config/index.html).

An Acorn UI Application has the following lifecycle:

* Application Bootstrap
  * Loop
    * Poll Events
    * Time Driver
      * Tick loop
        * Update Time Driver subscribers
    * Update
    * Render
* Application Disposal

The Update step invokes `update()` on the Stage. The Render step invokes `render()` on the Stage. `update()` and `render()` will be called every [`frameTime`](https://acornui.com/docs/com.acornui.core/-app-config/index.html) ms, but may be less depending on performance. Update and render are _only_ called if a window render has been requested, or if [`Window.continuousRendering`](https://acornui.com/docs/com.acornui.core.graphic/-window/index.html) is true.

## Time Driver
The time driver is invoked every frame, which may be variable, but subscribers to the time driver (animations, particle effects, etc) operate on a "tick" system. This allows animations, game engines, physics simulations, etc to have a fixed tick rate and operate independently of frames.\
Each child added to the time driver will be updated on every tick.  There may be multiple (or less than one) ticks per frame- it's based off a time accumulator. Your frame time may be every 1s / 50, but your tick time may be 1s / 200, meaning you will on average have 4 ticks per frame, and each tick will always have a `tickTime` of 0.005s (1 / 200). 

> The application's loop may suspend on certain platforms if the window is not active. On platforms such as the browser, this is unavoidable.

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

