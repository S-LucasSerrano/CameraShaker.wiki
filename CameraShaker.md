
``class`` CameraShaker

Namespace: _none_

Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)

***
# Inspector
## Properties
The Camera Shaker component has the following properties in the inspector window:

| Property: | Description: |
|-|-|
| Shake Type | Does the camera shake in 3D or 2D? |
| - 3D | The shake makes the camera rotate on every axis. |
| - 2D | The shake moves the camera on the X and Y axis, and rotates it on the Z. |
| X Max Shake | Max shake displacement in the X axis. |
| Y Max Shake | Max shake displacement in the Y axis. |
| Z Max Shake | Max shake displacement in the Z axis. |
| Trauma Reduction Time | Time in seconds that takes the ``Trauma`` to drop from 1 to 0. |
| Shake Scaling Curve | Curve that defines how the amount of ``Trauma`` affects the shake. The curve must go from (0,0) to (1,1). |
| Noise Scale | Scale of the Perlin noise map used to generate pseudo-random shake. Increasing this value increases the randomness of the camera shake between each frame. |

***

# Scripting
## Public Properties

| Property | Type | Description |
|-|-|-|
| Trauma | ``float`` | ``{ get; }`` Current amount of shake. |
| Shaking | ``bool`` | ``{ get; }`` True while the object is shaking. |
| ShakeType | [``ShakeType``](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker.ShakeType) | ``{ get; set; }`` Does the camera shake in 3D or 2D? |
| MaxShake | ``Vector3`` | ``{ get; set; }`` Max shake displacement in all axles. |
| XMaxShake | ``float`` | ``{ get; set; }`` Max shake displacement in the X axis. |
| YMaxShake | ``float`` | ``{ get; set; }`` Max shake displacement in the Y axis. |
| ZMaxShake | ``float`` | ``{ get; set; }`` Max shake displacement in the Z axis. |
| TraumaReductionTime | ``float`` | ``{ get; set; }`` Time in seconds that takes the Trauma to drop from 1 to 0. |
| ScalingCurve | [``AnimationCurve``](https://docs.unity3d.com/ScriptReference/AnimationCurve.html) | ``{ get; set; }`` Curve that defines how the amount of Trauma affects the shake. |
| PerlinNoiseScale | ``float`` | ``{ get; set; }`` Scale of the perlin noise map used to generate pseudo-random shake. Increasing this value increases the randomness of the camera shake. |

## Public Methods
| Method| Description |
|-|-|
| [AddShake](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker.AddShake) | Increase the amount of camera shake. |
| [AddLimitedShake](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker.AddLimitedShake) | Increase the cam shake, but never more than a max value. |
| [SetShake](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker.SetShake) | Sets camera shake to a specific value. |
| [AddShakeByDistance](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker.AddShakeByDistance) | Shake the camera based on its distance to a point. |

***

# How it works
Internally, the component has a ``trauma`` value that defines the current amount of camera shake. It is always between 0 and 1: at 0 the camera is not shaking, at 1 the camera is been displaced at the max shaking values. And the Shake **Scaling Curve** defines how the shake amount is interpolated between 0 and 1. I found that the one that comes by default, slowly getting from 0 to 1, is the one that feels better. Try different curves and values until the shake feels good for your game!

Whenever one of the shaking functions is called, if the camera is already shaking, the ``trauma`` is simply changed. If there is no shake, a new shaking coroutine is started. This coroutine moves or rotates the camera every frame using, instead of just a random direction, the direction extracted from a perlin noise map; making each movement feel more connected to the next one, and the shake overall, more fiscal and organic. We add Time.DeltaTime to the noise coordinates each frame so the shakiness is frame-independent. If the noise map says that the camera should shake to the left now, and to right after 1 second, it's going to end up on the right when one second has passed, no matter the frames renderer within that second. More frames will only render more intermediate steps between left and right.


