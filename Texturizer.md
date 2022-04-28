# Texturizer Node Group

* Node that adds color variance and bump texture
* **Used in:** Titanium Textured

![Texturizer Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/swatches/node_texturizer.png)

## Inputs

### Color
### Saturation
Adjusts `Saturation` of **Noise Texture Color** output
* **Default Value:** 0.500

### Mix
Adjusts `Factor` of **Mix RGB (Overlay)** output
* **Default Value:** 0.500

### Bump
Adjusts `Strength` of **Bump** output.
* **Default Value:** 0.100

### Vector

## Outputs
### Color
### Vector

## Internal Node Settings

### Noise Texture

**Inputs:**
* Vector (from **Group Input**)

**Outputs:**
* Factor (to **Map Range**)
* Color (to **Hue Saturation Value**)

**Settings:**
* **Scale:** 256.000
* **Detail:** 2.000
* **Roughness:** 0.500
* **Distortion:** 0.00

### Map Range
**Inputs:**
* Value (from **Noise Texture** `Factor`)

**Outputs:**
* Result (to **Bump** `Height`)

**Settings:**
* **From Min:** 0.500
* **From Max:** 0.600
* **To Min:** 0.000
* **To Max:** 1.00