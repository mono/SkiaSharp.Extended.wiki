**SKPathInterpolation** can be used to create interpolated paths. This is awesome when creating animated shapes or transitions between two paths.

![Path Interpolation](https://github.com/mono/SkiaSharp.Extended/blob/main/images/PathInterpolation.gif)

The code is also very simple, just create a `SKPathInterpolation` instance and then ask for each step:

```csharp
var interpolation = new SKPathInterpolation(startPath, endPath);

var halfWayPath = interpolation.Interpolate(0.5f);
var almostTherePath = interpolation.Interpolate(0.9f);
```
