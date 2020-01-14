<!-- Using Sentinel-1 -->

MAGIC can now read in Sentinel-1 data in the form of 16-bit or 8-bit TIFF images, or any other image format supported by MAGIC. A certain file format must be followed for georeferenced abilities (creating [[user:fileformats:landmask|Landmasks]] and using [[user:shapefiles|Shapefiles]]). Image data is currently not calibrated.

## File Format

The .xml files related to the image must be located in a folder called "annotation" in the image main directory. For example, if the image is located in:

.../(image main directory)/measurement/(image name).tiff

Then the .xml file must be located in:

.../(image main directory)/annotation/(image name).xml