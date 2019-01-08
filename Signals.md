[Signals](https://acornui.com/docs/com.acornui.signal/index.html) are one of the ways Acorn UI accomplishes an [[Observer Pattern|Observer Patterns]].  

Signals in Acorn UI are based off the [Signals and Slots](https://en.wikipedia.org/wiki/Signals_and_slots) paradigm from Qt. A Signal has a list of callback handlers, and those handlers are invoked with the type-checked arguments provided in the signal's `dispatch()`.

A simple example of a Signal representing a change event on an object.

```kotlin

class Sample : Disposable {

    private val _changed = Signal2<Int, Int>()
    val changed = _changed.asRo()

    var value by observable(0) {
        prop, old, new ->
        _changed.dispatch(old, new)
    }
    
    override fun dispose() {
        _changed.dispose()
    }
}

fun main() {
    val s = Sample()
    s.changed.add {
        old, new ->
        println("Changed from: $old to $new")
    }
    s.value = 3 // prints "Changed from: 0 to 3"
}

// It is also possible to remove handlers.

fun main2() {
    val s = Sample()
    s.changed.add(::changedCallback)
    s.changed.addOnce(::changedCallback2) // 
    s.value = 3 // prints "Changed from: 0 to 3" "Another changed handler" 
    s.changed.remove(::changedCallback)
    s.value = 4 // no print
}

private fun changedCallback(old: Int, new: Int) {
    println("Changed from: $old to $new")
}

private fun changedCallback2(old: Int, new: Int) {
    println("Another changed handler")
}

```

## Concurrency Rules

* A Signal may not be dispatched while it's currently dispatching.
* A Signal may remove a handler from a handler (including itself).
* A Signal may add another handler from a handler.
* Handlers added from a handler will be invoked on that same dispatch.
* Handlers removed from a handler will not be invoked on that same dispatch (if they weren't already).

## Tips

* Signals are typically named in past tense after the verb they represent. With the exception of a Signal representing an opportunity to cancel an action.

Example:

```kotlin

class Sample(owner: Owned) : OwnedImpl(owner) {

    private val cancel = Cancel()
    private val _changing = own(Signal3<Int, Int, Cancel>())
    val changing = _changing.asRo()

    private val _changed = own(Signal2<Int, Int>())
    val changed = _changed.asRo()

    private var _value = 0
    var value: Int
        get() = _value
        set(value) {
            val old = _value
            _changing.dispatch(old, value, cancel.reset())
            if (!cancel.canceled) {
                _value = value
                _changed.dispatch(old, value)
            }
        }
}
```
  
* It is a good practice to dispose a Signal when the containing class is disposed.
* Any `Disposable` object can be auto-disposed if the class implements Owned by using the `own()` method.
```kotlin
class Sample(owner: Owned) : OwnedImpl(owner) {

    // Auto-disposes _changed when Sample is disposed.
    private val _changed = own(Signal2<Int, Int>())
    val changed = _changed.asRo()
    
}
```