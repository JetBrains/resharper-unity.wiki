Invocation of `AddComponent` with MonoBehaviour as type parameter is costly, especially in [`performance critical context`](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods) due to the following reasons: 
1. Finding the script in the cache by name or generating the cache object
2. Allocating the required Monobehaviour memory
3. Messaging and updating components
4. Running awake code for new script.

This inspection will highlight invocation of `AddComponent ` method in `performance critical context` with an <kbd>Alt</kbd>+<kbd>Enter</kbd> context action to move the invocation inside `Awake` or `Start` method and introduce private field which will store result of invocation inside class. This field will be substituted instead of each usages of `AddComponent` result

### History:
* This inspection was first added in Rider/ReSharper 2018.3