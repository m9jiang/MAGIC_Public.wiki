<!-- Image Preprocessing -->
No image preprocessing is required for RADARSAT products anymore. Click [[user:radarsat|here]] for more information on using RADARSAT products. To perform downsampling or to convert the values in the file to sigma0, preprocessing must still be done.

Several preprocessing steps must be done on raw RADARSAT-2 products to make them readable into MAGIC which are outlined below.  These steps are implemented as MATLAB scripts and are located in the latest MAGIC repository under the folder Miscellaneous Scripts.

## Convert to dualpol .lan format
MAGIC can read dualpol .bil and .lan files.  To make a .lan file from HH and HV .tif files a script based on the GDAL command gdal_translate is used.  This script can be found under the name tif_to_lan.m.  The script also relies upon an xml file (previously named none_dec_8bit.xml) which should be co-located with the script.

UPDATE: Multiple images can be read into MAGIC now without converting to a .bil or .lan file. Click [[user:multi-image|here]] for more details.

## Landmasks
The MATLAB script to batch generate landmasks is called make_landmask.m.  The core of this script calls calibrateR2.exe with the Canadian landmask vector file canada_ghhs.bin.  Landmasks can also be generated directly using calibrateR2.exe, but the MATLAB script adds extra border padding required for the IRGS+SVM algorithm. 

UPDATE: Landmasks are now created when loading images which have an associated [[user:shapefiles|.gcp file or a product.xml file]]. Landmasks will be saved as "Landmask.bmp". No preprocessing regarding landmask creation is required anymore. Click [[user:fileformats:landmask|here]] for more details.

## Downsampling
The MATLAB script downsample_4_by_4.m downsamples a scene using 4 by 4 block averaging.  The utility calibrateR2.exe can also perform block averaging.

## IRGS+SVM
To prepare a scene for the IRGS+SVM algorithm it must be a dualpol .lan file, have a landmask, and be 4 by 4 downsampled.