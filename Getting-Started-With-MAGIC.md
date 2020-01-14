## Installation

* Double-click Smagic.exe to start.

* If MAGIC fails to run, you may need to install some dependencies from Microsoft. Because MAGIC is actively being developed, the files you need to install can change more frequently than this page can be updated. Therefore, this information should have been provided to you when you received the MAGIC distribution. If it was not, contact the person responsible for distributing MAGIC to you and ask. If you downloaded MAGIC from the [[user:magic:download|download]] page, check there first.

## GUI Video Tutorials 

See the [[this>../www_files/magic_video_tutorials.zip|video tutorials]] to get started with the GUI (you may need to install the [[http://www.xvid.org/|XVid codec]] to view them).

## Running A Segmentation 

* If working with RADARSAT-1 and RADARSAT-2 data, calibrate it with [[user:calibrateR1|calibrateR1]] (R-1) or [[user:calibrateR2|calibrateR2]] (R-2) first.
* Start Smagic.exe. Simply select a file to open ([[user:fileformats:bil_format|.BIL]], .GIS, LAN, PNG, JPG, BMP, TIFF formats are all supported), a processing mode (S, C, A, N buttons) and a segmentation routine ([[user:algorithms:irgs|IRGS]] is recommended).

The processing modes are:

| Mode | Explanation |
|-------------|-------------|
| S - Single polygon mode | Segments a single polygon from a Canadian Ice Service chart |
| C - Custom polygon | Lets you draw your own region of interest to segment.|
| A - All polygon | Processes all polygons in a Canadian Ice Service chart. |
| N - Process whole image (N – "no polygon") | Segments the entire image. | 

When you have selected IRGS (Segmentation -> MRF Based -> IRGS), a [[user:algorithms:irgs#parameters|parameter dialog box]] will appear allowing you to adjust the parameters of the segmentation. There are only two parameters that are normally adjusted in IRGS:

| Parameter | Effect |
|-------------|-------------|
| Number of clusters | Number of classes for segmentation: the image will be segmented into this many classes. |
| [[user:algorithms:irgs#parameters|Beta1]] | Also called [[user:algorithms:irgs#parameters|c1]], this controls the degree of smoothing in the final segmentation. Larger values here lead to smoother results. A useful range is between 1 and 5 but feel free to experiment with larger and smaller values. |

== Saving Segmentation Results ==

Segmentation results can be saved by the appropriate menu item or clicking the appropriate toolbar button. MAGIC will save to the same directory as the image file that you opened but it will create a separate subdirectory for the segmentation result:

<code><pre>
[ImageName]_Result/Result_###
</code></pre>

The ''###'' digits are incremented for each segmentation result you save for the same image (perhaps with different settings, different custom polygon points, etc.). Additional ''Result_###'' directories are created each time you save these results.

Within the Result directories will be several files:

| File | Purpose |
|-------------|-------------|
|''Result_###.bmp'' or ''Result_###.gis'' or ''Result_###.bil''| An image file containing the segmentation result. Segments are numbered consecutively from 0. The image format used for the segmentation result can be selected by editing the [[user:magic:defconfig.xml|Defconfig.xml Configuration File]].|
|''Result_###_mask.bmp''| An image file containing the segmentation mask. The mask is binary: 0 or 1, which indicates the portion of the image was used for segmentation (which will be 1).|
|''Result_###_class_stats.xml''| Class statistics for each segment in the segmentation. |
|''Result_###_config.xml''| The parameters used for segmentation. |
|''Result_###_custompoints.xml''| For custom polygon segmentations, this lists the points of the custom polygon used in image raster coordinates. This file is absent when the processing mode is not Custom Polygon.|

## Colour Changing

After performing segmentation, you can change the colour by selecting the "Change Colour" menu item listed under "Tools". The legend on the right of the image must be displayed for this functionality to work. Shortcuts also exist by using "Ctrl + number" where the number corresponds to the order displayed in the legend. When performing segmentation results using all polygons, after gluing the user should unselelct (double click outside of the image) before trying to change the colour. Before gluing when using all polygon mode, a polygon must be selected to change its colours.