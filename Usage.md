To use this PQS mod, you make a node inside a Kopernicus Configuration File the same way you would do one for ``VertexHeightMap``.

Here you can see an example of the PQS:

```
VertexMitchellNetravaliHeightMap
{
	map = 000_TESTING/PluginData/MyHeightMap.png
	offset = -1920
	deformity = 7100
	scaleDeformityByRadius = false
	order = 1
	enabled = true

	B = 0.33333333
	C = 0.33333333
}
```

The ``B`` and ``C`` parameters control the filtering.

The values ``B = 1`` and ``C = 0`` yield the smooth-est results, but it might ignore details from the heightmap. These are also the default values for both, so you can skip writting them in the configuration if you really like them.