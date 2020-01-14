<!-- Calibrating RADARSAT-2 -->

No image preprocessing is required for RADARSAT-2 products anymore. Click [[user:radarsat|here]] for more information on using RADARSAT-2 products. To perform downsampling or to convert the values in the file to sigma0, CalibrateR2 must still be used.

CalibrateR2 reads the RADARSAT-2 product files and converts to a format that MAGIC can read ([[user:fileformats:bil_format|BIL file format]]). The program will convert the values in the file to sigma0 using the provided look up table in lut_sigma.xml. If the files are complex, they will be converted to magnitude data.

## Instructions

Make sure calibrateR2 is on the system path or place the calibrateR2.exe file in the folder containing the R2 product that you wish to calibrate (i.e. a folder with the TIFF 
files, lut_sigmal.xml and product.xml). 

Then run calibrateR2 from the commandline with the appropriate options.

<code>
calibrateR2 [options] R2DataDir DestinationDir
</code>

## Options

| Option   | Explanation |
|-------------|-------------|
|''R2DataDir'' | Contains the R2 TIFF files and the XML product descriptors (product.xml and lut_sigma.xml). |
|''DestinationDir'' | Contains the calibrated .BIL file (and its header) and the .GCP file. If not specified, conversion output will be saved R2DataDir. |
|''--bmp'' | Outputs 8 bit BMP files instead of a .BIL file. |
|''--separate'' | Outputs each image channel to a separate .BIL file. |
|''--bits [bitsperpixel]'' | [bitsperpixel] = 8 or 16. Default is 8.  |
|''--blockaverage [blocksize]'' | Sets block size for block averaging of image. 2 = 2x2, 4 = 4x4.''%%[blocksize]%%'' can be 2 to 16. Default is no block averaging. Crop boxes are still specified in original image pixel coordinates. |
|''--land [land_mask_file_name]'' | Automatically generates the land mask from data in the file [land_mask_file_name]. There is a [[user:fileformats:landmask|special format for the land mask file]] that needs to be followed. The file used for this is usually called canada_gshhs.bin.|
|''--crop [colmin] [rowmin] [colmax] [rowmax]'' | Crops the data output to a specified region.''%%[colmin] [rowmin] [colmax] [rowmax]%%'' specifies the bounding box. More than one''%%--crop%%'' specified will result in more than one sub-image. Default is the entire image. |
|''--cropfile [crop_file_name]'' | Uses the specified text file to define bounding boxes. One bounding box is specified per line. The format for each box is the same as in ''%%--crop%%''. |
|''--cclamp [min] [max]'' | Co-pol (e.g. HH, VV) sigma0 between [min, max] will be mapped to the full dynamic range of the output digital numbers ([0, 255] for 8-bit, [0,65535] for 16-bit). Values outside of [min, max] will be clipped. |
|''--xclamp [min] [max]'' | Cross-pol (e.g. HV, VH) sigma0 between [min, max] will be mapped to the full dynamic range of the output digital numbers ([0, 255] for 8-bit, [0,65535] for 16-bit). Values outside of [min, max] will be clipped. |
|''--info'' | Simply prints information about the R2 data product. No conversions are done. Only R2DataDir is needed, other options ignored. |


## Usage Examples

To convert the entire image: 
 
<code>
calibrateR2 ./ ./ 
</code>
 
To perform a 2 x 2 pixel block average in order to reduce the size of the image: 
 
<code>
calibrateR2 --blockaverage 2 ./ ./ 
</code>
 
To extract a specific subimage (e.g. rectangle from pixel (100, 100) to pixel (500,500)):  

<code>
calibrateR2 --crop 100 100 500 500 ./ ./ 
</code>

More than one crop can be specified, there will be multiple .BIL files in that case. 

To adjust the range of sigma0 values that are mapped to the full range of the output 
image data type (e.g. cross-pol (xclamp) and co-pol (cclamp) in the output will show [-
35, -5] dB):

<code>
calibrateR2 --xclamp -35 -5 --cclamp -35 -5 ./ ./ 
</code>
 
The options above can be combined. More options are available simply by typing: 

<code>
calibrateR2 
</code>
 
Once calibrateR2 runs, a .BIL file will be created that can be read into MAGIC. 
 
Block averaging (2x2 up to 8x8) is recommended if the program runs out of memory or if 
segmentation is too slow.