Welcome to the qmriScience wiki!

This document details the the code pipeline used to analyze data pertaining to Gomez et al., 2016 published in Science. Original data are archived on the Neurobiological Image Management System (NIMS) located at cni.stanford.edu/nims. The function and script names will be detailed here, and the scripts themeselves can be viewed at the following GitHub account: https://github.com/gomezj/qmriScience. 


All inversion recovery EPI and SPGR images were processed using the mrQ pipeline, which is an executable software package through MATLAB available at the following GitHub account:
* https://github.com/mezera/mrQ

Functional images were processed using the fMRI analysis pipeline available through Vistasoft, a MATLAB software package available at the following GitHub account:
* https://github.com/vistalab/vistasoft

The mrQ and vistasoft packages both have code dependencies on SPM and ANTS software packages:
* http://stnava.github.io/ANTs/
* http://www.fil.ion.ucl.ac.uk/spm/software/spm8/

Vistasoft and the custom code for this project require FreeSurfer tools:
http://freesurfer.net/fswiki/DownloadAndInstall
Brain maps and artificial T1-weighted volumes produced from mrQ are resampled using the following command through FreeSurfer:
* mriconvert

White matter masks were produced from the lh.white and rh.white ribbon files produced by FreeSurfer and converted into nifiti files using the following function:
* fs_ribbon2itk

White matter masks were hand corrected for gray-white matter boundary labelling errors using the ITK snap software package. 
* http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.SNAP3

The general linear model and functional contrasts were produced using the following code:
* glmWrapper.m
* computeGLM.m
* compute_allcontrasts.m

Regions of interest were drawn on the cortical surface using mrMesh functionality within vistasoft. Independent measures of functional selectivity (leave-one-run-out analysis) described in the manuscript, and the concurrent extraction of quantitative brain metrics, are processed in the main script below. This script can be slightly adjusted to save out the individual voxel data to produce, or read in different nifti maps, like maps of cortical thickness or curvature produced from FreeSurfer. The code is written with a single example subject.
* mvInitLongi_example.m This depends on the following mrVista functions
* combineROIs
* roiDilate
* saveROI
* mv_init
* Glm_contrast
* readFileNifti

The following code was then used to produce the violing plots visible in Figures 1 and 3 of the main text, and supplemental figures S3 through S6.
* violinQMR
* This depends on the following code:
* Violin.m from Hoffmann H, 2013, University of Bonn

Histogram plots in figures 1 and 3 were produced using the following
* histoQMR.m, which loaded data produced from mvInitLongi_voxelsROI_example.m
* Note that this mvInitLongi_voxelsROI script requires the histogram function in matlab r2015a

Correlation plots in figure 2 of the manuscript were produced with:
* t1_behavior.m 
* Multivariate regression using as predictors T1 and selectivity to predict face recognition behavior is also lcoated in t1_behavior.m in the bottom section titled “Predict CFMT-boys using both T1 and Selectivity”

The simulation used to estimate if myelin could predict all of the macromolecular tissue volume development in the face-selective region (Figure 3E) is done with:
* qmrSimulation.m


