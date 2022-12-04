# [CameraShaker](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker).AddShakeByDistance
``Method``
Shake the camera based on the distance to a point.
| Overload | Description |
|-|-|
| [AddShakeByDistance(Vector3, float, float, float, float, AnimationCurve)]() | Using a curve to define the amount of shake over distance. |

---

## AddShakeByDistance(Vector3, float, float, float, float, AnimationCurve)
Shake the camera based on the distance to a point.
- Using a curve to define the amount of shake over distance.

````c#
public void AddShakeByDistance(Vector3 origin, float minDistance, float maxDistance, float minMagnitude, float maxMagnitude, AnimationCurve distanceToShakeMappingCurve);
````

### Parameters
| Parameter | Type | Description |
|-|-|-|
| origin | ``Vector3`` | The shake is added based on the distance between the camera and this point. |
| minDistance | ``float`` | If ``origin`` is under this distance, ``minMagnitude`` is added. |
| maxDistance | ``float`` | If ``origin`` is over this distance, ``maxMagnrtude`` is added. |
| minMagnitude | ``float`` | Magnitude added when ``origin`` is under ``minDistance``. |
| maxMagnitude | ``float`` | Magnitude added when ``origin`` is over ``maxDistance``. |
| distanceToShakeMappingCurve | ``AnimationCurve`` | The amount of shake to be added. Must be between 0 and 1. |