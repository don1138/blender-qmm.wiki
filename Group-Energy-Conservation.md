# Energy Conservation Node Group

* Converts an `IOR` value into a `Specular` value
* Adds fresnel adjustment to base color
* Adds `Clearcoat` adjustment based on `IOR`
* **Used in:** ALL materials, both metal and dielectric, except:
  * **Gold (Fresnel)**, **Silver (Fresnel)**, and **Copper (Fresnel)** because: _not compatible with node setup_
  * **Glass Hack** because: _not relevant_

# Group
![Energy Conservation Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-ec-group.png)

## Inputs

### IOR
* **Default Value:** 1.52

### Diffuse (Base)
* **Default Value:** #AFC0CA

### Specular
* **Default Value:** #191919

## Outputs
### Color
* **Fresnel** mix of **Diffuse** and **Specular** color inputs
### Specular
### Clearcoat
* **Specular** value multiplied by 10
### IOR

# Nodes
![Energy Conservation Nodes](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-ec-nodes.png)

## Settings

# Notes
* If you don’t have a specular color specified, just use white for metals and black for dialectrics.
* I tend to grab the **hue** of the diffuse color, set the **value** to either almost white (`0.99, 0.99, 0.99`) or almost black (`0.01, 0.01, 0.01`), and eyeball the **saturation** to something under `0.5` for white or over `0.5` for black.
* If the edge fresnel is looking a bit too much, disconnect the **IOR** output – but leave the **Specular** output connected; that’s the good stuff – and set the shader node IOR to `1.52`, the safe standard.
* If you want even more energy conservation, set the **Principled BSDF** to **Multiscatter GGX**.
* Technique sourced from [Get proper energy conserving materials in Cycles](https://www.youtube.com/watch?v=kgORQ5tMe2I) (YouTube)

# Images
![Energy Conservation Card](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-ec-card.jpg)