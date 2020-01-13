The  IRGS+SVM  algorithm  is  a  classification  method  in  MAGIC  for  discriminating  between  ice  and  water using dual polarization RADARSAT-2 scenes. More info can be found here [<sup>1</sup>](#jump1) [<sup>2</sup>](#jump2)

## Requirements

* RADARSAT-2 scene
    * scanSAR Wide
    * HH and HV polarizations
    * processor level noise subtracted by MDA
    * ICE LUT and ICE2 LUT applied
    * associated product files (product.xml, additional LUTs)
* svm model file usually named SVM_LOO_model.svm

### Preprocessing

Preprocess the RADARSAT-2 scene based on the instructions here: [Image Preprocessing](). The following files should all exist in the same folder before proceeding:
* dualpol.lan (contains 4 by 4 downsampled HH and HV polarization rasters)
* dualpol_landmask.bmp
* SVM_LOO_model.svm

A scene already processed for use with IRGS+SVM can be downloaded from the Sample Scenes page (themedium sample).

## Procedure

1. Run SMAGIC.exe
2. Open dualpol.lan file
3. Select 'Yes' for popup about GCPs
4. Select Band1 as the source image (this represents the HV pol)
5. Create a coarse segmentation using Glocal:
    1. Select  menu  item  Segmentation/Classification  →Glocal→Create  Autopolygons→Watershed-based
    2. Enter 12 for both horizontal and vertical 
    3. Click 'OK'
    4. Wait a few seconds to generate the coarse watershed segmentation
6.  Set the number of desired classes per polygon:
    1. Select Segmentation/Classification →Glocal→Set Global Labels
    2. Select 4
    3. Click 'OK'
7. Segment each polygon:
    1. Select Segmentation/Classification → Glocal→Segment Polygons and Save To Glue Later
    2. Select 'Visible Image'
    3. Click 'OK'
    4. Wait until each polygon is segmented (~2-4 minutes)
8. Click 'SaveResult' button on toolbar (if new image, should save to Result_001)
9. Glue the polygons:
    1. Select Segmentation/Classification → Glocal→Glue Previous Segmentation
    2. Select 'Glue'
    3. Select 'Visible Image'
    4. Set 'Cluster' to 6
    5. Click 'OK'
    6. Wait ~10 sec for result
10. Click 'SaveResult' button on toolbar (note: name of result should be Result_002)
11. Run IRGS+SVM:
    1. Select Labeling →Ice/Water Labeling→IRGS region-based Labeling
    2. Select 'Boundary Result' as saved result in previous step (should be Result_002)
    3. Select 'Gaussian Input' as 'Band1'
    4. Select 'Labeling Method' as 'SVM_model'
    5. Click 'Label'
    6. Wait ~20 min for ice-water result
12. Click 'SaveResult' button on toolbar
13. Click 'PolygonOnOff' on toolbar
14. Select File→Save Image with Overlays to save BMP version of final ice-water classification

## References

1. <span id="jump1">[Leigh, S., Z. Wang, and D. A. Clausi, "Automated ice-water classification using dual polarization SAR satellite imagery", IEEE Transactions on Geoscience and Remote Sensing, 2014.](https://uwaterloo.ca/vision-image-processing-lab/sites/ca.vision-image-processing-lab/files/uploads/files/manuscript_two_column.pdf)</span>
2. <span id="jump2">[Leigh, S., "Automated Ice-Water Classification using Dual Polarization SAR Imagery", Department of Systems Design Engineering, Waterloo, ON, Canada, University of Waterloo, pp. 110, 2013.](https://uwspace.uwaterloo.ca/handle/10012/7706) </span>