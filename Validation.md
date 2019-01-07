A [ValidationGraph](https://acornui.com/docs/com.acornui.component/-validation-graph/index.html) is a conceptual graph that allows for a set of validation nodes that can have multiple dependencies and multiple dependents. 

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

This graph visually will look like:

![Validation List](images/ValidationList.png "Validation List")

Where the arrows point to a node's dependencies. \
You can see that for UI Components that if Styles is invalidated, Size Constraints will also be invalidated, and therefore Layout as well. Because of this, it is safe to refer to calculated style properties within `updateLayout()` or `updateSizeConstraints()`.

## Validate / Invalidate

To invalidate flag(s), call `invalidate(flags: Int)` with the flags you wish to invalidate. To invalidate multiple flags at once, use the `or` operator. `invalidate(ValidationFlags.LAYOUT or ValidationFlags.COLOR_TRANSFORM)`. Note that invalidating a flag will automatically invalidate flag dependents.

## Validation Properties

There is a convenient way to create a property that, when changed, will invalidate a given flag mask. 
It's by the `validationProp` delegate.\
Example:\
`var cameraOverride: CameraRo? by validationProp(null, ValidationFlags.CAMERA)`

If you have a property that is calculated in a validation method. Be sure to trigger a validate if that property is exposed externally.

Example:
```kotlin
/**
 * The actual read-only bounds of this component.
 */
override val bounds: BoundsRo
	get() {
		validate(ValidationFlags.LAYOUT)
		return _bounds
	}
```

## Adding Custom Validation

It is possible to add validation nodes that depend on multiple flags. A good example of this is if you have custom rendering that uses a list of vertices, and those vertices depend on calculations made in `updateLayout()`, as well as the component's global transformation or global color tint.
```kotlin
class Sample(owner: Owned) : UiComponentImpl(owner) {
    init {
        validation.addNode(VERTICES, dependencies = ValidationFlags.LAYOUT or ValidationFlags.STYLES or ValidationFlags.CONCATENATED_TRANSFORM or ValidationFlags.CONCATENATED_COLOR_TRANSFORM, dependents = 0, onValidate = this::updateVertices)
    }
    
    private fun updateVertices() {
       // Safe to refer to properties calculated in nodes defined as dependencies such as style properties, concatenatedTransform, concatenatedColorTint, or bounds
    }
    
    companion object {
        private const val VERTICES = 1 shl 16 // Custom flags should start at 2^16 
    }
}
```

The new validation graph looks like this:\
![Validation List With Vertices](images/ValidationListWVertices.png "Validation List With Vertices")

Using validation nodes we can also 'inject' nodes that add dependants.\
For example, let's say we have a custom layout that uses special properties that are calculated from both style properties, and externally set properties.  To do this we would create a new validation node with LAYOUT as a dependent and STYLES as a dependency. 

Example:

```kotlin

/**
 * A container with two buttons, placed horizontally with a gap that is calculated by multiplying
 * the style.gap with gapMultiplier.
 */ 
class Sample(owner: Owned) : ContainerImpl(owner) {
      
    val style = bind(SampleStyle())
    
    // Changing this property will invalidate PROPERTIES and therefore LAYOUT
    var gapMultiplier by validationProp(1f, PROPERTIES)
    
    private val b1 = addChild(button())
    private val b2 = addChild(button())
    
    // Calculated in updateProperties()
    private var calculatedGap = 1f    
    
    init {
        // When STYLE invalidates, PROPERTIES will also invalidate.
        // When LAYOUT validates, PROPERTIES will validate first.
        validation.addNode(PROPERTIES, dependencies = ValidationFlags.STYLES, dependents = ValidationFlags.LAYOUT, onValidate = this::updateProperties)
    }
       
    private fun updateProperties() {
       // Pretend this is expensive to calculate:
       calculatedGap = gapMultiplier * style.gap
    }
    
    override fun updateLayout(explicitWidth: Float?, explicitHeight: Float?, out: Bounds) {
       // Safe to use calculatedGap because LAYOUT depends on PROPERTIES. Positions b2 horizontally after b1 plus calculatedGap.
       b2.moveTo(x = b1.width + calculatedGap, y = 0f)
       // Sets the size of this component to include the area of both b1 and b2.
       out.set(b2.right, maxOf(b1.height, b2.height))
    }
    
    companion object {
        private const val PROPERTIES = 1 shl 16 // Custom flags should start at 2^16 
    }
}

class SampleStyle : StyleBase() {
	override val type: StyleType<SampleStyle> = Companion

	/**
	 * The gap between button 1 and button 2
	 */
	var gap by prop(2f)

	companion object : StyleType<SampleStyle>
}
```

The new validation graph looks like this:\
![Validation List With Properties](images/ValidationListWProperties.png "Validation List With Properties")

> Acorn UI reserves the first 16 validation flags for internal use (as enumerated by [`ValidationFlags`](https://acornui.com/docs/com.acornui.component/-validation-flags/index.html)). Custom components should use only the last 16 flags, starting at `1 shl 16`.

## Display Graph

Validation on the Display Graph is a single-pass system. In the Application/Game loop, `update()` is called on every [[active|UI-Components#lifecycle]] component on the Stage in a breadth-first manner. This will validate all invalid flags every frame.

A validation step, such as LAYOUT, may require LAYOUT on children to be valid, which effectively makes that specific step of the validation pass depth-first, not breadth-first. 

```kotlin
override fun updateLayout(explicitWidth: Float?, explicitHeight: Float?, out: Bounds) {
   childA.setSize(explicitWidth, explicitHeight) // Invalidates LAYOUT on childA
   out.set(childA.bounds) // Requesting bounds will validate LAYOUT on childA (thus making the returned value up-to-date).
}
```

