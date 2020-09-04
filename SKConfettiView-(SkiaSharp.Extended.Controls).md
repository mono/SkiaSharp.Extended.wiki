**Contents**

 - [SKConfettiView](skconfettiview)
 - [System](system)
 - [Emitter](emitter)
 - [Shapes](shapes)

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

## System

Every confetti view consists up one or more systems (`SKConfettiSystem`). Each system is a container for an emitter (`SKConfettiEmitter`) along with many properties on how the system runs.

| Property | Type | Description |
| :------- | :--- | :---------- |
| **Emitter** | `SKConfettiEmitter` | An emitter controls how the confetti particles are generated and at what rate for how long. |
| **EmitterBounds** | `SKConfettiEmitterBounds` | The emitter bounds controls where in the view the particles appear. This can be from a side (left, right, top, bottom), a point or a rectangular region. |
| **Gravity** | `Point` | The gravity is a acceleration vector that indicates the direction and strength of the gravity in the system. |
| **Colors** | `SKConfettiColorCollection` | A collection of `Color` instances that determine the available colors for the confetti. |
| **Physics** | `SKConfettiPhysicsCollection` | A collection of `SKConfettiPhysics` instances that determine the "base" mass and size of each confetti particle. |
| **Shapes** | `SKConfettiShapeCollection` | A collection of `SKConfettiShape` instances that determine what each confetti particle looks like. |
| **StartAngle** | `double` | The angle (in degrees) to form the start of the emission region. |
| **EndAngle** | `double` | The angle (in degrees) to form the end of the emission region. |
| **MinimumInitialVelocity** | `double` | The minimum initial velocity of the confetti particles. |
| **MaximumInitialVelocity** | `double` | The maximum initial velocity of the confetti particles. |
| **MinimumRotationVelocity** | `double` | The  |
| **** | `` |  |
| **** | `` |  |
| **** | `` |  |
| **** | `` |  |
| **** | `` |  |
| **** | `` |  |
| **** | `` |  |
| **** | `` |  |
| **** | `` |  |

## Emitter

## Shapes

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
