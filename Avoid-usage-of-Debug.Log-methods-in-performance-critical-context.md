Calls to the various different [`Debug.Log`](https://docs.unity3d.com/ScriptReference/Debug.Log.html), [`Debug.LogFormat`](https://docs.unity3d.com/ScriptReference/Debug.LogFormat.html), [`Debug.LogError`](https://docs.unity3d.com/ScriptReference/Debug.LogError.html), etc. methods can be very expensive and should be avoided inside a [_performance critical context_](https://github.com/JetBrains/resharper-unity/wiki/Performance-critical-context-and-costly-methods).

Logging can be disabled by setting the [`ILogger.logEnabled`](https://docs.unity3d.com/ScriptReference/ILogger-logEnabled.html) property of the [`unityLogger`](https://docs.unity3d.com/ScriptReference/Debug-unityLogger.html) default instance to `false`:

```
Debug.unityLogger.logEnabled = false;
```

or filtered by setting the [`ILogger.filterLogType`](https://docs.unity3d.com/ScriptReference/ILogger-filterLogType.html) property:

```
Debug.unityLogger.filterLogType = LogType.Warning;
```

Note that any calculations performed while evaluating the arguments to the log method, such as string concatenation, or boxing of parameters to `object` in calls to `Debug.LogFormat`, will still happen, even if the log itself is disabled or filtered.

Calls to `Debug.Log` methods are not disabled in release builds, and will still execute when the player is running on a device. It is possible to selectively log only inside a debug build by checking the [`Debug.isDebugBuild`](https://docs.unity3d.com/ScriptReference/Debug-isDebugBuild.html) property:

```
if (Debug.isDebugBuild) {
  Debug.Log("This is a debug build");
}
```

Another alternative is to create a facade class that uses the [`[Conditional("…")]` attribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.conditionalattribute) to tell the compiler to remove calls in production builds. See [the answers to this post on Unity's Answers forums](https://answers.unity.com/questions/126315/debuglog-in-build.html) for more details, [especially this answer](http://answers.unity.com/answers/1008283/view.html), which describes the use of the `[Conditional]` attribute.

This inspection will add a performance indicator to all calls to the family of `Debug.Log` methods inside a performance critical context. It will also mark the _calling_ method as expensive, and any usages of the calling method will also receive a performance indicator highlight.

This inspection was first added in Rider/ReSharper 2018.3