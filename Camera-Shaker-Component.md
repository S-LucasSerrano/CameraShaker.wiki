
## Inspector Properties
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
| Noise Scale | Scale of the Perlin noise map used to generate pseudo-random shake. Increasing this value increases the randomness of the camera shake. |