# [CameraShaker](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker).AddShakeByDistance
``Method``

Shake the camera based on the distance to a point.

| Overload | Description |
|-|-|
| [AddShakeByDistance(Vector3, float, float, float, float, AnimationCurve)](#addshakebydistancevector3-float-float-float-float-animationcurve) | Using a curve to define the amount of shake over distance. |
| [AddShakeByDistance(Vector3, float, float, float, float)](#addshakebydistancevector3-float-float-float-float) | Reducing the shake linearly with the distance. |
| [AddShakeByDistance(Vector3, float, float, AnimationCurve)](#addshakebydistancevector3-float-float-animationcurve) | Adding shake between 0 and 1 and using a curve to define the amount of shake over distance. |
| [AddShakeByDistance(Vector3, float, float)](#addshakebydistancevector3-float-float) | Adding shake between 0 and 1 and Reducing the shake linearly with the distance. |
| [AddShakeByDistance(Vector3, ShakeByDistanceData)](#addshakebydistancevector3-shakebydistancedata) | Using a data struct that defines how to calculate the magnitude to add.|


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
| minMagnitude | ``float`` | Magnitude added when ``origin`` is over ``maxDistance``. |
| maxMagnitude | ``float`` | Magnitude added when ``origin`` is under ``minDistance``. |
| distanceToShakeMappingCurve| ``AnimationCurve`` | Curve that defines how much magnitude is added over distance. Is expected to go from (0,1) to (1,0). The X axis is distance (0 = minDis and 1 = maxDis.). The Y axis is magnitude (0 = minShake and 1 = maxShake). |


---
## AddShakeByDistance(Vector3, float, float, float, float)
Shake the camera based on the distance to a point.
- Reducing the shake linearly with the distance.
````c#
public void AddShakeByDistance(Vector3 origin, float minDistance, float maxDistance, float minMagnitude, float maxMagnitude);
````

### Parameters
| Parameter | Type | Description |
|-|-|-|
| origin | ``Vector3`` | The shake is added based on the distance between the camera and this point. |
| minDistance | ``float`` | If ``origin`` is under this distance, ``minMagnitude`` is added. |
| maxDistance | ``float`` | If ``origin`` is over this distance, ``maxMagnrtude`` is added. |
| minMagnitude | ``float`` | Magnitude added when ``origin`` is over ``maxDistance``. |
| maxMagnitude | ``float`` | Magnitude added when ``origin`` is under ``minDistance``. |


---
## AddShakeByDistance(Vector3, float, float, AnimationCurve)
Shake the camera based on the distance to a point.
- Adding 0 magnitude at ``maxDistance`` and 1 at ``minDistance``.
- Using a curve to define the amount of shake over distance.
````c#
public void AddShakeByDistance(Vector3 origin, float minDistance, float maxDistance, AnimationCurve distanceToShakeMappingCurve);
````

### Parameters
| Parameter | Type | Description |
|-|-|-|
| origin | ``Vector3`` | The shake is added based on the distance between the camera and this point. |
| minDistance | ``float`` | If ``origin`` is under this distance, 1 magnitude is added. |
| maxDistance | ``float`` | If ``origin`` is over this distance, 0 magnitude is added. |
| distanceToShakeMappingCurve| ``AnimationCurve`` | Curve that defines how much magnitude is added over distance. Is expected to go from (0,1) to (1,0). The X axis is distance (0 = minDis and 1 = maxDis.). The Y axis is magnitude (0 = minShake and 1 = maxShake). |


---
## AddShakeByDistance(Vector3, float, float)
Shake the camera based on the distance to a point.
- Adding 0 magnitude at ``maxDistance`` and 1 at ``minDistance``.
- Reducing the shake linearly with the distance.
````c#
public void AddShakeByDistance(Vector3 origin, float minDistance, float maxDistance);
````

### Parameters
| Parameter | Type | Description |
|-|-|-|
| origin | ``Vector3`` | The shake is added based on the distance between the camera and this point. |
| minDistance | ``float`` | If ``origin`` is under this distance, 1 magnitude is added. |
| maxDistance | ``float`` | If ``origin`` is over this distance, 0 magnitude is added. |


---
## AddShakeByDistance(Vector3, ShakeByDistanceData)
Shake the camera based on the distance to a point.
- Using a data struct that defines how to calculate the magnitude to add.
````c#
public void AddShakeByDistance(Vector3 origin, ShakeByDistanceData data);
````

### Parameters
| Parameter | Type | Description |
|-|-|-|
| origin | ``Vector3`` | The shake is added based on the distance between the camera and this point. |
| data | [``ShakeByDistanceData``](https://github.com/S-LucasSerrano/CameraShaker/wiki/ShakeByDistanceData) | Data struct that defines how to calculate the magnitude to add. |