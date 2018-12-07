# Performance critical context
Unity methods like `Update`, `LaterUpdate`, `FixedUpdate`, etc are called each frame, so these methods can affect performance of your game.

Rider will highlight these methods and each method which is reachable from them via line markers on gutter (you can disable it in Unity plugin settings, also you can change color for highlighting in our common settings). Together these methods make up the `performance critical context`. Highlightings will help you to understand that you should be careful when writing code and try not to invoke costly methods inside `performance critical context`. 


# Costly methods

Rider will highlight well-known costly methods in performance critical context:
1. `AddComponent<MonoBehaviour>` [invocation](https://github.com/JetBrains/resharper-unity/wiki/Avoid-using-AddComponent-with-MonoBehaviour-as-type-parameter-in-performance-critical-code)
2. [Invocation](https://github.com/JetBrains/resharper-unity/wiki/Avoid-usage-of-Find-methods-in-performance-critical-context) of `Find` methods
3. [Invocation](https://github.com/JetBrains/resharper-unity/wiki/Avoid-usage-of-GetComponent-methods-in-performance-critical-context) of `GetComponent` methods
4. [String based method invocation](https://github.com/JetBrains/resharper-unity/wiki/Avoid-using-string-based-Method-Invocation)
5. [`Camera.Main`](https://github.com/JetBrains/resharper-unity/wiki/Camera.main-is-inefficient-in-frequently-called-methods) usage
6. [Null comparisons](https://github.com/JetBrains/resharper-unity/wiki/Avoid-null-comparisons-against-UnityEngine.Object-subclasses) against `UnityEngine.Object` subclasses

Also, Rider will highlight method as costly if any costly invocation is reachable from the method.