# Specular Node Group

* Node that converts an `IOR` value into a `Specular` value
* **Used in:** Noble Metals, Base Metals, Alloys, Liquid Mercury

![Texturizer Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/swatches/node_specular.png)

## Inputs

### IOR
* **Default Value:** 0.500

## Outputs
### Specular
### IOR

## Internal Node Settings

Uses **Math** nodes to process the equation `( ( IOR − 1 ) / ( IOR + 1 ) ) ² / 0.08`
