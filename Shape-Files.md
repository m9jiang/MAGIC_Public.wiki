<!-- Shapefiles -->

Shapefiles are a vector-based data storage format used for geographic purposes. Shapefiles can be used in any GIS system such as ArcGIS.

## Shapefile Output

An image .gcp file or product.xml file must exist for shapefile output functionality.

The polygon shapefile is consists of the auto polygons, custom polygon, or any polygons ingested into MAGIC. The .dbf file will contain any egg code information associated with the polygon in MAGIC, but the concentrations and classes will be changed. The total concentration is set to 99, and the concentrations of the three largest segmented regions are saved in the CA, CB, and CC fields. The corresponding class labels are stored in the SA, SB, and SC fields.

The segmentation results shapefile consists of polygons defining each segmented region. The .dbf file will contain the segmentation region number, the class label, and the number of parts associated with the polygon.

The option to explicitly save shapefiles exists under File->Save As Geocoded Files, which contains the option to save the polygon shapefile, segmentation shapefile, or both. This will open a window to allow you to choose the file location and file name. If saving both polygon and segmentation results as a shapefile, "_poly.shp" and "_seg.shp" suffixes will be added to the end of the file name input by the user. If in All Polygon mode or Single Polygon mode and a polygon is selected/highlighted, only that polygon and its associated egg code information will be saved. Alternatively, if no polygon is selected/highlighted in either mode, all of the polygons with their egg code information will be saved.

Also, when selecting File->Save Segmentation Results, both the polygon shapefile and segmentation shapefile will be saved in the "…\(Image Directory)\(ImageName)_Result\Result_XXX" folder.

## Shapefile Input

An image .gcp file or product.xml file must exist for shapefile input functionality.

Can only open auto polygons or custom polygons from shapefiles, not segmentation results. To open, click File->Open Polygon Shapefile, select the desired shapefile and click okay. If a shapefile shares the same base name as the image, the shapefile will be loaded with the image. The associated .dbf file must contain the following fields in order for the egg code to be read in:

| Field Name   | Field Type | Description |
|-------------|-------------|-------------|
| COVSHP_ID | Integer | Polygon Number |
| CT | Char | Total Concentration |
| CA | Char | Partial Concentration |
| SA | Char | Stage of Development |
| FA | Char | Form of Ice |
| CB | Char | Partial Concentration |
| SB | Char | Stage of Development |
| FB | Char | Form of Ice |
| CC | Char | Partial Concentration |
| SC | Char | Stage of Development |
| FC | Char | Form of Ice |
| CN | Char | Stage of Development (SO) |
| CD | Char | Stage of Development (Sd) |
| CF | Char | Form of Ice |
| POLY_TYPE | Char | Polygon Type |
(See https://nsidc.org/data/docs/noaa/g02171_CIS_seaice_regional/documents/CIS_SIGRID3_Implementation.pdf for more details.)

If there is only one polygon in the shapefile and the polygon number is a zero, the polygon will be read in as a custom polygon. Else, the polygons will be read in as auto polygons.

The corresponding polygon shapefile will also be opened implicitly when segmentation results are loaded from the drop-down menu.

## product.xml

When using RADARSAT images, a file called "product.xml" will be in the folder with the images. If this file exists in the folder where the images were loaded from, shapefile input and output, as well as landmask creation, can be performed.

## GCP File

Running CalibrateR2 can create a .gcp file, however this is not needed anymore since MAGIC can read from the product.xml directly now. If using images which do not have an associated product.xml file, a GCP file can be created either manually or by using third-party software. The .gcp file must have the same base name as the image and have the following format:
* Image Width in pixels
* Image Height in pixels
* "Ascending" or "Descending"
* Number of GCPs in the file
* List of GCP points (one GCP per line in the file) in the order of: Row, Column, Latitude, Longitude

The row and column values can be decimal values.

An example of the first 7 lines of a .gcp file:
10529<br>
10022<br>
Descending\<br>\
121<br>
0       0       75.9735   -108.464<br>
1052    0       75.898    -106.55<br>
2105    0       75.8075   -104.657