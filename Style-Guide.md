Acorn uses quite a few conventions.  Below is a list that is still being built.  Those considering contributing should scan this before submitting a pull request:

### Copy
```
fun copy()  // Shallow copy
fun deepCopy() // Deep copy
```

### Init Blocks
```
class Foo {
// ...Properties
// ...Functions

init {
// Typically init blocks come after properties declarations.  Acorn is shifting to putting it here.
}

// ...Companion Object
}
```

This still contains tips that belong on a cheatsheet and will be split out to its own separate page when it grows.