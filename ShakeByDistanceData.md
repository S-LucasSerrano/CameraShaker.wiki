``struct``

NameSpace: _none_

Info used by the [AddShakeByDistance()](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShake.AddShakeByDistance) function of the [CameraShaker](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker).

# Inspector
You can add a public instance of ``ShakeByDistanceData`` or add the attribute ``[SerializeField]`` to any of your Monobehaviour to make it editable from the inspector.
## Properties
| Property | Description |
|-|-|
| Min Distance | Min distance to have in count. |
| Max Distance | Max distance to have in count. |
| Min Magnitude | Shake magnitude added at Min Distance or less. |
| Max Magnitude | Shake magnitude added at Max Distance or more. |
| Falloff Curve | Curve that defines how the shake is reduce by the distance. The X axis is distance (0 = minDis and 1 = maxDis.). The Y axis is magnitude (0 = minShake and 1 = maxShake) |