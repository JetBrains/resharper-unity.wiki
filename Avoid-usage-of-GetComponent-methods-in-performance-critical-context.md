`GetComponent` methods allocates memory, so usages of these methods inside [`performance critical context`](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods) will lead to regular per frame allocations which will affect performance. Also, some of these methods has expensive CPU runtime cost.

* [`GetComponent`](https://docs.unity3d.com/ScriptReference/GameObject.GetComponent.html)
* [`GetComponentInChildren`](https://docs.unity3d.com/ScriptReference/Component.GetComponentInChildren.html)
* [`GetComponentInParent`](https://docs.unity3d.com/ScriptReference/Component.GetComponentInParent.html)
* [`GetComponents`](https://docs.unity3d.com/ScriptReference/GameObject.GetComponents.html)
* [`GetComponentsInChildren`](https://docs.unity3d.com/ScriptReference/Component.GetComponentsInChildren.html)
* [`GetComponentsInParent`](https://docs.unity3d.com/ScriptReference/GameObject.GetComponentsInParent.html)

Call in `Start` and cache results when possible or use direct reference. Alternatively some of these functions like `GameObject.GetComponentsInChildren` allows for users to provide a list to store results in, this allows for reuse to remove per frame allocations. 

Each usage in `performance critical context` will be highlighted. Context actions for caching result in `Start` or `Awake` are available in <kbd>Alt</kbd>+<kbd>Enter</kbd> 

### History:
* This inspection was first added in Rider/ReSharper 2018.3