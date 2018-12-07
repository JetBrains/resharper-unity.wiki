Invocation of [`SendMessage`](https://docs.unity3d.com/ScriptReference/GameObject.SendMessage.html), [`SendMessageUpwards`](https://docs.unity3d.com/ScriptReference/GameObject.SendMessageUpwards.html), [`BroadcastMessage`](https://docs.unity3d.com/ScriptReference/GameObject.BroadcastMessage.html), [`Invoke`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Invoke.html) or [`InvokeRepeating`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.InvokeRepeating.html)  leads to harder to maintain code as well as in some cases unnecessary performance overhead in [`performance critical context`](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods)

Each usage in `performance critical context` will be highlighted. Context actions for move invocation to `Start` or `Awake` are available in <kbd>Alt</kbd>+<kbd>Enter</kbd>

### History:
* This inspection was first added in Rider/ReSharper 2018.3 