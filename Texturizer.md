# Texturizer Node Group

* Node that adds color variance and bump texture
* **Used in:** [Titanium Textured](https://github.com/don1138/blender-qmm/wiki/Titanium-Textured)

# Group
![Texturizer Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/qmm-texturizer-group.png)

## Inputs

### Color
### Roughness
* **Default Value:** 0.565

### Saturation
Adjusts `Saturation` of **Noise > Separate RGB (Green)** output
* **Default Value:** 0.500

### Mix
Adjusts `Factor` of **Mix RGB (Multiply)** output
* **Default Value:** 0.500

### Bump
Adjusts `Strength` of **Bump** output.
* **Default Value:** 0.100

### Vector

## Outputs
### Color
### Rough Ceiling (Shiny)
**Map Range** from `min (roughness - 0.1)` to `max (roughness)`
### Roughness
**Noise** (green channel) mixed (overlay) with roughness value
### Rough Floor (Matte)
**Map Range** from `min (roughness)` to `max (roughness + 0.1)`
### Height
**Noise** (blue channel) crunched by **Map Range**
### Normal
**Noise** (blue channel) crunched by **Map Range** and passed through **Bump**

# Nodes
![Texturizer Node Group - Nodes](https://github.com/don1138/blender-qmm/blob/main/imx/qmm-texturizer-nodes.png)

## Settings

### Noise Texture

**Settings:**
* **Scale:** 256.000
* **Detail:** 2.000
* **Roughness:** 0.500
* **Distortion:** 0.00

**Inputs:**
* Vector from **Group Input**

**Outputs:**
* Color to **Hue Saturation Value**
* Color to **Separate RGB**
  * Green channel to Roughness
  * Blue channel to Bump

### Map Range (Bump)

**Settings:**
* **From Min:** 0.500
* **From Max:** 0.600
* **To Min:** 0.000
* **To Max:** 1.00

**Inputs:**
* Value from **Noise Texture** `Factor`

**Outputs:**
* Result to **Bump** `Height`
* Result to **Group Output** `Height`

# Images
![QMM Texturizer - Roughness](https://github.com/don1138/blender-qmm/blob/main/imx/qmm-texturizer-roughness.jpg)
![QMM Texturizer - Mix & Saturation](https://github.com/don1138/blender-qmm/blob/main/imx/qmm-texturizer-sat-mix.jpg)