`SphereCast`, `RaycastAll`, `CapsuleCast`, `BoxCast`, `OverlapBox`, `OverlapCapsule`, `OverlapSphere` alllocates managed memory every call and this effects performance. Allocate your own results array for saving performance and using the appropriate [`NonAlloc API`](https://docs.unity3d.com/Manual/BestPracticeUnderstandingPerformanceInUnity7.html). These APIs allows for result array reuse to prevent frequent allocations.

This inspection will highlight using `alloc` versions of physics API ` and provide quick fix (<kbd>Alt</kbd>+<kbd>Enter</kbd>) which will transform using to `NonAlloc API` and create buffer for result.

### History:
* This inspection was first added in Rider/ReSharper 2018.3