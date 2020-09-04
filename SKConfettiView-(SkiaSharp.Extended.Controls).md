
## SKConfettiView

```csharp
public class SKConfettiView : Xamarin.Forms.TemplatedView
{
	public SKConfettiView ();

	public bool IsComplete { get; }
	public bool IsRunning { get; set; }
	public SKConfettiSystemCollection Systems { get; set; }
}
```

### Shapes

There are several simple types of "shapes" that the confetti can come in:

| Name              | Type                             | Description |
| :---------------- | :------------------------------- | :---------- |
| **Circle**        | `SKConfettiCircleShape`          | This is a simple circle shape. |
| **Square**        | `SKConfettiSquareShape`          | This is a simple square with equal length sides. |
| **Oval**          | `SKConfettiOvalShape`            | This is the stretched circle or ellipse shape. <br/><br/> This has a useful property `HeightRatio` that can be used to control the width/height ratio in the range of [0..1]. |
| **Rectangle**     | `SKConfettiRectShape`            | This is a rectangle. <br/><br/> This has a useful property `HeightRatio` that can be used to control the width/height ratio in the range of [0..1]. |

In addition to those, there is also a way to have custom paths as a shape:

| Name              | Type                             | Description |
| :---------------- | :------------------------------- | :---------- |
| **Paths**         | `SKConfettiPathShape`            | This is a generic shape that supports any `SKPath` instance |
| **Custom**        | `SKConfettiShape`                | This is the base type for shapes. <br/><br/> By deriving and overriding the `OnDraw` method. |

When making a custom shape, the instance is re-used, so all state needs to be set before drawing. The provided `SKPaint` instance is reset, so any properties set needs to be re-set.

```csharp
public class ConfettiStar : SKConfettiShape
{
	private readonly int points;

	public ConfettiStar(int points)
	{
		this.points = points;
	}

	protected override void OnDraw(SKCanvas canvas, SKPaint paint, float size)
	{
		using var star = SKGeometry.CreateRegularStarPath(size, size / 2, points);
		canvas.DrawPath(star, paint);
	}
}
```
