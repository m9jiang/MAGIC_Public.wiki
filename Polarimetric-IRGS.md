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

