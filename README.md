# Melon leaf disease severity image analysis

Companion to *Swarming bacteria drive opposing ecological outcomes in plant-pathogen interactions* by Adi Glass Livneh and colleagues. This repository documents the image-analysis workflow for quantifying symptomatic tissue per melon leaf six days after inoculation for Figure 1 of the manuscript. The included data are a worked example from one photograph containing six leaves.

## Study highlights

- *Paenibacillus glucanolyticus* promoted the spread of *Paracidovorax citrulli* on agar and melon leaves and increased disease severity. The non-motile `motB` mutant showed neither effect.
- *Paenibacillus dendritiformis* showed antibacterial activity against *P. citrulli* and reduced disease severity in melon plants.

## Repository layout

| File | Contents |
| --- | --- |
| [Trained ilastik project](models/melon_leaf_pixel_classifier.ilp) | Pixel Classification project for background, healthy leaf tissue, and symptomatic tissue. |
| [Sample photograph](sample-data/input/IMG_20220727_104114.jpg) | Source image containing six melon leaves. |
| [Sample segmentation](sample-data/segmentation/IMG_20220727_104114_segmentation.tif) | Label image corresponding to the sample photograph. |
| [Sample leaf ROIs](sample-data/rois/IMG_20220727_104114_rois.zip) | Six whole-leaf regions of interest (ROIs) for Fiji. |
| [Expected disease severity](sample-data/expected/IMG_20220727_104114_disease_severity.csv) | Reference CSV with one row per leaf. |
| [Label quality check](data/qc/IMG_20220727_104114_label_check.csv) | Per-leaf counts for labels 1, 2, and 3 and percentages for labels 2 and 3. |
| [Whole-leaf area macro](macros/Recored%20for%20total%20leaf%20area.ijm.ijm) | Original Fiji macro that thresholds the segmentation, fills holes, and adds candidate whole-leaf ROIs to the ROI Manager. |
| [Disease area macro](macros/Recored%20for%20disease%20leaf%20area.ijm) | Original Fiji macro that measures connected regions selected by its disease threshold. |
| [Disease within ROIs macro](macros/disease_in_ROI.ijm) | Original Fiji batch macro that summarizes thresholded regions within saved ROIs and exports a CSV. |

## Reproduce the six-leaf example

The supplied segmentation TIFF and ROI ZIP are the inputs for this example. You can measure disease severity in [Fiji](https://fiji.sc/) without rerunning image segmentation.

1. Open the [sample segmentation TIFF](sample-data/segmentation/IMG_20220727_104114_segmentation.tif) in Fiji. In **Analyze → Tools → ROI Manager**, load the [ROI ZIP](sample-data/rois/IMG_20220727_104114_rois.zip) through **More → Open**. Use **Show All** to check that the outlines align with the six leaves.
2. On the segmentation image, open **Image → Adjust → Threshold**, click **Set**, and enter `3` for both bounds. Leave the threshold active without applying it to the image.
3. In **Analyze → Set Measurements**, enable **Area Fraction** and **Display Label**. Leave **Limit to Threshold** unchecked, set **Redirect to** to **None**, and set **Decimal places** to at least `3`.
4. Select all six ROIs in the ROI Manager and click **Measure**. Save the Results table as a CSV and compare its `%Area` values to `disease_severity_pct` in the [reference CSV](sample-data/expected/IMG_20220727_104114_disease_severity.csv). The ROI rows run left to right across the top row, then left to right across the bottom row.

In this TIFF, label **1** is background, label **2** is healthy tissue, and label **3** is symptomatic tissue.

**Disease severity (%) = 100 × label 3 pixels inside the leaf ROI / all pixels inside the leaf ROI.**

The denominator includes any background pixels inside the ROI. In the reference CSV, `leaf_pixels` is the total number of pixels inside the ROI and `symptomatic_pixels` is the count of label 3 pixels. [ImageJ measurement guide](https://imagej.net/ij/docs/guide/user-guide.pdf)

## Segment a photograph with ilastik

Open the [trained project](models/melon_leaf_pixel_classifier.ilp) in [ilastik](https://www.ilastik.org/). In **Prediction Export**, select **Simple Segmentation** as the export source and TIFF as the file format. In **Batch Processing**, select the [source photograph](sample-data/input/IMG_20220727_104114.jpg) and run the export. Before measuring a newly exported image, verify which pixel value corresponds to symptomatic tissue. [ilastik Pixel Classification guide](https://www.ilastik.org/documentation/pixelclassification/pixelclassification.html)

## Original Fiji macros

To generate candidate leaf outlines, run the [whole-leaf area macro](macros/Recored%20for%20total%20leaf%20area.ijm.ijm) on a duplicate of the segmentation with an empty ROI Manager. Check and correct the outlines as needed, then select the six leaf ROIs and save them through **More → Save**. Use the supplied ROIs when comparing against the reference CSV.

The original disease macros normalize contrast and use a threshold of 109–154. On the supplied TIFF, this threshold selects label 2. Use the direct label 3 measurement above to reproduce the reference CSV. The original [batch macro](macros/disease_in_ROI.ijm) also contains local Windows paths, a fixed ROI ZIP name, a `.tiff` suffix, and a stray semicolon after the `endsWith` condition. These settings need correction before reusing it with the sample files.

## License

See [LICENSE](LICENSE) for the MIT license covering the software and associated documentation.
