Specular_Highlight_Project/
|
|-- data/
|   `-- selected30/
|       |-- PNG_Input/                    # 30 selected endoscopic input images
|       `-- GT_PNG_Reference/             # Paired reference images (*_gt.png)
|
|-- masks/
|   |-- annotator_A/                      # Annotation masks from annotator A
|   |-- annotator_B/                      # Annotation masks from annotator B
|   |-- auto_proposals_part3A/             # Automatic masks used as annotation starting points
|   `-- adjudicated/                      # Final masks after manual disagreement review
|
|-- metadata/
|   `-- selected30_manifest.csv           # Selected pair IDs, filenames, dimensions and file hashes
|
`-- results/
    |-- baseline/                         # Part 1: fixed-HSV detection and inpainting results
    |   |-- 01_raw_threshold/              # Initial HSV threshold masks
    |   |-- 02_after_closing/               # Masks after morphological closing
    |   |-- 03_after_opening/               # Masks after morphological opening
    |   |-- 04_after_dilation/              # Masks after dilation
    |   |-- 05_final_masks/                 # Final baseline highlight masks
    |   |-- 06_telea/                       # Telea-restored images
    |   |-- 07_navier_stokes/               # Navier–Stokes-restored images
    |   |-- 08_comparisons/                 # Input, mask and restoration comparisons
    |   |-- baseline_run_summary.csv        # Per-image baseline processing summary
    |   `-- baseline_parameters.json       # Baseline thresholds and settings
    |
    |-- improvements/                     # Empty/initial folder created during preprocessing; Part 2 does not use it
    |
    |-- improvements_corrected/           # Part 2: improvement experiment outputs
    |   |-- 01_adaptive_otsu/
    |   |   |-- raw_masks/                  # Raw adaptive Otsu masks
    |   |   |-- final_masks/                # Final Otsu masks
    |   |   `-- comparisons/                # Fixed-threshold vs Otsu comparisons
    |   |-- 02_dilation_optimization/
    |   |   |-- final_masks/                # Masks grouped by kernel_3, kernel_7, kernel_15, kernel_25
    |   |   `-- comparisons/                # Dilation-size comparisons
    |   |-- 03_inpainting_comparison/
    |   |   |-- telea/                      # Telea outputs
    |   |   |-- navier_stokes/               # Navier–Stokes outputs
    |   |   |-- median_fill/                 # Median-fill outputs
    |   |   `-- comparisons/                # Inpainting-method comparisons
    |   |-- 04_aspect_ratio_filtering_optional/
    |   |   |-- filtered_masks/             # Masks after optional aspect-ratio filtering
    |   |   `-- comparisons/                # Before/after filtering comparisons
    |   |-- 05_resampling_quantization_required/
    |   |   |-- sample_outputs/             # Detailed outputs for one representative image pair
    |   |   `-- comparisons/                # Resampling/quantization comparisons
    |   `-- 06_reports/                     # CSV experiment reports and JSON settings
    |
    |-- evaluation/
    |   |-- part3_detection/                # Part 3A: annotation agreement and detection evaluation
    |   |   |-- 01_annotator_agreement/      # A/B annotation agreement CSV reports
    |   |   |-- 02_adjudication_review/     # Disagreement overlays and temporary union masks
    |   |   |   |-- adjudication_union_seeds/
    |   |   |   `-- disagreement_visualizations/
    |   |   |-- 03_detection_metrics/       # IoU, precision and recall reports
    |   |   |-- 04_failure_analysis/        # Failure-review CSV and detector failure overlays
    |   |   |   `-- Adaptive_Otsu/
    |   |   `-- visual_comparisons/         # Original, detected mask and restored-image panels
    |   `-- part3B_synthetic_restoration/   # Part 3B: synthetic highlight restoration evaluation
    |       |-- 01_clean_reference_patches/ # Extracted glare-free patches
    |       |-- 02_synthetic_highlights/    # Patches with artificial highlights
    |       |-- 03_exact_synthetic_masks/   # Ground-truth masks for artificial highlights
    |       |-- 04_restored_images/         # Telea and Navier–Stokes restorations
    |       |-- 05_visual_comparisons/       # Side-by-side restoration comparisons
    |       `-- 06_metrics/                 # PSNR/SSIM results and patch manifests
    |
    `-- visual_comparisons/                # General dataset visual summaries
        `-- selected30_contact_sheet.png   # Contact sheet of the 30 selected input/reference pairs