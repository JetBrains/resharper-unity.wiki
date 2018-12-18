Using the string for the component type variants in methods like [GetComponent](https://docs.unity3d.com/ScriptReference/GameObject.GetComponent.html) results in additional overhead that should not be incurred when possible. Also using string literal as type name is unsafe, because target class can be renamed, removed or typo could occurred inside string literal.

Rider provides auto-completion for string literal, also supports refactoring and navigation from string literal.

This inspection will highlight using string literal inside [GetComponent](https://docs.unity3d.com/ScriptReference/GameObject.GetComponent.html), [AddComponent](https://docs.unity3d.com/ScriptReference/GameObject.AddComponent.html) and [CreateInstance](https://docs.unity3d.com/ScriptReference/ScriptableObject.CreateInstance.html) and provide quick fix (<kbd>Alt</kbd>+<kbd>Enter</kbd>) to convert string literal to type parameter.

### History:
* This inspection was first added in Rider/ReSharper 2018.3
