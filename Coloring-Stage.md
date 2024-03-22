![LandShaper_Coloring](https://github.com/doklem/land-shaper/assets/34248939/fbe9b07f-9837-4260-b27f-0faa2881b808)

The color palette is configured at this point in the [Land Shaper](https://doklem.github.io/land-shaper/)'s terrain creation process.

## Colors
### Slope Angle
This setting is the angle threshold for the distinction between flat and sloped terrain.

A higher value translates to less vegetation.

### Slope Gradient
With this value the user can control the size of the crossing between flat and sloped.

### River Start
[Land Shaper](https://doklem.github.io/land-shaper/) simulates the water flow patterns to colorize riverbeds with gravel.

This value represents the water threshold beyond which a patch of terrain is considered a riverbed.

### River Gradient
With this value the user can control the size of the crossing between riverbeds and regular land.

### Shore Start Height
This setting represents the terrain height at which the shore starts.

### Shore Gradient
With this value the user can control the size of the crossing between shore and regular land.

## Normal Bumps
To achieve landscape details smaller than the displacement texture resolution, [Land Shaper](https://doklem.github.io/land-shaper/) add small bumps to the normal map with [procedural noise](https://thebookofshaders.com/11/).

### Seed
This is the seed for the noise, which is used as the input's Z component.

### Octaves
This number represents the number of octaves. With each octave an additional layer of noise is added. Each layer increases in frequency and decreases in amplitude.

### Amplitude
The general amplitude setting. Its value represents the maximum height of bumps.

### Scale
With this setting the user can manipulate the scale of the bumps.

## Vegetation
This settings folder let's the user configure the vegetation's [mixed color](https://github.com/doklem/land-shaper/wiki/Mixed-Color-Setting) on flat enough terrain.

## Bedrock
This settings folder let's the user configure the bedrock's [mixed color](https://github.com/doklem/land-shaper/wiki/Mixed-Color-Setting) on steep cliff sides.

## Gravel
This settings folder let's the user configure the gravel's [mixed color](https://github.com/doklem/land-shaper/wiki/Mixed-Color-Setting) at the shore and in the river beds.

## Rubble
[Land Shaper](https://doklem.github.io/land-shaper/) tries to enrich the landscape with instanced objects in the form of [boulders](https://sketchfab.com/3d-models/rock-lowpoly-e8035f8cadd64a8eb26780676850e8e8).

Their placement depends on the surface type (only on bedrock and gravel) and on the terrain's slope.

### Slop Angle
This is the terrain angle threshold, which determine if a boulder can be placed or not.

### Slop Gradient
This settings allows the user to control how abruptly the placement of boulders stops depending on the terrain's slop.

Within this range the boulders are scaled down linear.

### Scale
The size of the boulders has some variance. With this setting the user can set the theoretically maximum.

### Color
This settings folder let's the user configure the boulder's [mixed color](https://github.com/doklem/land-shaper/wiki/Mixed-Color-Setting).