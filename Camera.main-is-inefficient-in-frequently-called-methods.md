**_STUB: To be updated_**

`Camera.main` calls `FindGameObjectsWithTag` and doesn't cache the result. This is inefficient in frequently called methods such as `Update`. Consider caching the camera in `Start` or `Awake`.

See the [documentation for `Camera.main`](https://docs.unity3d.com/ScriptReference/Camera-main.html) and also th support document ["Camera.main is slow"](https://support.unity3d.com/hc/en-us/articles/115000227183-Camera-main-is-slow).