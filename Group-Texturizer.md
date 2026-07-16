# Texturizer Node Group

* Node that adds color variance and bump texture
* **Used in:** [**Titanium Textured**](https://github.com/don1138/blender-qmm/wiki/Titanium-Textured), [**Red Metal**](https://github.com/don1138/blender-qmm/wiki/Red-Metal)

# Group
![Texturizer Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-texturizer-group.png)

## Inputs

### Color
### Scale
### Roughness
* **Default Value:** `0.565`

### Saturation
Adjusts `Saturation` of **Noise > Separate RGB (Green)** output
* **Default Value:** `0.5`

### Mix
Adjusts `Factor` of **Mix RGB (Multiply)** output
* **Default Value:** `0.5`

### Bump
Adjusts `Strength` of **Bump** output.
* **Default Value:** `0.1`

### Vector

## Outputs
### Color
### Roughness - Polished
**Map Range** from `min (roughness - 0.1)` to `max (roughness)`
### Roughness - Contrast
**Noise** (green channel) mixed (overlay) with roughness value
### Roughness - Matte
**Map Range** from `min (roughness)` to `max (roughness + 0.1)`
### Height
**Noise** (blue channel) crunched by **Map Range**
### Normal
**Noise** (blue channel) crunched by **Map Range** and passed through **Bump**

# Nodes
![Texturizer Node Group - Nodes](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-texturizer-nodes.png)

## Settings

### Noise Texture

**Settings:**
* **Scale:** `256.0`
* **Detail:** `2.0`
* **Roughness:** `0.5`
* **Distortion:** `0.0`

**Inputs:**
* Vector from **Group Input**

**Outputs:**
* Color to **Hue Saturation Value**
* Color to **Separate RGB**
  * Green channel to Roughness
  * Blue channel to Bump

***

### Map Range (Roughness - Polished)

**Settings:**

* **From Min:** `0.4`
* **From Max:** `0.6`
* **To Min:** `(roughness - 0.1)`
* **To Max:** `(roughness)`

**Inputs:**
* Value from **Noise** (green channel)

**Outputs:**
* Result to **Group Output** `Rough Ceiling`

***

### Map Range (Roughness - Matte)

**Settings:**

* **From Min:** `0.6`
* **From Max:** `0.8`
* **To Min:** `(roughness)`
* **To Max:** `(roughness + 0.1)`

**Inputs:**
* Value from **Noise** (green channel)

**Outputs:**
* Result to **Group Output** `Rough Floor`

***

### Map Range (Bump)

**Settings:**
* **From Min:** `0.5`
* **From Max:** `0.6`
* **To Min:** `0.00`
* **To Max:** `1.0`

**Inputs:**
* Value from **Noise** `Factor`

**Outputs:**
* Result to **Bump** `Height`
* Result to **Group Output** `Height`

# Images
![QMM Texturizer - Roughness](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-texturizer-roughness.jpg)
![QMM Texturizer - Mix & Saturation](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-texturizer-sat-mix.jpg)