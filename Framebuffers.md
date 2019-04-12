```kotlin
val fB = own(framebuffer(200, 100))
fB.drawTo {
    clearAndReset(Color.BLACK)
    glState.setTexture(glState.whitePixel)
    glState.blendMode(BlendMode.NORMAL, false)
    glState.setCamera(fB.camera())
    glState.batch.rect(1f, 1f, 199f, 99f, colorTint = Color.RED)
    glState.batch.rect(200f - 21f, 1f, 20f, 10f, colorTint = Color.GREEN)
    glState.batch.rect(200f - 21f, 100f - 11f, 20f, 10f, colorTint = Color.BLUE)
}
+drawableC(fB.sprite())
```