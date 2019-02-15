Unity provides a number of methods to find other game objects, components and transforms. These are usually found by name, or tag or type, and the lookup cost can be very high. These methods should be avoided inside a [_performance critical context_](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods):

* [`Transform.Find`](https://docs.unity3d.com/ScriptReference/Transform.Find.html)
* [`GameObject.Find`](https://docs.unity3d.com/ScriptReference/GameObject.Find.html)
* [`GameObject.FindGameObjectWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html)
* [`GameObject.FindGameObjectsWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectWithTag.html)
* [`GameObject.FindWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html)
* [`Object.FindObjectOfType`](https://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html)
* [`Object.FindObjectsOfType`](https://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html)
* [`Object.FindObjectsOfTypeIncludingAssets`](https://docs.unity3d.com/ScriptReference/Object.FindObjectsOfTypeIncludingAssets.html)
* [`Resources.FindObjectsOfTypeAll`](https://docs.unity3d.com/ScriptReference/Resources.FindObjectsOfTypeAll.html)

This inspection will add a performance indicator highlight to each method call, when made inside a performance critical context. It will also mark the _calling_ method as expensive, and any usages of the calling method will also receive a performance indicator highlight. 

The inspection also adds <kbd>Alt</kbd>+<kbd>Enter</kbd> context actions to move the find method call to `Start` or `Awake`, introducing a field to cache the return value. Please be aware that this can change the semantics of your code, as the object will be found at a different time, and will not be updated as your game progresses.

Care should also be taken to avoid a null check followed by a find, as this can result in searching every frame for something that does not exist.

This inspection was first added in Rider/ReSharper 2018.3