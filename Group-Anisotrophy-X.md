# Anisotrophy X Node Group

* Creates narrow directional bands with fine grain
* Provides separate roughness and bump outputs
* **Used in:** [Aluminium](https://github.com/don1138/blender-qmm/wiki/Aluminium)

## Inputs

### Bands
* **Default Value:** `200.0`
* Controls the frequency of the directional bands

### Grain
* **Default Value:** `100.0`
* Controls the scale of the fine surface grain

### Min Roughness
* **Default Value:** `0.2`
* Sets the minimum value of the mapped roughness output

## Outputs

### To Roughness
Mapped directional texture for a shader's `Roughness` input.

### To Bump
High-contrast directional texture for a **Bump** node's `Height` input.

## Nodes

UV coordinates are reduced to their X component and fed through Mapping and Noise textures. The band and grain textures are combined, thresholded, and then sent directly to bump and through a Map Range for roughness.
