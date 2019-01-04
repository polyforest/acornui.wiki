Acorn UI has a robust suite of [[Components]] out of the box, but more importantly, it's easy to build your own. 

# UiComponent

[UiComponent](https://acornui.com/docs/com.acornui.component/-ui-component/index.html) is the base class for all display components. Starting with a root [Stage](https://acornui.com/docs/com.acornui.component/-stage/index.html), there is a [display hierarchy](#display-hierarchy) that is responsible for all [[user interaction|Interactivity Manager]] and rendering. 

A UiComponent has the following pieces:
* [Lifecycle](#lifecycle)
* [[Validation]]
* [[Interactivity|Interactivity Manager]]
* [[Styling]]

## Lifecycle

The UiComponent [Lifecycle](https://acornui.com/docs/com.acornui.core/-lifecycle/index.html) describes whether the component has been [disposed](https://acornui.com/docs/com.acornui.core/-disposable/index.html), and whether or not the component is on the Stage.

When a [Container](#container) is added to the Stage, that container and all its descendants will become activated. 



## Display Hierarchy

### Container

### Element Container