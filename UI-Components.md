[UiComponent](https://acornui.com/docs/com.acornui.component/-ui-component/index.html) is the base class for all display components. Starting with a root [Stage](https://acornui.com/docs/com.acornui.component/-stage/index.html), there is a [display hierarchy](#display-hierarchy) that is responsible for all [[user interaction|Interactivity Manager]] and rendering. 

A UiComponent has the following major pieces:
* [Lifecycle](#lifecycle)
* [Validation](#validation)
* [[Interactivity|Interactivity Manager]]
* [[Styling]]

## Lifecycle

The UiComponent [Lifecycle](https://acornui.com/docs/com.acornui.core/-lifecycle/index.html) describes whether the component has been [disposed](https://acornui.com/docs/com.acornui.core/-disposable/index.html), and whether or not the component is on the Stage.

When a component is added to the Stage, that component and all of its display descendants will become activated. 
When a component is disposed, all of its display children will be removed, but only the components it was responsible for constructing will be disposed.\
@see [Owner](Dependency-Injection#owner)

## Validation

Validation is described more thoroughly in the [[Validation]] section, but in the context of [UiComponentImpl](https://acornui.com/docs/com.acornui.component/-ui-component-impl/index.html), there is a tree of validation nodes, and when those nodes become invalidated, their corresponding protected `updateXXX()` methods will be invoked on the next validation.

## Display Hierarchy

With the [Stage](https://acornui.com/docs/com.acornui.component/-stage/index.html) dependency as the root, there is a tree of UiComponents that make up the display hierarchy. 
This display hierarchy is responsible for the order of [[validation|Validation]], [[tab focus|Focus Manager]], [[interaction|Interactivity Manager]], [[rendering|Rendering]], and more.

Tree relationships in Acorn UI are typically represented using a [Parent](https://acornui.com/docs/com.acornui.core/-parent/index.html) and [Child](https://acornui.com/docs/com.acornui.core/-child-ro/index.html) relationship. Through extension functions we can easily traverse hierarchies in a level-order (breadth-first) or pre-order (depth-first) fashion. 

In the Display Hierarchy, [Container](https://acornui.com/docs/com.acornui.component/-container.html) is the [Parent](https://acornui.com/docs/com.acornui.core/-parent/index.html), and [UiComponent](https://acornui.com/docs/com.acornui.component/-ui-component/index.html) is the [Child](https://acornui.com/docs/com.acornui.core/-child-ro/index.html). 

Within the [[application loop|Application]], `update()` is called on the Stage, which in turn calls `update()` on its display children. `update()` typically has one purpose: to [[validate|Validation]] the component.

### Container

Containers may have UiComponent children. Sub-classes of [ContainerImpl](https://acornui.com/docs/com.acornui.component/-container-impl/index.html) are able to add children via the protected method `addChild()`. This is protected so that components must be explicit about their APIs and how externally provided components should be accepted.

Example:

```kotlin

class MyContainer(owner: Owned) : ContainerImpl(owner) {

    /**
     * A new Button component is created, then added as a child of this container, 
     * then assigned to the button property.
     */
    private val button = addChild(button())

}
```

In this example, the button is not exposed as part of MyContainer's API except as a read-only child. It is merely part of the display hierarchy and used internally by MyContainer.
It is also important to note that `ContainerImpl` is a low-level component and does not by default handle layout, which means in this example MyContainer has a default size of \[0f, 0f] and therefore will not be interactive. See [[Layout]] for custom layout examples. 

### Element Container

An [ElementContainerImpl](https://acornui.com/docs/com.acornui.component/-element-container-impl/index.html) is a [ContainerImpl](https://acornui.com/docs/com.acornui.component/-container-impl/index.html) that also publically accepts external components to be added. External elements by default are added to the display hierarchy via `addChild()`, but this behavior is implementation specific and may be overriden. 

Elements are added via the public `addElement()` method, or via the convenience `unaryPlus` method `+`. 

Example:

```kotlin
vGroup {
    // A button is added as an element to the new VerticalLayoutContainer (vGroup).
    // It is up to that element container how or if the button is then added to 
    // the display hierarchy.
    +button()

    // The same thing:
    addElement(button())
}
```

