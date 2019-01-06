[Signals](https://acornui.com/docs/com.acornui.signal/index.html) are one of the ways Acorn UI accomplishes an [observer pattern](https://en.wikipedia.org/wiki/Observer_pattern).  

Signals in Acorn UI are based off the [Signals and Slots](https://en.wikipedia.org/wiki/Signals_and_slots) paradigm from Qt. A Signal has a list of callback handlers, and those handlers are invoked with the type-checked arguments provided in the signal's `dispatch()`.

> See [[Acorn UI Observer Patterns|Observer Patterns]]
