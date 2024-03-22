![LandShaper_Sectioned](https://github.com/doklem/land-shaper/assets/34248939/2f71b00e-9130-4c61-b372-5fa8d1a33270)

This is the final stage of [Land Shaper](https://doklem.github.io/land-shaper/). In essence it is the same as the previous stage, but with a higher fidelity.

The terrain is split into smaller sections. The combination of each normal- and diffuse-texture from the sections is bigger than the single ones from the prior stage.

This stage uses [LOD](https://threejs.org/docs/#api/en/objects/LOD) for its sections to avoid a performance penalty.