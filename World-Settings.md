[Land Shaper](https://doklem.github.io/land-shaper/) has some world settings, which are not directly tied to a specific stage.

## Sky
With this settings the user can modify the values, which are related to lighting. Many of them do come from ThreeJS's [sky shader](https://threejs.org/examples/?q=sky#webgl_shaders_sky).

### Elevation
This is the elevation of the sun in degrees.

Zero means dusk/dawn and 90° is equal to equatorial noon.

### Azimuth
This is the sun's position in degrees:
- zero is north
- 90° is west
- 180° is south
- 270° is east

### Turbidity
With this value the user can set the amount of haze in the sky.

### Rayleigh
This is the amount of the atmosphere's [light scattering](https://en.wikipedia.org/wiki/Rayleigh_scattering).

### Ambient
This is the color of the [ambient light](https://threejs.org/docs/#api/en/lights/AmbientLight) used in the [scene](https://threejs.org/docs/#api/en/scenes/Scene).

### Directional
This is the color of the [directional light](https://threejs.org/docs/#api/en/lights/DirectionalLight) used in the [scene](https://threejs.org/docs/#api/en/scenes/Scene).

## Water
With this settings the user can modify the values, which are related to the water. They do come from ThreeJS's [ocean shader](https://threejs.org/examples/?q=water#webgl_shaders_ocean).

### Distortion Scale
With this the displacement amplitude of the water surface is authored.

### Size
Here the user can set the wave's size.

### Speed
This is the wave's speed.

### Color
With this color picker the user can set the water's color.

## Debug
In this section the user finds settings, which help her/him better in understanding how the terrain came to be.

### Wire frame
With this toggle the user can switch between the regular display of the terrain and a wire frame view.

Enabling it will have a performance impact, since many of the GPU draw optimizations will not work in this mode.