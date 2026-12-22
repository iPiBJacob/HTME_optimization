# HTME Optimization

This repository holds the code used to find optimized electrical and plasmid concentration parameters for electroporation of cells. Optimization is performed with the help of the Automated Recommendation Tool (art.lbl.gov) which is required to run the processing notebooks.

## Installation

Clone this repository. If you have an ART install (required for any notebook with "processing" in its title), ensure that processing notebooks are correctly pointing to the location of your ART install. Search those notebooks for `sys.path.append` and ensure it points to the ART directory.

## Requirements

For best results, run everything in the Docker container that is part of an ART install. If ART is unavailable and you want to execute the non-ART portions of this repository, run Python 3.12 with required packages found in requirements.txt.

## Run this code

To replicate the work we did for this study, run the notebooks in the following order:
1. DBTL0_LHC.ipynb (Generate initial designs)
2. DBTL0_processing.ipynb (Train ART on DBTL0 results)
3. DBTL1_design_D.ipynb, DBTL1_design_M.ipynb, and DBTL1_design_S.ipynb (Generate DBTL1 designs for each plasmid)
4. normalize_DBTL0-1.ipynb (Scale DBTL0 results to match DBTL1 scale prior to fitting)
5. DBTL1_processing.ipynb (Train ART on DBTL0 and DBTL1 results)
6. DBTL2_design_D.ipynb, DBTL2_design_M.ipynb, and DBTL2_design_S.ipynb (Generate DBTL2 designs for each plasmid)
7. normalize_DBTL0-2.ipynb (Scale DBTL0 and DBTL1 results to match DBTL2 scale prior to fitting)
8. DBTL2_processing.ipynb (Train ART on DBTL0, DBTL1, and DBTL2 results)
9. Figures.ipynb (Visualize predictions after all data collected)