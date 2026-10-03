# phase-transformation
Integrated Ring Detection, Solid Identification and Experiment Status
=====================================================================

REQUIRED FILES:
--------------------
(1) Notebook:  Integrated_ring_solid_experiment.ipynb

In one run it:
  1. detects diffraction rings in every frame (multi-threaded),
  2. labels each frame (solid N, liquid, or mixed) and tracks solid phases,
  3. compares the labels with a ground-truth sequence,
  4. classifies the experiment as SUCCESS, ANOMALY, or FAIL.

(2) rawdata_sequence.xlsx       ground truth for the raw dataset
    OR
    validation_sequence.xlsx    ground truth for the validation dataset

(3) validation dataset (3000 frames) 
    OR
    raw dataset (4000 frames)

REQUIREMENTS
-------------------
Python 3 with: numpy, scipy, pandas, scikit-image, tifffile, pillow,
openpyxl, psutil, tqdm (optional, for progress bars).

  pip install numpy scipy pandas scikit-image tifffile pillow openpyxl psutil tqdm
-------------------------------------------------------------------------------------


FOLDER LAYOUT
-------------------
Place the notebook in a project folder laid out like this
(the paths are relative to that folder):

  <project>/
    Integrated_ring_solid_experiment.ipynb
    rawdata/                    raw dataset frames (.tif), 4000 frames
    validation_dataset/         validation dataset frames (.tif), 3000 frames
    rawdata_sequence.xlsx       ground truth for the raw dataset
    validation_sequence.xlsx    ground truth for the validation dataset
    Results/                    created automatically
-------------------------------------------------------------------------------------


CHANGING PATHS
-------------------
All paths are in the Config cell, inside the 'R' and 'V' branches:
   INPUT_FOLDER         folder with the image frames
   OUTPUT_BASE_FOLDER   folder for results and overlays
   OUTPUT_FILE          the .txt result file
   GROUND_TRUTH_FILE    ground-truth .xlsx; set to '' to skip the accuracy table
Absolute paths also work, e.g. INPUT_FOLDER = r"F:\ADPT\validation_dataset/".
-------------------------------------------------------------------------------------


KEY SETTINGS (Config cell)
---------------------------
   N_WORKERS               worker threads for ring detection (default 24)
   ENABLE_OVERLAY          True saves a ring-overlay PNG per frame (slower)
-------------------------------------------------------------------------------------


QUICK START
----------------
1. Open the notebook, then choose the dataset in the Config cell:
       dataset = 'V'     validation dataset 
   or	
       dataset = 'R'     raw dataset
2. Run the cells in order: Setup, Config, both Library cells, Initialize, Run.
   After changing Config, rerun Config, Initialize and Run.
   After editing OMP settings in Setup, restart the kernel first.

The result is written to:
   Results/validation/Integrated_ring_solid_experiment_result.txt   (dataset 'V')
   Results/rawdata/Integrated_ring_solid_experiment_result.txt      (dataset 'R')
-------------------------------------------------------------------------------------


OUTPUT (.txt)
------------------
  - Prediction table: frame ranges, predicted label, ground-truth label, match (yes/no)
  - Prediction accuracy (frame level)
  - Experiment status and reason:
       SUCCESS   at least one fully liquid frame (material melted)
       ANOMALY   no liquid, and a solid spans the first to the last frame
       FAIL      no liquid, and no solid spans the whole dataset
  - Beam center used (given or calculated)
  - Start time, end time, total run time
---------------------------------------------------------------------------------------


EXPECTED RESULTS
------------------
   Dataset      Center       Accuracy   Status    Run time*
   Validation   given        96.63%     SUCCESS   ~2.3 min
   Validation   calculated   96.47%     SUCCESS   ~2.3 min
   Raw          given        99.98%     SUCCESS   ~3.5 min
   Raw          calculated   99.98%     SUCCESS   ~3.5 min
   * Intel Core i9-13900K, 24 worker threads, NVMe SSD, center given.
---------------------------------------------------------------------------------------
