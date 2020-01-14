<!-- Land Mask File Format -->

A land mask is used by MAGIC to ignore parts of a scene.  It consists of a binary image format of the same dimensions as the source scene.  MAGIC will ignore all pixels with a land mask value of 0, and will process pixels with a land mask value of 255.  The land mask files should be named Landmask.bmp, [source_img]_landmask.bmp, or [source_img]_landmask.tif, and should reside in the source image folder. Currently, landmasks called "Landmask.bmp" will automatically be created in MAGIC when loading an image that has a [[user:shapefiles|.gcp file or a product.xml file]] using the method outlined in the "StatCan_ocean.shp and StatCan_lake.shp" section below.  Land mask files can also be generated manually, or by using the [[user:calibrater2|CalibrateR2]]/[[user:calibrater1|CalibrateR1]] utilities, or using the MATLAB script [[user:image_preprocessing|make_landmask.m]]. 

## StatCan_ocean.shp and StatCan_lake.shp 

MAGIC can now read the StatCan_ocean.shp and StatCan_lake.shp files from the LandmaskShape folder in the MAGIC root directory to create landmasks. An associated [[user:shapefiles|.gcp file or product.xml file]] must exist in order to create the landmask. The landmask will be saved as Landmask.bmp in the same folder as the image. If Landmask.bmp exists in the same folder as the opened image(s) and it has the same dimensions, it will be used. However, if it does not exist or if the dimensions are different, it will be created/overwritten. 

Both shapefiles consist of polygons which define water area, with holes being islands. The great lakes are a part of the StatCan_ocean shapefile. If one of the two files is undesirable to use, you can either rename, move, or delete the file. If a custom shapefile defining the water areas needs to be used, renaming the shapefile to either StatCan_ocean.shp or StatCan_lake.shp will work.

## canada_gshhs.bin 

[[user:calibrater1|CalibrateR1]] and [[user:calibrater2|CalibrateR2]] read a special binary file called canada_gshhs.bin to create a land mask. The file specifies polygons that are land and should be filled black in the rasterized land mask.

The polygon vertices are specified in longitude and latitude, as is the bounding box (which specifies the maximum and minimum extent of the polygon in lon / lat).

The data format is as follows:

| Field   | Data Type Format | Count   | Data Type Format |
|-------------|-------------|-------------|-------------|
| NPolygons | 32-bit unsigned integer | 1 | Indicates how many polygons are in the land mask file. |
| PolygonInfo | Structure | NPolygons | A structure for each polygon consisting of: <br> NVertices [1 x 32 bit unsigned integer] (Number of vertices) <br> Bounding Box [4 x 64-bit doubles], i.e. [lonmin latmin lonmax latmax] <br> Area [1 x 64-bit double] <br> Seek position in bytes from the beginning of the file to the start of the polygon's VertexData [1 x 32-bit unsigned integer] |
| VertexData | Arrays | NPolygons | Vertex information for each polygon: <br> Longitude [NVertices x 64-bit doubles] <br> Latitude [NVertices x 64-bit doubles] <br> i.e. lists the longitudes of each vertex, then the latitudes.|

The PolygonInfos are sequential (one after another). Once all PolygonInfos are listed, then the VertexData can be stored in any order you want as long as the file seek position is correct and each polygon's VertexData is contiguous. The file seek position in the PolygonInfos points to where each polygon's vertex data starts in bytes relative to the beginning of the file.