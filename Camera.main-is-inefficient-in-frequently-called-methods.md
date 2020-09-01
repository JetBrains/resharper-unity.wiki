The [`Camera.main`](https://docs.unity3d.com/ScriptReference/Camera-main.html) property returns the first camera that is tagged with `"MainCamera"`. For Unity versions earlier to 2019.4.9, this is implemented by calling [`FindGameObjectsWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html). The result is not cached, so accessing this property frequently can have an impact on performance. Consider caching the camera in a field, and setting the value in `Start` or `Awake`.

Since [Unity 2019.4.9](https://unity3d.com/unity/whats-new/2019.4.9), `Camera.main` is now much faster. Internally, Unity maintains a cache of `GameObject` instances that have the `"MainCamera"` tag, and `Camera.main` will return the first enabled object in this cache. While this is much faster, it is now [similar to calling `GetComponent`](https://github.com/JetBrains/resharper-unity/wiki/Avoid-usage-of-GetComponent-methods-in-performance-critical-context) (including the transition to native code), and is still advisable to cache the value.

This inspection will add a performance indicator highlight to the `Camera.main` property when it is accessed in a [_performance critical context_](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods). The inpection also provide context actions via <kbd>Alt</kbd>+<kbd>Enter</kbd> to cache the result in `Awake` or `Start` method.

See the [documentation for `Camera.main`](https://docs.unity3d.com/ScriptReference/Camera-main.html) and also the support document ["Camera.main is slow"](https://support.unity3d.com/hc/en-us/articles/115000227183-Camera-main-is-slow). The [release notes to Unity 2019.4.9](https://unity3d.com/unity/whats-new/2019.4.9) simply state: "Camera.main is much faster to query".

### History:
* This inspection was converted into a performance indicator in Rider/ReSharper 2018.3
* This inspection was first added in Rider/ReSharper 2018.2