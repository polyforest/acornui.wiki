Acorn UI has four typical ways it uses the [Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern):

* [[Signals]] - A Signal can be on any object, and represents a list of callbacks to invoke when the Signal is dispatched.
* [[Events]] - An [InteractionEvent](https://acornui.com/docs/com.acornui.core.input/-interaction-event/index.html) object is tied to the display graph, it has a bubble phase and a capture phase.
* [[Commands]] - A Command is like a Global Event, and is often reversible for undo history.
* Callback - A single method reference to invoke when something happens.