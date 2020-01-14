<!-- Download Latest MAGIC Release -->

<span style="color:red">This document is out of date!!!</span>

Be sure to read the documentation at [[user:magic:gettingstarted|Getting Started With MAGIC]] and [[user:start|MAGIC User Portal]] prior to running MAGIC.

##MAGIC v3
MAGIC has migrated explicitly to x64 bit systems.

## Download
[[this>../www_files/MAGIC 3.1 Public.zip|MAGIC 3.1 Public]]

Miscellaneous Scripts: 
[[this>../www_files/Miscellaneous Scripts.zip|Scripts]]

The internal release of MAGIC 3.0 can be found on the front page of the internal wiki: [[internal:start|MAGIC Internal Portal]].  This version has several experimental features (autopolygon, SVM) that are not stable enough for a public release.

=== Dependencies ===
[[http://www.microsoft.com/en-ca/download/details.aspx?id=30653|Microsoft .NET Framework 4.5]]




## MAGIC 2.0 

[[#new_features|New Features]]

[[#bug_fixes|Bug Fixes]]

### Download

[[this>../www_files/magic2.zip|MAGIC 2.0]] : Users should usually download this version. Password to open the file is **2magic2**

[[this>../www_files/magic2_evalmode.zip|MAGIC 2.0 (Performance Evaluation)]] : Special version for research partners who are participating in the ice chart validation endeavour. Password is available on request.

If you wish to verify the integrity of the file you downloaded, you can use a [[http://en.wikipedia.org/wiki/Md5sum|md5sum]] tool (such as [[http://support.microsoft.com/kb/841290|Microsoft's File Checksum Integrity Verifier]]) to calculate the checksum. The values for the above files are:


| File | md5sum |
|-------------|-------------|
|magic2.zip|d7532c6227373f811508220ef0daba62|
|magic2_evalmode.zip|217fc095f9dbe62caed4e70218052fa7|

=== Dependencies Needed For This Release ===

You may not need to install these (they might be installed already) but if MAGIC does not run, download and install them.

=== 32-bit ===

[[http://www.microsoft.com/downloads/details.aspx?familyid=200B2FD9-AE1A-4A14-984D-389C36F85647&displaylang=en|Microsoft Visual C++ 2005 SP1 Redistributable Package (x86)]]

[[http://www.microsoft.com/downloads/details.aspx?familyid=0856eacb-4362-4b0d-8edd-aab15c5e04f5&displaylang=en|Microsoft .NET Framework Version 2.0 Redistributable Package (x86)]]

=== 64-bit ===

If you are using Windows 7 64-bit, you should not have to install anything. If you do not have Windows 7 or it does not work, try:

[[http://www.microsoft.com/downloads/details.aspx?FamilyID=eb4ebe2d-33c0-4a47-9dd4-b9a6d7bd44da&displaylang=en|Microsoft Visual C++ 2005 SP1 Redistributable Package (x64)]]

[[http://www.microsoft.com/downloads/details.aspx?familyid=B44A0000-ACF8-4FA1-AFFB-40E78D788B00&displaylang=en|Microsoft .NET Framework Version 2.0 Redistributable Package (x64)]]

## New Features

  * Multivariate processing is available for all segmentation methods
  * Additional segmentation methods available: CMLL, VMLL, K-means and GMM
  * Optimizations make segmentation from the GUI much faster than previous versions (up to twice as fast, although cases of a six times increase in speed have been observed).
  * True color image loading as multivariate image for BMP, JPG, TIF and PNG formats
  * Supports reading of additional image formats: .GIS / .LAN format and binary format with ENVI-type header (all data types except for complex data).
  * Segmentation class statistics (mean, covariance and pixel counts) are now saved as a seperate XML file when segmentation results are saved.
  * Segmentation results can optionally be saved in .GIS / .LAN, binary format with ENVI-type header or .BMP format by changing [[user:magic:defconfig.xml|defconfig.xml]].
  * 16-bit, 32-bit integer or floating point data can be loaded in [[user:fileformats:bil_format|BIL File Format]]. Read the BIL format document to see how to get these data to scale properly for display by setting **default stretch**.
  * 64-bit version is now available to take advantage of more than 2GB of memory. This requires a 64-bit operating system.
  * [[user:calibrater2|CalibrateR2]] has been added to calibrate RADARSAT-2 data. Type calibrateR2 at the command line to see usage instructions.
  * Calibration programs now output binary files with ENVI-type headers (see [[user:fileformats:bil_format|BIL File Format]]); this supports default stretch for proper display and also gain and offset values to recover sigma0 from DN.
  * Calibration programs now support block averaging to downsample images.

## Bug Fixes

  * Custom polygon with points outside image are now clipped to the image border instead of being distorted.
  * Clipping algorithm for polygon rasterization has been added to reduce the appearance of strange ice chart polygons at the image edges.
  * Triangles can now be specified as custom polygons (originally only polygons with four or more points could be used).
  * The overlay opacity controls have been reworked to be consistent with other image editing programs.
  * Segmentation with more than 10 classes now works without crashing.
  * Images or polygons with too few pixels can now be segmented without hanging the application.
  * Several crashes have been resolved.
  * Some memory leaks have been fixed.
  * Loading saved segmentation results uses less memory than before, reducing the chances of running out of memory.
  * Segmentation parameter dialog box now uses the correct initialization methods specified by the user.
  * Egg code reading has been improved to support more WMO valid egg code cases.
  * Zoom In / Zoom Out tool tips have been fixed.
  * Zoom buttons zoom to the center of the image display, eliminating image jumping when the buttons are used.
  * A crash when double clicking outside the image area has been fixed.
  * Scenes with polygon numbers greater than 255 now load correctly although with increased memory usage.