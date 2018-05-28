While developing a prototypical UDF processing, we encountered that it is necessary to provide meta data to dimensions. The very basic would be to define the existance of various dimensions.

# Dimensions
Currently we support the following dimension existance:

| space | time | band | raster | feature|
| - | - | - | - | - |
| Whether or not the data structure contains a spatial component | Whether or not the data structure has a temporal component | Whether or not spectral bands are considered as a dimension | whether or not the data is organized in a cellular way (grid) | whether or not the data structure contains spatial features |

Especially the last two dimensions `raster` and `feature` are important to define if the data is image data, spatial feature (like a Shapefile) or if it is a vector or a simple value. Rasters and spatial features, however, describe naturally spatial data in our cases, hence there might be some redundancies.

# Keeping track of Dimensionality
We have the possibility to directly control the `Dimensionality` object with processes offered by our back-end. Therefore each process will now contain the `dimensions_modifier` which will work together with the `dim.apply` function of the collections to modify dimensionality (see [UML overview](https://github.com/Open-EO/openeo-r-backend/wiki/UML-for-the-R-backend-(R6classes))). When using UDFs it is plannend that the user writing the UDF script needs to specify the dimensionality of their output data structure.

# Export Dimensionality from the OpenEO R back-end for UDFs
`code` will encode the dimensionality into a binary code string. This means the string will only contain concatenated 0 and 1. The order of the dimensions is assumed as the table above. For example "11110" will describe a spatio-temporal multiband raster dataset.

The binary string then needs to be exported into a, yet to specify, format to be read and interpreted by the UDF.
