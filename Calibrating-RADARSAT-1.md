<!-- Calibrating RADARSAT1 -->

No image preprocessing is required for RADARSAT-1 products anymore. Click [[user:radarsat|here]] for more information on using RADARSAT-1 products. To perform downsampling or to convert the values in the file to sigma0, preprocessing must still be done.

CalibrateR1 reads the RADARSAT-1 product files and converts to a format that MAGIC can read ([[user:fileformats:bil_format|BIL file format]]). The program will convert the values in the file to sigma0.

## Instructions

Make sure calibrateR1 is on the system path or place the calibrateR1.exe file in the folder containing the R1 product that you wish to calibrate (i.e. a folder with the R1_YYMMDD_HHmmss.sarl.avg, R1_YYMMDD_HHmmss_.sart.avg, R1_YYMMDD_HHmmss_01f.sard.avg  ).

Then run calibrateR1 from the commandline with the appropriate options.
<code><pre>
calibrateR1 YYMMDD HHmmss gcplines [options]
</code></pre>

##  Options

| Option   | Explanation |
|-------------|-------------|
| YYMMDD | Specifies the date of the file. Must match the date string in the file name.|
| HHmmss | Specifies the date of the file. Must match the date string in the file name. |
| gcplines | Number of GCP lines to save in the output file. This is the number of geolocation points that will be computed and stored. Recommended is 300. |
| -r | Optional. If specified, this will output raw Digital Numbers rather than converting to sigma0. Use this if you want to use data with the product look up table applied. |
|-land [land_mask_file_name] | Automatically generates the land mask from data in the file [land_mask_file_name]. There is a [[user:fileformats:landmask|special format for the land mask file]] that needs to be followed. |
| -ba [blocksize] | Optional. Sets block size for block averaging of image. 2 = 2x2, 4 = 4x4. Default is no block averaging. |

## Usage Examples

To convert an image:
<code><pre>
./calibrateR1.exe 030318 215011 300
</code></pre>
 
To perform a 2 x 2 pixel block average in order to reduce the size of the image: 
<code><pre>
./calibrateR1.exe 030318 215011 300 -ba 2
</code></pre>
 
Once calibrateR1 runs, a .BIL file will be created that can be read into MAGIC. 
 
Block averaging is recommended if the program runs out of memory or if segmentation is too slow.