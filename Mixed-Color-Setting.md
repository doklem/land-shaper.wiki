At several places in [Land Shaper](https://doklem.github.io/land-shaper/) to user can choose a color. To introduce a higher level of realism this is not a single color but a [procedural noise](https://thebookofshaders.com/11/) base [gradient](https://en.wikipedia.org/wiki/Color_gradient) between two.

### Color A
Whit this color picker the user can selected the first color for the gradient.

### Color B
Whit this color picker the user can selected the second color for the gradient.

### Seed
This value represents the seed for the [procedural noise](https://thebookofshaders.com/11/). It is used as the Z component in the input.

### Octaves
This number represents the number of octaves. With each octave an additional layer of noise is added. Each layer increases in frequency and decreases in amplitude.

### Start
The noise output goes from -1 to 1. Every value below this setting will be considered as the first color.

### Range
This is the size of the cross fade between the two colors. Every noise value, which is bigger than the start plus the range, will be considered as the second color.

### Scale
With this setting the user can manipulate the scale of the noise.