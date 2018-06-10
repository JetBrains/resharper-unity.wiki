If a field has both `[SerializeField]` and `[NonSerialized]` attributes, the `[NonSeralized]` attribute takes precedence and Unity will ignore the `[SerializeField]` attribute.

This inspection will highlight the `[SerializeField]` attribute as redundant if both attributes are specified. Starting in Rider/ReSharper 2018.2, this inspection will also mark the `[SerializeField]` attribute if it is applied to a field that isn't serialised, such as a field in a non-Unity derived class, or if the field is `static` or `readonly`.

This inspection also provides an <kbd>Alt</kbd>+<kbd>Enter</kbd> quick fix to remove the redundant attribute.

See also the [Unity documentation on `SerializeField`](https://docs.unity3d.com/ScriptReference/SerializeField.html).