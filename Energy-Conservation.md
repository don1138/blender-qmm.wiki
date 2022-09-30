# Energy Conservation Node Group

* Converts an `IOR` value into a `Specular` value
* Adds fresnel adjustment to base color
* Adds `Clearcoat` adjustment based on `IOR`
* **Used in:** ALL materials, both metal and dialectic, except:
  * **Gold** and **Silver** because: IOR value is too low
  * **Gold (Fresnel)**, **Silver (Fresnel)**, and **Copper (Fresnel)** because: not compatable with node setup
  * **Glass Hack** because: not relevant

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
