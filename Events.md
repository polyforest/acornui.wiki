Acorn UI uses standard JS Events. There are two ways to handle events. The first is via [EventTarget.addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener). 

And the second is via the [[Signals]] syntax sugar.  Many JS events have extension methods that allow them to be observed on a component. For example to listen to the `click` Event, use the syntax:

```kotlin
+button {
  clicked.listen {
    println("Clicked from the ${it.button} button.")
  }
}
```

