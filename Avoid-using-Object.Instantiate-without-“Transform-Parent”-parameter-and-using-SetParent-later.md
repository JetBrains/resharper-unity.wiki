Invocation of [`Object.Instantiate`](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html) is ineffective when `parent` parameter is not passes and set later via [`Transform.SetParent`](https://docs.unity3d.com/ScriptReference/Transform.SetParent.html) or update `parent` property of `Transform` component.

Using method overload with parent parameter avoids creating a new transform hierarchy and then moving it and instead quickly inserts it into the existing transform hierarchy.

This inspection will mark the [`Object.Instantiate`](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html) invocation when it is called without `parent` parameter and parent is set later via [`Transform.SetParent`](https://docs.unity3d.com/ScriptReference/Transform.SetParent.html) or update `parent` property of `Transform` component. It will also add <kbd>Alt</kbd>+<kbd>Enter</kbd> quick fix, which will pass parent into invocation and remove [`Transform.SetParent`](https://docs.unity3d.com/ScriptReference/Transform.SetParent.html) invocation or parent modification for `Transform` component

