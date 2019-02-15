This inspection will add higlighing if the `Camera.main` property is accessed in a [`performance critical context`](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods). The `Camera.main` property returns the first camera that is tagged with `"MainCamera"`. Internally, it does this by calling `FindGameObjectsWithTag`, and doesn't cache the result, so accessing this property frequently will have an impact in performance. Consider caching the camera in a field, and setting value in `Start` or `Awake`.

This inpection also provide context actions via <kbd>Alt</kbd>+<kbd>Enter</kbd> to cache the result in `Awake` or `Start` method.

See the [documentation for `Camera.main`](https://docs.unity3d.com/ScriptReference/Camera-main.html) and also th support document ["Camera.main is slow"](https://support.unity3d.com/hc/en-us/articles/115000227183-Camera-main-is-slow).

### History:
* This inspection was converted into a performance indicator in Rider/ReSharper 2018.3 (as part of [`performance critical context`](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods))
* This inspection was first added in Rider/ReSharper 2018.2