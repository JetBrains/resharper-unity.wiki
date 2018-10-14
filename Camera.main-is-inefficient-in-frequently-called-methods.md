This inspection will add a warning if the `Camera.main` property is accessed in a frequently called method, such as `Update`, `FixedUpdate` or `LateUpdate`. The `Camera.main` property returns the first camera that is tagged with `"MainCamera"`. Internally, it does this by calling `FindGameObjectsWithTag`, and doesn't cache the result, so accessing this property frequently will have an impact in performance. Consider caching the camera in a field, and setting value in `Start` or `Awake`.

See the [documentation for `Camera.main`](https://docs.unity3d.com/ScriptReference/Camera-main.html) and also th support document ["Camera.main is slow"](https://support.unity3d.com/hc/en-us/articles/115000227183-Camera-main-is-slow).

This inspection was first added in Rider/ReSharper 2018.2.