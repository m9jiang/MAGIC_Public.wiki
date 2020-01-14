<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=default"></script>


Polarimetric IRGS (PolarIRGS) is the extension of IRGS to polarimetric data. Currently PolarIRGS supports polarimetric data in the form of 3 x 3 complex covariance matrices. PolarIRGS can be accessed via the PolarIRGS.exe executable or in the MAGIC GUI via Segmentation -> MRF Based -> Polarimetric IRGS.

## File Format

Polarimetric data may need to be converted first before being input into PolarIRGS. The http://envisat.esa.int/polsarpro/|PolSARPro program from the European Space Agency can help with this. See [[#using_polsarpro_to_convert_data|Using PolSARPro to Convert Data]].

PolarIRGS requires data input with at least 9 bands. Each band corresponds to a real or imaginary component of an entry in a complex Hermitian matrix (usually a polarimetric covariance matrix). Each 9-band pixel represents one covariance matrix. The component of the matrix that each band corresponds to in a matrix C is as follows:

| Band | Data |
|------|---------|
| 1 | C11 |
| 2 | Re(C12) |
| 3 | C22 |
| 4 | Re(C13) |
| 5 | Re(C23) |
| 6 | C33 |
| 7 | Im(C12) |
| 8 | Im(C13) |
| 9 | Im(C23) |

Note that the diagonal elements of the Hermitian covariance matrix C are always real numbers.

For now, PolarIRGS does not perform polarimetric decompositions that give **H** and **Alpha** (entropy and alpha angle, respectively). There are several options that require pre-computed H and Alpha bands to be supplied as the 10th and 11th bands, respectively. In such cases, the floating point bands that must be supplied are:

| Band | Data |
|------|---------|
| 1 | C11 |
| 2 | Re(C12) |
| 3 | C22 |
| 4 | Re(C13) |
| 5 | Re(C23) |
| 6 | C33 |
| 7 | Im(C12) |
| 8 | Im(C13) |
| 9 | Im(C23) |
| 10 | H |
| 11 | Alpha |

The bands must be supplied in the order above.

In the MAGIC GUI, you need to load a //floating point// BIL file with 9 bands (or 11 bands if using pre-computed H-Alpha). 

In PolarIRGS.exe you need to supply a text file **BASENAME_img.txt** where each line contains the name of a BIL file containing floating point data. The total number of bands for all BIL files specified must add up to at least 9 bands. PolarIRGS.exe reads each BIL file specified in order and stacks up the bands from all files in sequential order.

Sample BASENAME_img.txt that specifies one BIL file with 9 bands:

<pre><code>
9band.bil
</code></pre>

Sample BASENAME_img.txt that specifies 9 BIL files with 1 band each:

<pre><code>
C11_real.bil<br>
C12_real.bil<br>
C22_real.bil<br>
C13_real.bil<br>
C23_real.bil<br>
C33_real.bil<br>
C12_imag.bil<br>
C13_imag.bil<br>
C23_imag.bil
</code></pre>

Again, if you wish to use H-Alpha, you will need to ensure that you supply 11 bands.

## PolarIRGS.exe

The command line for PolarIRGS.exe is as follows:

<pre><code>
polarIRGS.exe -f BASENAME -c CLASSNUM [options]
</code></pre>

| Option | Explanation |
|-------------|-------------|
|-f BASENAME|Specifies the text file that points to the BIL file(s) you want to use. Note that the text file is named ''BASENAME_img.txt''. You should enter only the BASENAME part.|
|-c CLASSNUM|Number of segmentation classes|
|-i ITERNUM|Optional. Number of IRGS iterations to use. Default is 100.|
|-k PENALTYPARAM|Optional. Edge strength penalty K. Default is 1.1.|
|-c1 C1|Optional. Sets C1 parameter. Default is 3.|
|-c2 C2|Optional. Sets C2 parameter. Default is 0.4.|
|-mask MASKFILENAME|Optional. BMP file to use as mask. Pixels with value other than 255 are ignored. If not specified, all pixels are used.|
|-maskvalue MASKVALUE|Optional. When -mask is specified, pixels with values in the mask image other than MASKVALUE are ignored. Default is 255.|
|-savegrad|Optional. When specified, saves a gradient image.|
|-savews|Optional. When specified, saves watershed map.|
|-gradfeat GRADFEAT|Optional. Specifies feature set to use for gradient calculation. GRADFEAT values: <br><br> 1 = [20logHH, 20logHV, 20logVV] (Sinclair decomposition) <br> 2 = [10log(0.5*|HH+VV|^2), 10log(0.5*|HH-VV|^2), 10log(2*|HV|^2)] (Pauli decomposition)%% <br> 3 = [H Alpha]|
|-initfeat INITFEAT|Optional. Specifies feature set / method to use for initialization. INITFEAT values: <br><br> 0 = Random Region Labels <br> 1 = K-means on Sinclair decomposition <br> 2 = K-means on Pauli decomposition <br> 3 = Wishart K-means on covariance matrices seeded by random labels <br> 4 = Wishart K-means on covariance matrices seeded by K-means on Sinclair decomposition <br> 5 = Wishart K-means on covariance matrices seeded by K-means on Pauli decomposition <br> 6 = K-means on H-Alpha decomposition <br> 7 = Wishart K-means on covariance matrices seeded by K-means on H-Alpha decomposition|

Whenever GRADFEAT = 3 or INITFEAT = 6 or 7, then 11 bands must be supplied to the program.

## MAGIC GUI
Load a 9-band (or 11-band, if using pre-computed H-Alpha) BIL file and then use Segmentation -> MRF Based -> Polarimetric IRGS. The parameters are essentially the same as for PolarIRGS.exe but there are some additional ones here (to keep it consistent with IRGS in the MAGIC GUI):

| Parameter | Explanation |
|-------------|-------------|
|Number of clusters|Number of segmentation classes|
|IRGS Iterations|Number of IRGS iterations to use.|
|Beta1 (C1)|Sets C1 parameter. As with IRGS, larger C1 leads to smoother results.|
|Beta2 (C2)|Sets C2 parameter.|
|Gradient Feature|Specifies feature set to use for gradient calculation. Sinclair = [20logHH, 20logHV, 20logVV] \\ %% Pauli = [10log(0.5*|HH+VV|^2), 10log(0.5*|HH-VV|^2), 10log(2*|HV|^2)] %% \\ H-Alpha = [H Alpha]|
|Init Method|Optional. Specifies feature set / method to use for initialization. \\ \\ Rand = Random Region Labels \\ Sinclair KM = K-means on Sinclair decomposition \\ Pauli KM = K-means on Pauli decomposition \\ Wishart KM = Wishart K-means on covariance matrices seeded by random labels \\ Sinclair-Wishart KM = Wishart K-means on covariance matrices seeded by K-means on Sinclair decomposition \\ Pauli-Wishart KM = Wishart K-means on covariance matrices seeded by K-means on Pauli decomposition \\ H-Alpha KM = K-means on H-Alpha decomposition \\ H-Alpha-Wishart = Wishart K-means on covariance matrices seeded by K-means on H-Alpha decomposition|
|Init Iterations|Number of iterations initializations are run during the beginning phase where the best initialization is to be selected.|
|Init Runs|Number of initializations to test before choosing the best initialization.|
|Init Converge Iterations|Once the best initialization is chosen, then run the initialization method for this number of further iterations to get a refined result.|
|Init Stop Ratio|At each iteration of initialization, the total energy based on the initialization distance measure will change. This ratio is a stopping criteria. When the change in energy, as a fraction of the total energy of the previous iteration, is less the stop ratio, then the initialization method will stop iterating.|

## Using PolSARPro to Convert Data
Download and install [[http://envisat.esa.int/polsarpro/|PolSARPro]] from the European Space Agency. Run the program.

PolSARPro requires that you know what type of data you are trying to import, so be sure to gather this information first. 

## Flevoland Sample Data
This example is for the [[http://envisat.esa.int/polsarpro/datasets.html|Flevoland AirSAR data set]] that is available from the ESA website. The imagery is in compressed Stokes matrix format, so it must be converted to covariance matrix representation before it can be used in PolarIRGS. 

- Click the PolSARPro button on the toolbar. Do not click the buttons corresponding to the sensors, doing so causes subsequent steps to have fewer options for data conversion.
  - Import -> Airborne Sensors -> AirSAR
  - Select AirSAR processor version that created your data. For this example, v. 3.56.
  - The AirSAR Compressed Stokes Matrix data format is multi-look complex (MLC), so select that. This means the imagery has already been multi-looked, which is the only type of data supported by PolarIRGS.
  - Click the Folder icon next to AirSAR STK or %%CM####_c / l / p .dat%% Input Data File and select the FLEVOL.STK file that you extracted from the ESA website.
  - Click Read Header. Then read the reminder and press OK to dismiss it. Then press OK in the Input Data dialog.
  - Import -> Extract -> Full Resolution
  - Choose an Output Directory where you want to save the intermediate files. Leave the Init / End Row / Col settings at the full size of the image. Choose either T3 (coherency matrix) or C3 (covariance matrix) for Output Data Format. PolarIRGS can mathematically support both types of data, but only C3 has been tested.
  - Click Run. This will produce a number of single band .bin files in the output directory. These each have a .hdr file associated and are actually the same file format as the BIL files that MAGIC uses. Thus, you can immediately use these files in PolarIRGS.exe (just specify the .bin file in the BASENAME_img.txt file - the files do not have to have .bil as the extension).
  -  If you want to produce H-Alpha, then go to Process -> %%[C3]%% -> Single Data Set -> H / A / Alpha -> Decomposition Parameters.
  - Select Alpha and Entropy (H) and set Window Size to 1. Make sure BMP is deselected. Make sure the output director is correct and then click Run. This will produce alpha.bin and entropy.bin. These again can be directly put into PolarIRGS.exe by including them in the BASENAME_img.txt file.

## RADARSAT 2 Data

These instructions are to be used for converting RADARSAT 2 quad-band data for use with MAGIC.  They are similar to the sample Flevoland data but there are a few key differences.  

  - Click the PolSARPro button on the left end of the toolbar and select "Single Data Set." Do not click the buttons corresponding to various sensors. 
  - Select "Import -> Spaceborne Sensors -> Radarsat2 -> Quad - Pol"
  - Choose the desired output directory and select the "product.xml" file as the SAR Product File
  - Click "Read Header"
  - Enter the 4 image files that represent the 4 polarizations (s11 = HH, s12 = HV, s21 = VH, s22 = VV) and press OK.
  - Select "Import -> Extract -> Full Resolution"
  - Select the Output Directory.  PolarSARPro will automatically add a trailing folder to the output based on the type of data chosen. (e.g. T3, C3, S2 etc.)
  - Select "Full Resolution" and then choose C3 as the Output Data Format. As mentioned above, T3 may also work, but has not been tested.  
  - Click "Run" to produce 9 .bin files and 9 .hdr files one for each element of the matrix.  See the instructions below for combining these files into single .bil file for use with MAGIC.  
  -  If you want to produce H-Alpha, then go to "Process -> %%[C3]%% -> Single Data Set -> H / A / Alpha -> Decomposition Parameters".
  - Select Alpha and Entropy (H) and set Window Size to 1. Make sure BMP is deselected. Make sure the output director is correct and then click Run. This will produce alpha.bin and entropy.bin. 

  ## Producing a multiband "BIL" file:

 To produce a multiband binary file that is supported by the MAGIC GUI, you will need to concatenate the .bin files. The output of this is not a true "BIL" file (which stands for Band Interleaved by Line). Instead, it is Band Sequential. However, for simplificity we will keep calling it a BIL file. To concatenate the .bin files, you have two options: either use Cygwin and use the **cat** command or use Windows command prompt and use **copy**. 

 ## Using cat
 If you have Cygwin, then open up a Bash prompt and go to the output directory with all your .bin files. Then do the following:

<pre><code>
cat C11.bin C12_real.bin C22.bin C13_real.bin C23_real.bin C33.bin C12_imag.bin C13_imag.bin C23_imag.bin > flevoland.bil
</code></pre>

This will create a flevoland.bil which contains the 9 bands in the correct order.

To include entropy.bin and alpha.bin:

<pre><code>
cat C11.bin C12_real.bin C22.bin C13_real.bin C23_real.bin C33.bin C12_imag.bin C13_imag.bin C23_imag.bin entropy.bin alpha.bin > flevoland.bil
</code></pre>

## Using copy

Open a Windows Command Prompt and go to the output directory with your .bin files. Then enter the following command:

<pre><code>
copy /y /b C11.bin +C12_real.bin +C22.bin +C13_real.bin +C23_real.bin +C33.bin +C12_imag.bin +C13_imag.bin +C23_imag.bin flevoland.bil
</code></pre>

This will create a flevoland.bil which contains the 9 bands in the correct order.

<pre><code>
copy /y /b C11.bin +C12_real.bin +C22.bin +C13_real.bin +C23_real.bin +C33.bin +C12_imag.bin +C13_imag.bin +C23_imag.bin +entropy.bin +alpha.bin flevoland.bil
</code></pre>

## Create HDR file

Now you need to create a header file (.hdr) that describes the data. Copy any header file .hdr that is currently in the directory and rename it **flevoland.hdr**
Then, edit it to look like:

<pre><code>
ENVI
description = {
PolSARpro File Imported to ENVI}
samples = 1024
lines   = 750
bands   = 9
header offset = 0
file type = ENVI Standard
data type = 4
interleave = bsq
sensor type = Unknown
byte order = 0
band names = {
C11, C12_real, C22, C13_real, C23_real, C33, C12_imag, C13_imag, C23_imag}
</code></pre>

Note that interleave must be **bsq** and bands is **9**. Both cat and copy concatenate the files one band after another, which is BSQ interleave. The band names is optional, you can delete the entire entry if you do not wish to type in the names one by one. Of course, if your file has the H-Alpha bands, then bands is 11:

<pre><code>
ENVI
description = {
PolSARpro File Imported to ENVI}
samples = 1024
lines   = 750
bands   = 11
header offset = 0
file type = ENVI Standard
data type = 4
interleave = bsq
sensor type = Unknown
byte order = 0
band names = {
C11, C12_real, C22, C13_real, C23_real, C33, C12_imag, C13_imag, C23_imag, H, alpha}
</code></pre>


You may need to add a default stretch element to the .hdr file to allow MAGIC to properly display the image on the screen when using data from RADARSAT2.  The values stored in the .bil file are often quite small << 1.  Adding to the header: 
<pre><code>
default stretch = 0 0.1 linear
</code></pre>

allows MAGIC to scale the values between 0 and 0.1 rather than 0 and 255.  If the scale is incorrect, you may see an all white or all dark image. 