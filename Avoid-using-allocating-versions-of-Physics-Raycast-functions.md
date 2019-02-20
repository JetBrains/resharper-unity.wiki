The [ray casting](https://en.wikipedia.org/wiki/Ray_casting) and [collision detection](https://en.wikipedia.org/wiki/Collision_detection) methods in the [`Physics`](https://docs.unity3d.com/ScriptReference/Physics.html) and [`Physics2D`](https://docs.unity3d.com/ScriptReference/Physics2D.html) objects that return arrays will allocate the array on each call, which can affect performance, especially if called frequently. Unity 5.3 introduced non-allocating versions of these methods that allow passing in a pre-allocated array to collect the results.

This inspection will add a warning to the allocating versions of these methods and provide an <kbd>Alt</kbd>+<kbd>Enter</kbd> Quick Fix to rewrite the call to the non-allocating version, leaving the text caret in a location to reference an existing array.

The relevant methods on the `Physics` class are:

* [`Physics.BoxCastAll`](https://docs.unity3d.com/ScriptReference/Physics.BoxCastAll.html) &rarr; [`Physics.BoxCastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.BoxCastNonAlloc.html)
* [`Physics.CapsuleCastAll`](https://docs.unity3d.com/ScriptReference/Physics.CapsuleCastAll.html) &rarr; [`Physics.CapsuleCastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.CapsuleCastNonAlloc.html)
* [`Physics.RaycastAll`](https://docs.unity3d.com/ScriptReference/Physics.RaycastAll.html) &rarr; [`Physics.RaycastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.RaycastNonAlloc.html)
* [`Physics.SphereCastAll`](https://docs.unity3d.com/ScriptReference/Physics.SphereCastAll.html) &rarr; [`Physics.SphereCastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.SphereCastNonAlloc.html)
* [`Physics.OverlapBox`](https://docs.unity3d.com/ScriptReference/Physics.OverlapBox.html) &rarr; [`Physics.OverlapBoxNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.OverlapBoxNonAlloc.html)
* [`Physics.OverlapCapsule`](https://docs.unity3d.com/ScriptReference/Physics.OverlapCapsule.html) &rarr; [`Physics.OverlapCapsureNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.OverlapCapsureNonAlloc.html)
* [`Physics.OverlapSphere`](https://docs.unity3d.com/ScriptReference/Physics.OverlapSphere.html) &rarr; [`Physics.OverlapSphereNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.OverlapSphereNonAlloc.html)

and for `Physics2D`:

* [`Physics2D.BoxCastAll`](https://docs.unity3d.com/ScriptReference/Physics2D.BoxCastAll.html) &rarr; [`Physics2D.BoxCastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.BoxCastNonAlloc.html)
* [`Physics2D.CapsuleCastAll`](https://docs.unity3d.com/ScriptReference/Physics2D.CapsuleCastAll.html) &rarr; [`Physics2D.CapsuleCastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.CapsuleCastNonAlloc.html)
* [`Physics2D.CircleCastAll`](https://docs.unity3d.com/ScriptReference/Physics2D.CircleCastAll.html) &rarr; [`Physics2D.CircleCastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.CircleCastNonAlloc.html)
* [`Physics2D.LinecastAll`](https://docs.unity3d.com/ScriptReference/Physics2D.LinecastAll.html) &rarr; [`Physics2D.CapsuleCastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.CapsuleCastNonAlloc.html)
* [`Physics2D.RaycastAll`](https://docs.unity3d.com/ScriptReference/Physics2D.RaycastAll.html) &rarr; [`Physics2D.RaycastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.RaycastNonAlloc.html)
* [`Physics2D.GetRayIntersectionAll`](https://docs.unity3d.com/ScriptReference/Physics2D.GetRayIntersectionAll.html) &rarr; [`Physics2D.GetRayIntersectionNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.GetRayIntersectionNonAlloc.html)
* [`Physics2D.OverlapAreaAll`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapAreaAll.html) &rarr; [`Physics2D.OverlapAreaNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapAreaNonAlloc.html)
* [`Physics2D.OverlapBoxAll`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapBoxAll.html) &rarr; [`Physics2D.OverlapBoxNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapBoxNonAlloc.html)
* [`Physics2D.OverlapCapsuleAll`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCapsuleAll.html) &rarr; [`Physics2D.OverlapCapsuleNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCapsuleNonAlloc.html)
* [`Physics2D.OverlapCircleAll`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircleAll.html) &rarr; [`Physics2D.OverlapCircleNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircleNonAlloc.html)
* [`Physics2D.OverlapPointAll`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapPointAll.html) &rarr; [`Physics2D.OverlapPointNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapPointNonAlloc.html)

Note that the size of the array determines the maximum number of results collected by these non-allocating methods. The methods do not resize the array, and do not notify if more results would have been returned. It is up to you to choose an appropriate size for this array, either by determining the maximum possible number of results, or by choosing a limit after which further results are no longer useful. If it is important to process all possible hits, the allocating version should be used as the only available option, but it is important to be aware of the performance overhead of repeated allocations. It is possible to [suppress this warning using code comments](https://www.jetbrains.com/help/rider/Code_Analysis__Configuring_Warnings.html#suppress), or by [changing the severity of the highlight](https://www.jetbrains.com/help/rider/Code_Analysis__Configuring_Warnings.html#change_severity). (See [here](https://www.jetbrains.com/help/resharper/Code_Analysis__Configuring_Warnings.html#suppress) and [here](https://www.jetbrains.com/help/resharper/Code_Analysis__Configuring_Warnings.html#change_severity) for the equivalent ReSharper documentation)

For more details, see this [Unity document on best practices for performance](https://docs.unity3d.com/Manual/BestPracticeUnderstandingPerformanceInUnity7.html).

This inspection was first added in Rider/ReSharper 2018.3
