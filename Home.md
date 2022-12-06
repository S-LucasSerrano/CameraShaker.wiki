# Camera Shaker | by S. Lucas Serrano

This is a simple and easy-to-use Unity component to add juice and game feel to your games. This component shakes the camera using, instead of just random directions, the direction extracted from a perlin noise map. Making each movement feel more connected to the next one, and the shake overall, more fiscal and organic.

It was made following the tips of this amazing talk by Squirrel Eiserloh: [Watch the youtube video](https://www.youtube.com/watch?v=tu-Qe66AvtY&list=PLBJR0H4rFtvNiYaPg23POOJRNl3oXZZJ0&index=4&t=295s).

Download the Unity Package from [GitHub](https://github.com/S-LucasSerrano/CameraShaker) or [Itch.io](https://lucasserrano.itch.io/camerashaker). You only need to download the Unity Package (.unitypackage) to import it into your project. Then, from Unity go to `Assets > Import Package > Custom Package`, and choose the downloaded file.

Once you've added the files to your project, add the component by selecting your camera and clicking ``Add Component > Miscellaneous > Camera Shaker`` on the inspector window. Adjust the values to your needs and now you just need to call any of the functions from that CameraShaker to shake the camera!

This component moves and rotates the camera in local space. So if you want to move or rotate it with other components you should make the camera child of an empty game object and move/rotate that one instead, letting the Camera Shaker be the only one moving the camera directly.

See more about the Camera Shaker component here: [Wiki/CameraShaker](https://github.com/S-LucasSerrano/CameraShaker/wiki/CameraShaker).