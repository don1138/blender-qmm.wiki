# Osmium Crystalline Surface Node Group

* Creates a dense field of reflective crystal facets
* Adds broader, shallow growth texture beneath the fine facets
* **Used in:** [Osmium Crystalline](https://github.com/don1138/blender-qmm/wiki/Osmium-Crystalline)

## Inputs

### Crystal Scale
* **Default Value:** `256.0`
* Controls the size and density of the fine facets

### Facet Strength
* **Default Value:** `2.0`
* Controls how strongly the facets redirect reflections

### Growth Scale
* **Default Value:** `8.0`
* Controls the size of the broader growth texture

### Growth Strength
* **Default Value:** `0.4`
* Controls the strength of the broader bump texture

### Growth Distance
* **Default Value:** `0.1`
* Controls the apparent depth of the broader bump texture

## Output

### Normal
Connects to the **Principled BSDF** `Normal` input.

## Nodes

**Object** coordinates feed both texture scales. A 3D **Voronoi Texture** supplies random per-cell color values that are remapped into a normal map, creating the fine crystal facets. A lower-frequency **Noise Texture** drives a **Bump** node for broader growth variation. The fine normal feeds the Bump node's `Normal` input so both scales combine into one output.

The group uses shader normals only. It does not displace the mesh and does not require subdivision.
