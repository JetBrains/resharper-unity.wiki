The various different `GetComponent` methods will return a component attached to the `GameObject`, if available. This lookup will return all components, or filter by type, and can walk the transform hierarchy. These methods can allocate memory, and have a high lookup cost, and should be avoided inside a [_performance critical context_](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods) or risk per-frame allocations and poor performance.

* [`GameObject.GetComponent`](https://docs.unity3d.com/ScriptReference/GameObject.GetComponent.html)
* [`GameObject.GetComponents`](https://docs.unity3d.com/ScriptReference/GameObject.GetComponents.html)
* [`GameObject.GetComponentsInParent`](https://docs.unity3d.com/ScriptReference/GameObject.GetComponentsInParent.html)
* [`Component.GetComponent`](https://docs.unity3d.com/ScriptReference/Component.GetComponent.html)
* [`Component.GetComponents`](https://docs.unity3d.com/ScriptReference/Component.GetComponents.html)
* [`Component.GetComponentInChildren`](https://docs.unity3d.com/ScriptReference/Component.GetComponentInChildren.html)
* [`Component.GetComponentInParent`](https://docs.unity3d.com/ScriptReference/Component.GetComponentInParent.html)
* [`Component.GetComponentsInChildren`](https://docs.unity3d.com/ScriptReference/Component.GetComponentsInChildren.html)

It is recommended to move the call to `Start` and cache the results, or to use a direct reference. Some functions such as `GameObject.GetComponentsInChildren` allow for providing a list to store results, which can remove the per-frame allocations, but the performance of lookup is still high, so only use this if lookup is unavoidable.

This inspection will add a performance indicator highlight to a method call inside a performance critical context. It will also provide <kbd>Alt</kbd>+<kbd>Enter</kbd> context actions to move the call to `Start` or `Awake` and introduce a field to hold the cached result.

This inspection was first added in Rider/ReSharper 2018.3