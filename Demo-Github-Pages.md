#### _(where `_` is the name of your demo)..._
---

### Enable live demo hosting on gh-pages
1. Add `deployJs` function to `Build_Demo.kts`:
```kotlin
object _DemoJs : JsModule(File("Shell/js"), name = "_DemoJs") {

	private val docsDir = rel("../../docs")

	init {
		//minimize = false
		moduleDependencies = arrayListOf(_DemoCore, AcornUtils, AcornUiCore, AcornUiJsBackend)
	}

	override fun deployJs() {
		super.deployJs()
		docsDir.clean()
		distWww.copyRecursively(docsDir)
	}
}
```
2. Run the `Deploy JS` configuration.
3. Commit changes.
4. Enable gh-pages in the Github Pages section of `https://github.com/PolyForest/_Demo/settings` (use `/docs` option).
5. Set your custom url via Custom Domain sub-section (contact nick@polyforest.com for a custom sub-domain at acornui.com).  
   _after gh-pages is enabled, github will make an auto-commit to the remote repo for an auto-generated CNAME_
6. Wait for the magic of DNS to update and enjoy!

### Find the custom url of a live demo
1. Go to `https://github.com/PolyForest/_Demo/blob/master/docs/CNAME` for the demo repo.