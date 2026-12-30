# Specular Highlight Detection and Inpainting

This assignment focuses on detecting specular highlights in endoscopic images and restoring the affected regions using image inpainting techniques. This is organized into three main parts: baseline implementation, method improvements, and evaluation.

## 1. Dataset (`data/`)

Contains 30 selected endoscopic image pairs.

- `PNG_Input/` – Original endoscopic input images.
- `GT_PNG_Reference/` – Corresponding ground-truth reference images (`*_gt.png`).

## 2. Annotation Masks (`masks/`)

Contains manually created and automatically generated highlight masks.

- `annotator_A/` – Masks created by Annotator A.
- `annotator_B/` – Masks created by Annotator B.
- `auto_proposals_part3A/` – Automatically generated masks used as annotation starting points.
- `adjudicated/` – Final masks after reviewing annotation disagreements.

## 3. Metadata (`metadata/`)

- `selected30_manifest.csv` – Contains selected image pair IDs, filenames, dimensions, and file hashes.

## 4. Experimental Results (`results/`)

### 4.1 Baseline (`baseline/`)

**Part 1: Fixed-HSV Detection and Inpainting**

Contains intermediate detection masks, final masks, and restored images.

- HSV thresholding and morphological operations (closing, opening, and dilation).
- Final highlight masks.
- Telea and Navier–Stokes inpainting results.
- Visual comparisons, processing summaries, and baseline parameters.

### 4.2 Improvements (`improvements_corrected/`)

**Part 2: Improved Detection and Restoration Experiments**

Contains outputs from the following experiments:

1. **Adaptive Otsu:** Raw and final masks, with comparisons against fixed-HSV thresholding.
2. **Dilation Optimization:** Comparison of different kernel sizes (3, 7, 15, and 25).
3. **Inpainting Comparison:** Telea, Navier–Stokes, and Median Fill methods.
4. **Aspect-Ratio Filtering (Optional):** Evaluation of optional mask filtering.
5. **Resampling and Quantization (Required):** Sample outputs and comparisons under different image processing settings.
6. **Reports:** CSV experiment summaries and JSON parameter settings.

Note: `improvements/` is an initial preprocessing folder. The corrected Part 2 experiment outputs are stored in `improvements_corrected/`.

### 4.3 Evaluation (`evaluation/`)

**Part 3A: Detection Evaluation**

Evaluates annotation agreement and highlight detection performance.

- Annotator A/B agreement reports.
- Adjudication review and disagreement visualizations.
- Detection metrics: IoU, Precision, and Recall.
- Failure analysis and visual comparisons.

**Part 3B: Synthetic Restoration Evaluation**

Evaluates restoration performance using artificially generated highlights.

- Clean reference patches.
- Synthetic highlights and their exact ground-truth masks.
- Telea and Navier–Stokes restoration results.
- Visual comparisons.
- PSNR, SSIM, and patch manifests.

## 5. General Visualizations (`results/visual_comparisons/`)

Contains visual summaries of the selected dataset, including the contact sheet of the 30 input/reference image pairs.

## Project Workflow

**Dataset → Annotation → Baseline Implementation → Improvements → Evaluation**

The project compares highlight detection and inpainting methods through quantitative metrics and visual analysis.

## Technologies

- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Image Processing and Inpainting Techniques
