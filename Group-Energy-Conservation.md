# Energy Conservation v5 Node Group

* Converts IOR into a Principled-compatible specular value
* Applies dielectric or metallic Fresnel behavior to the reflectivity color
* Supports automatic or custom edge tint
* **Used in:** QMM materials except Glass Hack

## Inputs

### Reflectivity
* **Default Value:** `(0.215860, 0.215860, 0.215861)`
* Supplies the base reflective color

### Roughness
* **Default Value:** `0.2`
* Controls the Fresnel calculation and passes through to the output

### IOR
* **Default Value:** `1.45`
* Drives the specular conversion and Fresnel calculation

### Normal
* Optional normal input for the Fresnel calculation

### Edge Tint
* **Default Value:** `(0.01, 0.01, 0.01)`
* Supplies a custom grazing-angle color

### Custom/Auto
* **Default Value:** `0.0`
* Switches between the automatically derived edge color and `Edge Tint`

### Metal/Dielectric
* **Default Value:** `0.0`
* Switches the Fresnel and automatic edge-color behavior between dielectric and metallic materials

## Outputs

### Color
Reflectivity adjusted for the selected Fresnel and edge-tint behavior.

### Specular
Principled-compatible specular value calculated from IOR.

### Roughness
Pass-through of the `Roughness` input.

### Clearcoat
Specular value multiplied by `10` for the legacy clearcoat workflow.

### IOR
Pass-through of the `IOR` input.

## Notes

The group retains the output name **Clearcoat** for compatibility with its existing node setup. In current Principled BSDF terminology this corresponds to the coat controls.

Technique sourced from [Get proper energy conserving materials in Cycles](https://www.youtube.com/watch?v=kgORQ5tMe2I) (YouTube).

## Images

![Energy Conservation Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-ec-group.png)

![Energy Conservation Nodes](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-ec-nodes.png)
