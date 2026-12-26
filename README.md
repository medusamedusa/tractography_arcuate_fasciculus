# tractography_arcuate_fasciculus
python code to reconstruct fiber bundles and analyze them geometrically and not only.

The first file concerns the longitudinal comparison of baseline and follow-up of the brain of the same patient.
The second file concerns the inter-patient comparison; in this case, the labels "BL" and "FU" have to be understood as healthy and diseased subjects, respectively.
Please prepare the folders as follows.
- Longitudinal analysis: create a folder "data" and, inside, a folder "raw". It will contain the folder "sub-130156" for the longitudinal analysis of patient 130156, for instance. In turn, sub-130156 will contain the folders  "BL" and "FU", where you will put the files "dicom_dwi" containing the .dcm files of DTI downloaded from the PPMI dataset, for BL and FU, respectively. Within "data", also create a folder "atlases" with folder "AAL3" and file ENIGMA_atlas.tar.gz, to be downloaded from the website. The folder "AAL3" contains AAL3v1.nii.txt and AAL3v1.nii.gz, and other files such as ROI_MNI_V7.nii, to be downloaded from the AAL3 website. Convert these files to NiFTI, and then use them for the analysis. The other folders will be created automatically by the code."
- Inter-patient comparison: the difference with the above instructions is that "raw" will contain the folder "sub-10290_to_sub-50008" while analyzing subjects 10290 and 50008, for instance, with subfolders "BL" and "FU". Here, BL is to be intended as subject 10290, and FU as 50008. They contain the files dwi.bval, dwi.bvec, dwi.json, and dwi.nii.gz for the two subjects respectively. These files can be downloaded from https://openneuro.org/datasets/ds000030/versions/1.0.0. For instance: sub-10290 --> dwi --> sub-10290_dwi.bval and so on, and the names have to be changed as: sub-10290_dwi.bval --> dwi.bval, and so on. In addition, the folder "raw" has to contain also a subfolder "sub-10290" with the corresponding files, and a subfolder "sub-50008" with the corresponding files, and a separate "BL" and "FU" with the corresponding files.

Running of EDDY corrections requires about 6 hours on a laptop.

AI has been used for part of the preparation of these codes (OpenAI and Codex). The libraries are DIPY, RecoBundles, FSL-EDDY, Topup, ANTsPY.
These codes are used for the manuscript "Geometric and Network-Based Analysis of the Right Arcuate Fasciculus: An Exploratory Study".

At each run, the results slightly change because the streamlines are reconstructed each time, but the differences do not significantly affect the overall analysis.
