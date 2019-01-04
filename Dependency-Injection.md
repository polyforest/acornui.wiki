## Dependency Injection

Acorn UI uses a very simple approach to dependency injection. There is a dependency injector, which is a map of interfaces to implementations, and that injector is passed as a constructor argument to all classes that require it. 

This approach means that components do not require an "initialization phase", and all required dependencies are available during construction. 

Dependency injectors are simply maps, but with the possibility for hierarchy. That is, it is possible to create a "scope" where only part of your application receives (or overrides) a certain dependency.

This map is in the form of   `DKey<T>` to `T`.  
For example:

```kotlin
interface Foo {
   
   val bar: Int

   companion object : DKey<Foo> 
}

class FooImpl {

   override val bar = 3
}

class FooConsumer(override val injector: Injector) : Scoped {

    private val foo = inject(Foo)

    init {
        println(foo.bar)
    }
}

// An example of creating a brand new injector with one provided dependency.
fun injectorExample() {
    FooConsumer(InjectorImpl(listOf(Foo to FooImpl())))
}

```

### Lazy Dependencies

A dependency key may provide a factory that will instantiate the dependency upon request. 

```kotlin
interface Foo {
   
    val bar: Int

    companion object : DKey<Foo> {
        override fun factory(injector: Injector): Foo? = FooImpl()
    }
}
```

### Owner