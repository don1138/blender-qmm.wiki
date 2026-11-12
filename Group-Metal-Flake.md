# Metal Flake Node Group

* Creates densely packed, randomly oriented metallic flakes
* Provides a flake normal and a separate blue-channel mask
* **Used in:** Car Paint and selected steel materials

## Inputs

### Scale
* **Default Value:** `4096.0`
* Controls flake size and density

### Strength
* **Default Value:** `0.25`
* Controls the strength of the flake normal

## Outputs

### Normal
Connects to a shader's `Normal` input.

### Blue Mask
Provides a per-flake mask for additional material variation.

## Nodes

**Object** coordinates feed a **Voronoi Texture**. Its random cell colors are separated and recombined as an object-space normal map; the blue channel is also exposed as a mask.
