# Uneven Roughness Node Group

* Adds controlled procedural variation between minimum and maximum roughness values
* Provides the mapped roughness and the underlying contrast mask
* **Used in:** QMM metals and selected extra materials

## Inputs

### Min
* **Default Value:** `0.0`
* Sets the minimum roughness

### Max
* **Default Value:** `0.5`
* Sets the maximum roughness

### Scale
* **Default Value:** `6.0`
* Controls the size of the variation

### Contrast
* **Default Value:** `0.5`
* Controls how sharply the texture changes between values

### Midpoint
* **Default Value:** `0.5`
* Shifts the balance between lower and higher roughness

### Seed
* **Default Value:** `1618.0`
* Changes the procedural pattern without changing its character

## Outputs

### Roughness
Noise remapped between the `Min` and `Max` inputs.

### Mask
High-contrast version of the same procedural pattern.

## Nodes

**Object** coordinates feed a 4D **Noise Texture**. Scale and Seed control the pattern; Contrast and Midpoint dynamically set narrow Map Range thresholds. One Map Range produces the roughness output and the other produces a full-range mask.
