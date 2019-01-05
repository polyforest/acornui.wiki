A [ValidationGraph](https://acornui.com/docs/com.acornui.component/-validation-tree/index.html) is a conceptual graph that allows for a set of validation nodes that can have multiple dependencies and multiple dependents. 

For performance reasons, the graph internally uses bit flags for tracking state. This means that the ValidationGraph has a limitation of 32 nodes total. 

* When a validation flag is invalidated, any dependents are also invalidated. 
* When a validation flag is validated, any invalid dependencies will be validated first.

> If assertions are enabled, the graph will ensure that there are no circular dependencies.

At the time of this article, UiComponent has a default validation graph of the following (subject to change):

```kotlin
val r = this
validation = validationGraph {
	ValidationFlags.apply {
		addNode(STYLES, r::updateStyles)
		addNode(HIERARCHY_ASCENDING, r::updateHierarchyAscending)
		addNode(HIERARCHY_DESCENDING, r::updateHierarchyDescending)
		addNode(SIZE_CONSTRAINTS, STYLES, r::validateSizeConstraints)
		addNode(LAYOUT, SIZE_CONSTRAINTS, r::validateLayout)
		addNode(LAYOUT_ENABLED, r::updateLayoutEnabled)
		addNode(TRANSFORM, r::updateTransform)
		addNode(CONCATENATED_TRANSFORM, TRANSFORM, r::updateConcatenatedTransform)
		addNode(COLOR_TRANSFORM, r::updateColorTransform)
		addNode(CONCATENATED_COLOR_TRANSFORM, COLOR_TRANSFORM, r::updateConcatenatedColorTransform)
		addNode(INTERACTIVITY_MODE, r::updateInheritedInteractivityMode)
		addNode(CAMERA, r::updateCamera)
		addNode(VIEWPORT, r::updateViewport)
	}
}
```



> Acorn UI reserves the first 16 validation flags for internal use (as enumerated by [`ValidationFlags`](https://acornui.com/docs/com.acornui.component/-validation-flags/index.html)). Custom components should use only the last 16 flags, starting at `1 shl 16`.

