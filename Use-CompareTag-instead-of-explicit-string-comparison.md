The [`tag` property](https://docs.unity3d.com/ScriptReference/GameObject-tag.html) returns a string value that can be used to identify one or more game objects (see the [documentation for more details on tags](https://docs.unity3d.com/Manual/Tags.html)). However, this property causes an allocation each time it is accessed, as the string is copied from the Unity native object into a managed C# string.

This inspection will highlight an explicit string comparison to `tag`, such as:

```cs
if (gameObject.tag == "Tank")
```

It also provides an <kbd>Alt</kbd>+<kbd>Enter</kbd> quick fix to convert this comparison into a call to `CompareTag(string)`, which is a native Unity engine method call and so avoids the memory allocation:

```cs
if (gameObject.CompareTag("Tank"))
```

However, it should be noted that `CompareTag` has an important difference in behaviour - at runtime, it will check that the tag exists, and will report an error in the Unity console if it does not. This is not a change in Unity policy - tags should exist before being used - but simple string equality does not allow a check to occur.

For more details, see the section on `CompareTag` in [Optimizing Garbage Collection in Unity Games](https://unity3d.com/learn/tutorials/topics/performance-optimization/optimizing-garbage-collection-unity-games) from Unity, and [this answer on Unity's forums](https://answers.unity.com/questions/200820/is-comparetag-better-than-gameobjecttag-performanc.html).