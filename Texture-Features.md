MAGIC is able to extract GLCM and Gabor texture features from scenes.  The resulting features are 32 bit floating point and are saved as .bil and .csv formats automatically in the Features folder.  A .bmp is also generated which linearly stretches the feature outputs to [0,255] for viewing purposes.  When viewed in MAGIC all feature images are also stretched to [0,255], but when available the floating point data is used for processing.

## GLCM
GLCM stands for Grey-Level Co-occurrence Matrix and is designed to extract various texture measures from images which is used to faciliate segmentation and classification of complex scenes.  Seminal work on this topic is by [Haralick et. al.](#jump1).  The following paper shows empirical results for common GLCM parameters: [Clausi](#jump2).

| Parameter | Explanation |
|-------------|-------------|
|Texture Measures| Select between one or more GLCM texture measures to extract.  Exact formulas for each measure can be found in [Haralick et. al.](#jump1)
|Window Size| The size of the window in pixels for which the GLCP matrix is computed.|
|Grey level quantization| Quantization binning for source image before features are computed.|
|Inter-pixel distance| Pixel spacing used to identify pixel pairs|
|Isotropic/Anisotropic| The isotropic option creates direction invariant features by averaging over 0, 45, 90, and 135 degrees.  Anisotropic returns the four angles as separate feature images.|
|Padding| Enables the feature image to maintain the same dimensions as the source image by mirror padding the source image.|
|Normalization| Normalizes feature outputs to [0,1] based on theoretical statistical bounds. |

## Gabor
Gabor features capture local frequency information in a manner very similar to the human visual system.  The centre frequencies of the Gabor filters are specified in octaves which is done to ensure full coverage in the spatial-frequency domain with optimal feature independence.  This Gabor feature implementation is based on the following work: [Clausi et. al.](#jump3).

| Parameter | Explanation |
|-------------|-------------|
|Filterbank Angles | Angles for Gabor filters in the bank specified with a range and an increment. |
|Filterbank Frequencies | Frequencies of Gabor filters in the bank specified in octaves in the spatial-frequency domain.|
|Post filter spatial smoothing | Applies a Gaussian filter with a lambda scaling factor to the Gabor responses. |
|Post filter lambda | Scaling factor for post filter smoothing.|
|Only real component | Ignores imaginary component of Gabor filter in spatial-frequency domain.|
|Ignore DC component | Sets DC component to zero.|
|Unit Lambda ratio | Forces circular Gaussian component.|

## References

1. <span id="jump1">[Haralick, Robert M., Karthikeyan Shanmugam, and Its' Hak Dinstein. "Textural features for image classification." IEEE Transactions on systems, man, and cybernetics 6 (1973): 610-621.](https://ieeexplore.ieee.org/abstract/document/4309314)</span>
22. <span id="jump2">[Clausi, D. A., "An analysis of co-occurrence texture statistics as a function of grey level quantization", Canadian Journal of Remote Sensing, vol. 28, pp. 45 - 62, 2002. ](https://uwaterloo.ca/vision-image-processing-lab/sites/ca.vision-image-processing-lab/files/uploads/files/an_analysis_of_co-occurrence_texture_statistics_as_a_function_of_grey_level_quantization.pdf)</span>
3. <span id="jump3">[Clausi, D. A., and E. Jernigan, "Designing Gabor filters for optimal texture separability", Pattern Recognition, vol. 33, pp. 1835 - 1849, 2000.](https://uwaterloo.ca/vision-image-processing-lab/sites/ca.vision-image-processing-lab/files/uploads/files/designing_gabor_filters_for_optimal_texture_separability.pdf)</span>