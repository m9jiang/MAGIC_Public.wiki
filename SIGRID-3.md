<!-- SIGRID-3 -->

Click [[user:shapefiles|here]] for shapefile input and output functionality. The following procedure should not be needed anymore. In the case that both a .txt file and a shapefile exist that share a name with the image, the shapefile will be read.

The SIGRID-3 vector mapping specification has succeeded the traditional ASCII egg code format that MAGIC utilizes.  Unfortunately MAGIC cannot yet read SIGRID-3 files, but a script is provided to convert SIGRID-3 files to the ASCII format.  The script, written in MATLAB, called sigrid3_to_ascii.m is located in the MAGIC repository under the folder Miscellaneous Scripts.  
To view the vector data from the sigrid3_to_ascii.m script several requirements must be met:
#the resulting .txt file must be moved to the image folder and renamed to '[image_name].txt'
#the image must be in .bil format
#a georeferencing .gcp file named '[image_name].gcp' must exist in the image directory (if this file doesn't exist it can be generated using the [[user:calibrater2|CalibrateR2]] utility from RADARSAT-2 source files)
Once these requirements are met the vector data should be automatically loaded when the .bil file is opened in MAGIC.

SIGRID-3 specification as of 2006: [[http://nsidc.org/data/docs/noaa/g02171_CIS_seaice_regional/documents/CIS_SIGRID3_Implementation.pdf|CIS_SIGRID3_Implementation.pdf]]