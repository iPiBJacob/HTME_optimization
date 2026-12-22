# HTME Optimization

This repository holds the code used to find optimized electrical and plasmid concentration parameters for electroporation of cells. Optimization is performed with the help of the Automated Recommendation Tool (art.lbl.gov) which is required to run the processing notebooks.

## Installation

### If you have an ART install (recommended)

Clone this repository into your ART repository. All notebooks running ART expect to find ART one folder up, so ART will run without further effort.

### If you do not have access to ART

Clone this repository. All notebooks that do not depend on ART will run fine. DBTL0_LHS.ipynb, DBTL1_processing.ipynb, and DBTL2_processing.ipynb will be unusable. No further installation is needed.

## Requirements

For best results, run everything in the Docker container that is part of an ART install. If ART is unavailable and you want to execute the non-ART portions of this repository, run Python 3.12 with required packages found in requirements.txt.

## Run this code

To replicate the work we did for this study, run the notebooks in the following order:
1. DBTL0_LHS.ipynb (Generate initial designs)
2. DBTL0_processing.ipynb (Train ART on DBTL0 results)
3. DBTL1_design_D.ipynb, DBTL1_design_M.ipynb, and DBTL1_design_S.ipynb (Generate DBTL1 designs for each plasmid)
4. normalize_DBTL0-1.ipynb (Scale DBTL0 results to match DBTL1 scale prior to fitting)
5. DBTL1_processing.ipynb (Train ART on DBTL0 and DBTL1 results)
6. DBTL2_design_D.ipynb, DBTL2_design_M.ipynb, and DBTL2_design_S.ipynb (Generate DBTL2 designs for each plasmid)
7. normalize_DBTL0-2.ipynb (Scale DBTL0 and DBTL1 results to match DBTL2 scale prior to fitting)
8. DBTL2_processing.ipynb (Train ART on DBTL0, DBTL1, and DBTL2 results)
9. Figures.ipynb (Visualize predictions after all data collected)