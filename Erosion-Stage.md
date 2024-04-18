![LandShaper_Erosion](https://github.com/doklem/land-shaper/assets/34248939/a8260565-f0d4-4c93-863a-aaaa11b30f4c)

At this stage the basic terrain can be further refined through erosion and blur.

The difference between the original terrain and the eroded one is visualized with a color gradient:
- white shows where the terrain's height did not change
- blue reveals where the terrain did gain height
- red displays height losses

The user can start/stop the simulation with the according button. While the erosion is running, it is not possible to change the settings. Changing the stage will stop the process too.

## Thermal Erosion
[Land Shaper](https://doklem.github.io/land-shaper/) offers a thermal simulation for the erosion process.

### Iterations
With each iteration of the simulation two steps are simulated. This setting determines how many iterations are sent as a batch to the GPU. After each batch the visualized terrain gets updated.

### Amplitude
The user can determine the erosion strength with this value. Higher ones result in a faster erosion.

### Slope Threshold
This setting adjusts the minimal height difference between neighboring cells, which is required for the erosion to happen.

### Border
The X and Y value specify the border at the terrains edges, which will remain untouched by the thermal erosion.

### Border Range
With these settings the user define the fading range between the untouched border and the eroded terrain.

## Droplet Erosion
[Land Shaper](https://doklem.github.io/land-shaper/) offers a droplet simulation for the erosion process. Therefore the settings allow the modification of many aspects from the droplets.

### Iterations
In each iteration of the simulation a fixed number of droplets are simulated. This setting determines how many iterations are sent as a batch to the GPU. After each batch the visualized terrain gets updated.

A low number will slow down the simulation, since the terrain updates will happen more frequently. In contrast a too high number may overload the GPU.

### Maximum Lifetime
This is the maximum number of steps a single droplet can make during one iteration.

Higher tend to produce more realistic erosion patterns but again may overload the GPU, since the computation of each iteration gets longer to.

### Inertia
To produce realistic erosion patterns, droplets need a mass. This setting let the user set the inertia of them.

### Gravity
This value stands for the gravitational force acting on the droplets.

### Sediment Capacity Factor
This setting tells how much sediment a droplet can carry. The actual capacity is also determined by the droplet's speed and the angle of the terrain.

### Minimum Sediment Capacity
With this value the user can define how much sediment a droplet will carry at least. This is physically inaccurate, but it helps with very flat terrain sections.

### Deposit Speed
This is the rate, at which droplets can deposit the sediment they carry.

### Erode Speed
This is the rate, at which droplets can erode sediment from the terrain.

### Evaporate Speed
Droplets do evaporate water along their way. With this value the user can set the rate.

### Start Speed
This is the speed (length of the velocity vector), which new droplets will have.

### Start Water
With this setting the user can configure how much water the droplets will have, when they are created.

## Blur
If the user wishes to smooth the terrain, [Land Shaper](https://doklem.github.io/land-shaper/) offers this simple [box blur](https://en.wikipedia.org/wiki/Box_blur) for the displacement texture.

### Radius
This is the half-height and -width of the blur kernel.

### Strength
With this factor the user can determine the blur's strength.