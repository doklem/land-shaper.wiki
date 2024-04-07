![LandShaper_Topology](https://github.com/doklem/land-shaper/assets/34248939/74deca0c-f296-4aa1-8506-041cbfbd3efe)

In this stage the general topology of the terrain patch is determined. Underneath [Land Shaper](https://doklem.github.io/land-shaper/) is working with [procedural noise](https://thebookofshaders.com/11/). Therefore all the settings of this stage revolve around modulating this noise.

To give the user a quick feed back, changes are directly applied. Because of that the terrain has a lower resolution compared to the [next stage](https://github.com/doklem/land-shaper/wiki/Erosion-Stage). Like this a high enough frame rate can be guaranteed.

### Seed
This is the seed value for the noise. It's used at several places:
- Z component for the basic noise
- Z component for the turbulence in X direction
- Z component for the turbulence in Y direction

Changing it just a little will have a great impact on the terrain over all.

### Octaves
This is the number of overlaid basic noises. On each additional layer the frequency is incremented and the amplitude is decremented.

### Offset
The X and Y offset are used to transform the input for the basic noise. They allow the user to "move" the terrain around.
The Z offset is just a translation of the terrain in the Z direction.

### Scale
If the terrain should be an entire mountain range or just a small patch of land, this is the setting to use.

### Rotation Angle
With this slider the use can rotate the noise in degrees.

### Rotation Offset
Here the user can set the X and Y offset of the rotation point.

### Turbulence
With this the terrain can be distorted in the X and Y direction. The higher the value, the bigger the distortion is.

### Ridge Threshold
This is the threshold for the absolute value function, which is used on the noise. Changing it will make the difference between sharp mountain ridges and more rounded terrain.