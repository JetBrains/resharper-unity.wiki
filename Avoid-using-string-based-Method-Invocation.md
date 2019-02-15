Certain Unity APIs take a string value that is the name of a method to invoke. This can be very inefficient, and it is recommended to avoid these methods inside a [performance critical context](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods). For example, [`MonoBehaviour.Invoke`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Invoke.html) works very much like reflection, having to look up the method by name on the current behaviour. The [`SendMessage`](https://docs.unity3d.com/ScriptReference/Component.SendMessage.html) functions are even more expensive, looking for the named method on each `MonoBehaviour` attached to the game object.

Each usage inside a _performance critical context_ will be highlighted. Context actions that move the invocation to `Start` or `Awake` are available in <kbd>Alt</kbd>+<kbd>Enter</kbd>, although be careful, as this does change the semantics of your code - the named method is invoked at a different time. Other ways to improve performance may require more general rewriting to avoid these methods.

The methods highlighted include:

* [`MonoBehaviour.Invoke`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Invoke.html)
* [`MonoBehaviour.InvokeRepeating`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.InvokeRepeating.html)
* [`MonoBehaviour.CancelInvoke`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.CancelInvoke.html)
* [`MonoBehaviour.IsInvoking`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.IsInvoking.html)
* [`GameObject.SendMessage`](https://docs.unity3d.com/ScriptReference/GameObject.SendMessage.html) + [`Component.SendMessage`](https://docs.unity3d.com/ScriptReference/Component.SendMessage.html)
* [`GameObject.SendMessageUpwards`](https://docs.unity3d.com/ScriptReference/GameObject.SendMessageUpwards.html) + [`Component.SendMessageUpwards`](https://docs.unity3d.com/ScriptReference/Component.SendMessageUpwards.html)
* [`GameObject.BroadcastMessage`](https://docs.unity3d.com/ScriptReference/GameObject.BroadcastMessage.html) + [`Component.BroadcastMessage`](https://docs.unity3d.com/ScriptReference/Component.BroadcastMessage.html)

This inspection was first added in Rider/ReSharper 2018.3 as part of the performance critical context