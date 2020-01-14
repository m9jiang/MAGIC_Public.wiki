<!-- BIL File Format -->

The BIL file format is the standard raster format used by MAGIC. It is a simple binary file with data stored in band interleaved by line (BIL) order. E.g. for a 2-band image: store the binary data like ''(line 1 of band 1) (line 1 of band 2) (line 2 of band 1) (line 2 of band 2) . . .''

## ASCII Header 

The BIL file format is a generic GIS format used in programs like ENVI. The BIL file is accompanied by an ASCII header that indicates how to read the file. This also makes it possible to read raw binary data as long as you supply an appropriate header.

Example header:
<code><pre>
ENVI
description = {
  Calibrated sigma0 }
samples = 5264
lines = 5011
bands = 2
header offset = 0
file type = ENVI Standard
data type = 1
interleave = BIL
byte order = 0
pixel size = {1, 1, units=Meters}
data gains = {
  0.117647, 0.117647}
data offsets = {
  -35, -35}
default stretch = 0 255 linear
band names = {
  HH, HV}
</code></pre>

Explanation of terms:

| Name   | Purpose |
|-------------|-------------|
| ENVI | Standard ENVI header. |
| description | String describing the file. |
| samples | Number of pixels across a line |
| lines | Number of Lines |
| bands | Number of Bands |
| header offset | Number of bytes from the start of the file where the raster data begins. Sometimes binary files have headers that need to be skipped. |
| file type | Type of file; MAGIC supports ''ENVI Standard''|
| data type | Indicates the type of data for each pixel. <br> 1 = 8-bit integer <br> 2 = 16-bit integer <br> 3 = 32-bit integer <br> 4 = 32-bit float <br> 5 = 64-bit double <br> 6 = 2 x 32-bit complex (Unsupported) <br> 9 = 2 x 64-bit complex (Unsupported) <br> 12 = 16-bit unsigned integer <br> 13 = 32-bit unsigned integer <br> 14 = 64-bit signed integer <br> 14 = 64-bit unsigned integer |
| interleave | Indicates band interleave type. While programs like [[user:calibrateR1|calibrateR1]] and [[user:calibrateR2|calibrateR2]] save in BIL (band interleave by line) format, MAGIC can also read BSQ (band sequential) and BIP (band interleave by pixel). |
| byte order | Byte order that the file stores values in. <br> 0 = little endian <br> 1 = big endian |
| pixel size | Pixel size with units. Leave them as ''{1, 1, units=Meters}''. |
| data gains | For each band, a gain value that can be used to convert the DN back to whatever original units the data was (e.g. when calibrating, the sigma0 in dB is converted to a DN, use this to recover dB). The equation to use is ''original units = DN * gain + offset''|
| data offsets | For each band, an offset value that can be used to convert the DN back to whatever original units the data was (e.g. when calibrating, the sigma0 in dB is converted to a DN, use this to recover dB). The equation to use is ''original units = DN * gain + offset''|
| default stretch | 3 values: [min] [max] linear <br> [min] is the minimum DN value in the file, [max] is the maximum DN value and 'linear' is the only supported stretch method. MAGIC uses these values to linearly stretch the file values to [0, 255] for display. |
| band names | Name of each band in the file. |