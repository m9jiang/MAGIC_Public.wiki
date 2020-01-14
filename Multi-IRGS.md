MultiIRGS is the commandline version of the IRGS segmentation algorithm used in MAGIC. Because it is primarily used for internal research and experimentation, the program's method of operation is more complicated than the MAGIC GUI and can seem a bit counterintuitive at times but this document will explain the basics.

MultiIRGS only works on images; it does not handle polygons.

## Preparing Files For Use

After calibrating images to [[user:fileformats:bil_format|BIL format]], create a text file in the same directory as the BIL file named [basename]_img.txt, where [basename] is a unique name of your choice that will uniquely identify the final saved result. 

Edit the newly created text file and write the name of the .BIL file as the first line in it. For example, if your BIL file was named R2_11380101_113800.bil, then your file contains:
<code><pre>
R2_11380101_113800.bil
</code></pre>

MultiIRGS also supports input in 8-bit gray scale BMP format. Simply do the same thing with the BMP file name as the first line in [basename]_img.txt. If you have multiple BMPs corresponding to different bands of the same scene (each BMP must be 8-bit gray scale, and each BMP must be exactly the same size), simply enter one file name per line into [basename]_img.txt:
<code><pre>
R2_11380101_113800_HH.bmp
R2_11380101_113800_HV.bmp
</code></pre>

BIL files already support multiple bands in one file, so you do not need to do anything to make use of multi-band BIL files. Of course, it is also possible to specify multiple BIL files this way, as long as they all have the same pixel dimensions. The algorithm will simply stack all the bands up from the BIL files into one big multi-band feature space.

*The purpose of the text files is for research into multivariate algorithms. If you wanted to try different subsets of a certain feature set, it is easier to save each band as separate files and then specify using the text file which subset of bands to use rather than having to create many multi-band BIL files with redundant data.*

## Command Line Options
| Commandline Option   | Explanation |
|-------------|-------------|
|''-m [Merging Flag]''    | Required. Whether to perform region merging or not: when [Merging Flag] is 0, do not merge. When [Merging Flag] is 1, merge regions. Currently only ''%%-m 1%%'' is supported.|
|''-f [basename]''   |Required. This tells the program which [basename]_img.txt is to be used. The program reads the text file and loads the corresponding image file(s). Note that the _img.txt suffix is not to be specified here.   |
|''-c  [Number of classes]''|Required. Specifies number of classes / clusters to segment the image. |
|''-i [Number of iterations]''|Optional. Number of IRGS [[user:algorithms:irgs#parameters|outer iterations]]. Defaults to 100.  |
|''-c1 [Desired c1 value]''| Optional. Set the [[user:algorithms:irgs#parameters|c1]] value to use. Defaults to 3.      |
|''-c2 [Desired c2 value]''| Optional. Set the [[user:algorithms:irgs#parameters|c2]] value to use. Defaults to 0.4.      |
|''-mask [Mask file name]'' | Optional. Specifies the name of a 8-bit gray scale BMP file to be used as a mask. Pixels within the mask with a value of 255 (or whatever is specified with the ''-maskvalue'' option) will be included in the segmentation, other pixels are excluded. The mask BMP must be the same size as the main image. 

 Note: To minimize unnecessary memory use, you should ensure that the images are cropped to minimize the number of excluded pixels. |
|''-maskvalue [Value of pixels to be included]'' | Optional. When a mask is specified, this sets the value of pixels that will be included in the segmentation. Defaults to 255.|

## Output

When IRGS is finished, a file named [basename]Result.bmp will be created, which is the segmentation result.

## Example

If you have ''R2_11380101_113800_img.txt'' as the text file containing the image file name(s), and R2_11380101_113800_mask.bmp as a land mask, then you can run a 4 class segmentation by executing:
<code><pre>
multiIRGS.exe -m 1 -f R2_11380101_113800 -c 4 -mask R2_11380101_113800_mask.bmp
</code></pre>