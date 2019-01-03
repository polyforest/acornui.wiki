Acorn uses quite a few conventions.  Below is a list that is still being built.  Those considering contributing should read this before submitting a pull request.

# Allocation

Acorn UI supports several different types of platforms, not all of which support elimination of short-term object memory allocation. Therefore, code within the main application loop (this includes animation, validation, and rendering), should not cause allocation. This means understanding which kotlin APIs cause allocation and which do not. 

In simpler terms - Methods within the "main loop" are invoked frequently, and if they construct new objects, on some platforms or browsers the garbage collector may cause your animations to hitch because it will be frequently doing heavy work freeing those allocations. 

To tell if you are causing allocation in your loop, use a profiler on your target platform and look at the GC %. 
Your framerate should be smooth and your GC % should be very low. 

# ![No allocation example](images/GCProfileGood.jpg "No allocation example")

> This distinction is only important within your main loop. Methods that are invoked outside of your main loop such as service calls, initialization, etc may of course construct new objects.\
On certain platforms like JRE 8, techniques such as object pooling may in fact be slower than relying on the environment to eliminate short-lived object allocation, but these performance drops are negligible compared to the weight of the GC on platforms that don't support this.  

Examples:

```kotlin
for (e in list) {
    // Causes allocation because list.iterator() constructs a new Iterator object.
}
for (i in 0..list.lastIndex) {
    // Safe, no iterator is instantiated. 
}
```

```kotlin
fun calculateBounds(): Rectangle {
    // Not OK 
    return Rectangle(1, 1, 2, 2)
}

fun calculateBounds(out: Rectangle) {
    // OK
    out.set(1, 1, 2, 2)
}
```

Acorn UI provides some List extension functions that mirror what the Kotlin extension functions do except without allocating iterators. 

```kotlin
list.forEach { ... } // Not ok, constructs an Iterator.
list.forEach2 { ... } // Ok, an Acorn UI extension without allocation. 
```

Within the Acorn UI source code you may see other techniques such as object pooling, or `Clearable` temporary objects.
 

# Data

## Mutability

Acorn UI follows strict policies around mutability. Data objects representing things such as service responses are always immutable, and data objects representing structures used within the main loop always have a read-only interface to it as indicated by an `Ro` suffix.  Such as `Rectangle` and `RectangleRo`. The `RectangleRo` interface represents the methods that can be done to `Rectangle` that do not result in a state change. 

This makes APIs more clear about what objects are safe to manipulate.

Examples:

```kotlin
class Foo {
    
    /**
     * Private/protected internal state is read-write.
     */
    private val _boundingBox = Rectangle()
    
    /**
     * Output values are read-only.
     */
    val boundingBox: RectangleRo
        get() = _boundingBox
    
    /**
     * Independent input arguments are read-only.
     */
    fun setPosition(value: Vector2Ro) {
        _boundingBox.x = value.x
        _boundingBox.y = value.x
    }    
        
    /**
     * Independent input arguments are read-only.
     */
    fun setSize(value: BoundsRo) {
        _boundingBox.width = value.width
        _boundingBox.height = value.height
    }
    
    /**
     * Dependent output arguments are read-write. 
     */
    fun calculateDirection(out: Vector2) {
        out.set(1f, 2f)
    }

}
```  

## Copy

Copying data is typically exposed in the read-only interface to data. 
The shallow `copy` method is consistent with Kotlin data classes' [generated method](https://kotlinlang.org/docs/reference/data-classes.html).

```kotlin
// Shallow copy
fun copy(): T

// Deep copy
fun clone(): T
```

# Class Syntax Structure

```kotlin
class Foo(owner: Owned) : UiComponent(owner) {

    // ... Properties
    
    init {
        // Init blocks come after properties declarations.  
    }
    
    // ... Functions
    
    companion object
}

// DSL:

fun Owned.foo(init: ComponentInit<Foo>): Foo {
    val f = Foo(this)
    f.init()
    return f
}

```
