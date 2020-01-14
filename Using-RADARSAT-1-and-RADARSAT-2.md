<!-- Using RADARSAT-1 and RADARSAT-2 -->

No image preprocessing is required anymore to use RADARSAT products. 16-bit TIFF images can now be loaded and displayed as 8-bit images. If downsampling or converting values to sigma0 is required, [[user:calibrater2|ClaibrateR2]] must still be used. To open dual-pol images, see [[user:multi-image|Ingesting Multiple Images]]. To open a polygon file, see [[user:shapefiles|Shapefiles]]. [[user:fileformats:landmask|Landmasks]] are automatically created if the file "Landmask.bmp" does not exist in the folder with the image.

For the above functionality to work, the desired image(s) and the [[user:shapefiles|product.xml file]] must be in the same folder. If the polygon file is to be loaded with the image, the shapefile must have the same file name as the image and be located in the same folder. Any polygon shapefile from any folder can be loaded after the image is loaded using the File->Open Polygon Shapefile method.

MAGIC does not support quad pol or complex pol data yet.