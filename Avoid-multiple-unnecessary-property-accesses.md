Accessing properties of `Unity` components results in unnecessary native to managed indirection and method call overhead. Cache result on first access, manipulate and apply once for saving performance.

This inspection will highlight repetitive property access and provide quick fix (<kbd>Alt</kbd>+<kbd>Enter</kbd>) which will cache result on first access into local variable, replace all usage of first access and apply result for property.

### History:
* This inspection was first added in Rider/ReSharper 2018.3