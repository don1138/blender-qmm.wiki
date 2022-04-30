# Specular Node Group

* Node that converts an `IOR` value into a `Specular` value
* **Used in:** Noble Metals, Base Metals, Alloys, Liquid Mercury

# Group
## Inputs

### IOR
* **Default Value:** 0.500

## Outputs
### Specular
### IOR

# Nodes
![Texturizer Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/swatches/node_specular.png)

## Settings

Uses **Math** nodes to process the equation `( ( IOR − 1 ) / ( IOR + 1 ) ) ² / 0.08`
