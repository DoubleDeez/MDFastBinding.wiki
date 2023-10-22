### NOTE: As of 5.4 this is enabled by default

It's currently possible to display diffs of binding graphs in the blueprint diff tool for bindings on User Widgets.

![UnrealEditor_CizxMdPi4l](https://user-images.githubusercontent.com/1893819/224164917-09d17ef3-c47b-4893-8d69-1ac4259a0e58.png)

This requires that you make a small engine change with the contents of [this pull request](https://github.com/EpicGames/UnrealEngine/pull/10229)
and then you'll also to add the following line to your `[Project].build.cs`:
```cpp
PublicDefinitions.Add("WITH_FASTBINDING_DIFFS=1");
```