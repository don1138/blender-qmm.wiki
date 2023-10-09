# Specular Node Group

* Node that converts an `IOR` value into a `Specular` value
* **Used in:** Replaced with [**Energy Conservation**](https://github.com/don1138/blender-qmm/wiki/Group-Energy-Conservation) group

# Group
![Texturizer Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-specular-group.png)

## Inputs

### IOR
* **Default Value:** 0.500

## Outputs
### Specular
### IOR

# Nodes
![Texturizer Node Group](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-specular-nodes.png)

## Settings

Uses **Math** nodes to process the equation `( ( IOR − 1 ) / ( IOR + 1 ) ) ² / 0.08`

# Images
![Energy Conservation Card](https://github.com/don1138/blender-qmm/blob/main/imx/wiki/qmm-ec-card.jpg)