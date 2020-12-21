Acorn UI uses standard JS Events. There are two ways to handle events. The first is via [EventTarget.addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener). 

And the second is via the [[Signals]] syntax sugar.  Many JS events have extension methods that allow them to be observed on a component. For example to listen to the `click` Event, use the syntax:

```kotlin
import com.acornui.input.clicked

+button {
  clicked.listen {
    println("Clicked from the ${it.button} button.")
  }
}
```

Event signals have the benefits of:

* Being strongly typed.
* Can be used in binding expressions.  (E.g. `bind(dataChanged or input) { ... }`)
* `listen` returns a handle for unsubscribing.
* Can be part of an API.

The EventSignal options by default is to use the bubble phase, and to be a [passive listener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#Parameters). To add an active listener, pass EventOptions like so:

```kotlin
import com.acornui.input.clicked

+button {
  clicked.listen(EventOptions(isPassive = false)) {
    println("Clicked from an active listener.")
  }
}
```

