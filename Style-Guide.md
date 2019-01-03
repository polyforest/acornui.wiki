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

Within the Acorn UI source code you may see other techniques such as object pooling, or Clearable temporary objects.
 

# Data

Acorn UI follows strict policies around data mutability.  

### Copy
```kotlin
fun copy(): T  // Shallow copy
fun clone(): T // Deep copy
```

### Init Blocks
```kotlin
class Foo {
    // ...Properties
    // ...Functions
    
    init {
        // Init blocks come after properties declarations.  
    }
    
    // ...Companion Object
}
```
