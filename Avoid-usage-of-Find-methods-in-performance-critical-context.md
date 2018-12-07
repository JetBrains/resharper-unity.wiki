`Find` methods has very expensive CPU runtime cost, so avoid using these methods inside [`performance critical context`](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods):

* [`Find`](https://docs.unity3d.com/ScriptReference/GameObject.Find.html)
* [`Transform.Find`](https://docs.unity3d.com/ScriptReference/Transform.Find.html)
* [`FindGameObjectsWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectWithTag.html)
* [`FindGameObjectWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html)
* [`FindWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html)
* [`FindObjectOfType`](https://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html)
* [`FindObjectsOfType`](https://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html)
* [`FindObjectsOfTypeAll`](https://docs.unity3d.com/ScriptReference/Resources.FindObjectsOfTypeAll.html)
* [`FindObjectsOfTypeIncludingAssets`](https://docs.unity3d.com/ScriptReference/Object.FindObjectsOfTypeIncludingAssets.html)

Each usage in `performance critical context` will be highlighted. Context actions for caching result in  `Start` or `Awake` are available in <kbd>Alt</kbd>+<kbd>Enter</kbd> 

### History:
* This inspection was first added in Rider/ReSharper 2018.3