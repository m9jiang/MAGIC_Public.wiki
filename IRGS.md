IRGS is the Iterative Region Growing With Semantics algorithm. It is the primary image segmentation algorithm used in MAGIC. The following diagram is a simple overview of how IRGS operates: 

## Parameters
IRGS has several parameters that you will need to be familiar with to use it. Normally you will only need to
adjust **Number of Clusters** and **Beta1**.
### Simulated Annealing Parameters
These were used for research and should be left alone.

| GUI Name | Command line name | Description |
|---------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Mode |  | This  adjusts  the  parameters  of  the  optimization  algorithm  that  IRGS  uses  to  find  the  optimal segmentation. Single Step causes the algorithm to use only one step at each iteration, while No Cooling fixes the temperature used for simulated annealing. |
| Initial |  | The temperature at which simulated annealing starts. |
| Iteration |  | Number of iterations if Single Step is not specified. |

### Iteration Parameters

| GUI Name | Command line name | Description |
|-----------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cluster | CLASSNUM | Number of clusters / classes (they are synonymous in IRGS) to use for segmentation. Set this to the desired number of classes you want. |
| Initial Ratio |  | Stopping criterion for initialization step. When the energy difference between two iterations of the initialization is smaller than this value times the previous energy, then it is time to stop. The smaller this is, the longer it takes initialization to terminate. |
| Iteration 1 |  | Number of iterations for the initialization method. Initialization methods like K-means are iterative; this sets the number of iterations to run to get an initial starting state. |
| Iteration 2 |  | Number of executions of the initialization method. The initialization method is executed this many times (each time running for Iteration 1 iterations); the program then chooses the initialization result with the lowest energy (the best initialization) to use. This is needed because initialization has to begin with random seeds and different seeds will produce different results (some better than others). |
| Iteration Final |  | Number of further iterations of the initialization method. After the best initialization result is chosen, the initialization method is allowed to run for this many iterations for further convergence. This final result is the initial starting state that is given to the first IRGS iteration. |
| Outer Iteration | ITERNUM | Number of IRGS iterations (labeling + region merging). |

## Beta Mode Parameters

| GUI Name | Command line name | Description |
|-----------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cluster |  | Method by which the Beta parameter is set. Beta controls the weight of the spatial context model, so higher<br>beta leads to smoother and more contiguous segmentations. <br><br>FIXED sets the beta value to be exactly equal to Beta1.<br><br>MLFIXED  estimates  the  appropriate  beta  at  each  IRGS  iteration  to  preserve  the  complexity  of  the  previous<br>intermediate segmentation result. In other words, at any given IRGS iteration, the algorithm looks at the result<br>of the step and chooses a beta that is statistically most likely to give the same level of detail.<br><br>MLFISH  combines  MLFIXED  with  an  adjustment  based  on  the  separability  of  classes  (as  measured  by  the<br>FISHER  criterion).  When  the  classes  are  highly  separable,  this  indicates  that  the  spatial  context  model  is  not<br>weighted  strongly  (i.e.  at  the  beginning  of  the  segmentation).  Thus,  beta  is  made  larger  to  drive  the<br>segmentation  towards  more  spatial  context  weighting.  When  the  separability  is  low,  then  the  spatial  context<br>model is weighted strongly, so the algorithm backs off on using the spatial context. |
| Beta1 | C1 | Allows  user  to  adjust  the  spatial  context  weighting.  This  serves  as  a  multiplier  to  the  algorithm  found  Beta (when using MLFIXED or MLFISH) or as the Beta itself (when using FIXED). Larger values lead to smoother and more contiguous results. Values between 1 and 10 are generally useful, with 3 or 5 being the most commonly used. |
| Beta2 | C2 | When MLFISH is used, adjusts the dependence of the Beta calculation on the separability. Values between 0.1 and 1 are reasonable but will have very little effect. Leave this alone in general. |

## Watershed Parameters

| GUI Name | Command line name | Description |
|---------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Neighbor Type |  | Pixel neighbourhood to use for the watershed algorithm. 4 neighbourhoods are the top, right, bottom and left pixels  surrounding  a  given  pixel,  while  8  neighbourhoods  are  all  pixels  surrounding  it.  8  neighbourhood  is recommended. |                                                                                                      |

## Process Type Parameters

| GUI Name | Command line name | Description |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Pixel based |  | IRGS is performed on the pixels directly without the initial watershed. This is extremely slow and not generally recommended. |
| Region based |  | IRGS  is  performed  on  the  watershed  regions.  This  is  the  published  method  and  recommended  for general use. |                                                                    |

## Initialization Method Parameters
Controls the method by which IRGS is initialized with initial labels.

| GUI Name | Command line name | Description |
|--------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sub Method 1 |  | The main method for initializing IRGS.<br><br>GMM_PIXEL finds an initial solution with expectation maximization on a Gaussian mixture model.<br><br>KM_PIXEL runs K-means on the pixels.<br><br>KM_REGION runs K-means on the watershed regions.<br><br>RAND1 assigns initial labels by assigning random means and performing simple clustering. <br><br>RAND2 assigns each region a random label. <br><br>KM_REGION is recommended. |
| Sub Method 2 |  | K-means and GMM for Sub Method 1 above must also be first initialized somehow. RAND1 and RAND2 (which<br>are defined the same way as for Sub Method 1) can be used. RAND2 is recommended. |

## Memory Requirements
The memory requirements for IRGS for a given image size is as follows:

| Image Size | Memory Requirement | Measured or Estimated |
|---------------|--------------------|-----------------------|
| 500 x 500 | 30 MB | Measured |
| 1000 x 1000 | 115 MB | Measured |
| 2000 x 2000 | 447 MB | Measured |
| 3000 x 3000 | 1 GB | Measured |
| 5000 x 5000 | 2.7 GB | Estimated |
| 10000 x 10000 | 12 GB | Estimated |

These requirements are for the basic algorithm; the computer running IRGS will need at least an additional
1GB above the required amount in order to function properly. The memory requirements seem to be O(N)
where N is the total number of pixels.

## Acceleration Tweak
It was noticed that the IRGS algorithm would slow down when approaching 50 iterations for certain scenes.  Zhijie Wang investigated this and determined that the issue had to do with merging many very small regions with a few very large regions.  

The resolution was to not update merged region statistics for cases where merged neighbours contain less than 0.5% of the main region's area.  This saves significant time when there are many small regions being merged.  The trade-off is a reduction in the accuracy of region statistics, though this reduction in accuracy is negligible for a couple of reasons:
1. the neighbour contains such a small sample size compared to the main region that it has a very small influence when accounted for
2. regions that are merged have similar statistics already meaning the main region's statistics are already similar to the combined regions statistics

## Variants

IRGS variants are described in [Yu and Clausi <sup>1</sup>](Ref1)
* **CMLL**: Constant Multi-Level Logistic maintains a constant bias between class statistics and the
spatial context. This bias is set using Beta1 in the GUI.
* **GIEP**: Graduated Increase Edge Penalty. The main difference from IRGS is that GIEP does not
merge regions but instead continues to work with many smaller regions.
* **VMLL**: Variable Multi-Level Logistic. Published by [Yu and Clausi <sup>2</sup>](Ref2)

### VMLL Parameters
VMLL introduces a new function labelled alpha() that biases the energy term in favour of class statistics vs spatial context. The alpha() function has two user defined constants:

| GUI Name | Command line name | Description |
|------------------------|-------------------|-------------------------------------------------|
| Alpha Selector: Alpha1 |  | Weighting term that dominates early iterations. |
| Alpha Selector: Alpha2 |  | Weighting term that dominates later iterations. |

## References
<span id="Ref1"> 1. [Yu, Q., and D. A. Clausi, "IRGS: Image segmentation using edge penalties and region growing", IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 30, pp. 2126 - 2139, 2008.](https://uwaterloo.ca/vision-image-processing-lab/sites/ca.vision-image-processing-lab/files/uploads/files/image_segmentation_using_edge_penalties_and_region_growing.pdf) </span>

<span id="Ref2"> 2. [Yu, Q., and D. A. Clausi, "SAR sea-ice image analysis based on iterative region growing using semantics", IEEE Transactions on Geoscience and Remote Sensing, vol. 45, pp. 3919 - 3931, 2007.](https://uwaterloo.ca/vision-image-processing-lab/sites/ca.vision-image-processing-lab/files/uploads/files/sar_sea-ice_image_analysis_based_on_iterative_region_growing_using_semantics.pdf) </span>




If the above links are down, try looking for them at [here](https://uwaterloo.ca/vision-image-processing-lab/publications).