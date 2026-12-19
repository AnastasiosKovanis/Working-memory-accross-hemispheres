# Working Memory Across Hemispheres

Anastasios Kovanis

Programming for Psychologists · VU Amsterdam  
19.12.2026  
[Neurosynth · Working memory](https://neurosynth.org/analyses/terms/working%20memory/)

## About

This project explores a Neurosynth map based on 1,091 fMRI studies of working memory. The notebook overlays the uniformity map on an anatomical scan and plots a histogram of all positive z-scores. More positive voxels were found on the left than on the right, but both sides had the same median positive z-score of 5.89.

## Contents

| File | Description |
| --- | --- |
| [Working_Memory_Assignment.ipynb](Working_Memory_Assignment.ipynb) | Python notebook with the analysis, three figures and results |
| [anatomical.nii.gz](anatomical.nii.gz) | Anatomical MRI scan used as the background |
| [working memory_uniformity-test_z_FDR_0.01.nii.gz](working%20memory_uniformity-test_z_FDR_0.01.nii.gz) | Working memory uniformity map from Neurosynth |
| [brain_map.png](brain_map.png) | Three views of the uniformity map over the anatomical scan |
| [histogram.png](histogram.png) | Distribution of positive z-scores across all 30,255 positive voxels |
| [voxel_counts.png](voxel_counts.png) | Counts of positive voxels on the left, right and midline |

## Setup

I used Python 3.12 in a Conda environment called `fmri_project`. Keep both `.nii.gz` files in the same folder as the notebook. In VS Code, select the `fmri_project` kernel and click **Run All**.

| [pull_request.webp](pull_request.webp) | Screenshot of the pull request submitted to another student |

## Python packages

- Nilearn
- NiBabel
- NumPy
- Matplotlib
- IPykernel
- pathlib (included with Python)
