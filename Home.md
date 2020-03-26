
## Code Inspections

Unity support ships with several inspections designed to help you find issues with your code before you run it. The following pages provide more details about why Rider or ReSharper is showing a particular inspection.

Note that these pages can be navigated to from the <kbd>Alt</kbd>+<kbd>Enter</kbd> menu, under the "Inspection: …" sub menu, there will be a menu item "Why is Rider suggesting this?" or "Why is ReSharper suggesting this?". Selecting this item will navigate to the appropriate page in the list below.

<img src="https://raw.githubusercontent.com/JetBrains/resharper-unity/cbc85088bb5cf3065f92c87e68ced2b7335c3cd1/docs/why_is_rider_suggesting_this.png" width="735" alt="Showing the 'Why is Rider suggesting this?' menu item">


| Inspection                                                                                          | Default severity      | First introduced |
|-----------------------------------------------------------------------------------------------------|-----------------------|------------------|
| [Accessing multidimensional arrays is inefficient. Use a jagged or one-dimensional array instead](https://github.com/JetBrains/resharper-unity/wiki/Accessing-multidimensional-arrays-is-inefficient) | Performance indicator | 2020.1            |
| [Alternative non-allocating method available](https://github.com/JetBrains/resharper-unity/wiki/Avoid-using-allocating-versions-of-Physics-Raycast-functions) | Warning               | 2018.3           |
| [[Attribute is redundant when applied to this declaration type]]                                    | Dead code             |                  |
| ['base.OnGUI()' will print "No GUI Implemented" in the Unity inspector](https://github.com/JetBrains/resharper-unity/wiki/base.OnGUI()-will-print-%22no-GUI-implemented%22-in-the-Unity-inspector) | Warning               | 2018.3           |
| [[Camera.main is inefficient in frequently called methods]]                                         | Performance indicator | 2018.2           |
| [Expensive method invocation](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods)            | Performance indicator | 2018.3           |
| [Expensive null comparison](https://github.com/JetBrains/resharper-unity/wiki/Avoid-null-comparisons-against-UnityEngine.Object-subclasses) | Performance indicator | 2018.3           |
| [[MonoBehaviors must be instantiated with GameObject.AddComponent instead of new]]                  | Warning               |                  |
| [[Order of multiplication operations is inefficient]]                                               | Performance indicator | 2019.2           |
| [Possible mis-application of 'FormerlySerializedAs' attribute to multiple fields](https://github.com/JetBrains/resharper-unity/wiki/Possible-mis-application-of-FormerlySerializedAs-attribute-to-multiple-fields) | Warning          | 2018.2           |
| [[Possible unintended bypass of lifetime check of underlying Unity engine object]]                  | Warning               |                  |
| [Redundant 'FormerlySerializedAs' attribute](https://github.com/JetBrains/resharper-unity/wiki/Redundant-FormerlySerializedAs-attribute) | Dead code        | 2018.2           |
| [Redundant 'HideInInspector' attribute](https://github.com/JetBrains/resharper-unity/wiki/Redundant-HideInInspector-attribute)           | Dead code        | 2018.2           |
| [Redundant 'InitializeOnLoad' attribute](https://github.com/JetBrains/resharper-unity/wiki/Redundant-InitializeOnLoad-attribute)         | Dead code        |                  |
| [Redundant 'SerializeField' attribute](https://github.com/JetBrains/resharper-unity/wiki/Redundant-SerializeField-attribute)             | Dead code        |                  |
| [[Redundant Unity event function]]                                                                  | Dead code             |                  |
| [Repeated property access of built in component is inefficient](https://github.com/JetBrains/resharper-unity/wiki/Avoid-multiple-unnecessary-property-accesses) | Warning          | 2018.3           |
| [[ScriptableObjects must be instantiated with ScriptableObject.CreateInstance instead of new]]      | Warning               |                  |
| [Setting 'parent' property immediately after object instantiation is inefficient](https://github.com/JetBrains/resharper-unity/wiki/Avoid-using-Object.Instantiate-without-“Transform-Parent”-parameter-and-using-SetParent-later) | Warning          | 2018.3           |
| [String based type lookup is inefficient, use generic overload](https://github.com/JetBrains/resharper-unity/wiki/Prefer-using-generic-method-overload-instead-of-string)                                                          | Warning          | 2018.3           |
| [String based property lookup is inefficient](https://github.com/JetBrains/resharper-unity/wiki/Avoid-using-string-based-names-for-setting-and-getting-properties-on-Animators,-Shaders-and-Materials)                             | Warning          | 2018.3           |
| [[Use CompareTag instead of explicit string comparison]]                                            | Warning               |                  |

See also details on [performance indicators and the performance critical context](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods).
