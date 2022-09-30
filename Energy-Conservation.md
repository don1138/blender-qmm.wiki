# Energy Conservation Node Group

* Converts an `IOR` value into a `Specular` value
* Adds fresnel adjustment to base color
* Adds `Clearcoat` adjustment based on `IOR`
* **Used in:** ALL materials, both metal and dialectric, except:
  * **Gold** and **Silver** because: _IOR value is too low_
  * **Gold (Fresnel)**, **Silver (Fresnel)**, and **Copper (Fresnel)** because: _not compatible with node setup_
  * **Glass Hack** because: _not relevant_

# Group

## Inputs

### IOR
* **Default Value:** 1.52 (dialectic baseline)

### Diffuse (Base)
* **Default Value:** #AFC0CA

### Specular
* **Default Value:** #191919

## Outputs
### Color
### Specular
### Clearcoat
### IOR

# Nodes

## Settings

# Notes
* Based on technique from [Get proper energy conserving materials in Cycles (YouTube)](https://www.youtube.com/watch?v=kgORQ5tMe2I)