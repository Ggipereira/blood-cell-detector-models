# Blood Cell Detector: notebooks

How we prepared the data and trained the models behind the [Blood Cell Detector](https://blood-cell-detector.streamlit.app). The app's code is in [blood-cell-detector](https://github.com/Ggipereira/blood-cell-detector).

We built it as a team of four on the Samsung Innovation Campus AI course at NOVA FCT (January to February 2026).

> This is a student project. It is not a medical device and must not be used for clinical decisions.

## Notebooks

| Folder | What is inside |
|---|---|
| [1-data](1-data) | Exploring the public datasets and converting their labels |
| [2-detection](2-detection) | Training, comparing and fine-tuning YOLO models to find and count cells |
| [3-segmentation](3-segmentation) | Making cell masks with SAM 2, then training U-Net to outline cells |
| [4-classification](4-classification) | Training a network to tell white blood cell types apart |

They ran on Kaggle, Google Colab and our own computers, so the file paths need changing before you run them. `7-fine-tune-automatically-on-oi-pbc` was saved without its outputs.

## Results

**Finding cells (YOLO11m, 640 px).** mAP@0.5:0.95 on validation images, where 1.0 is perfect:

| Test | Score |
|---|---|
| TXL-PBC, the dataset it was trained on | 0.884 |
| OI-PBC, a dataset it had never seen | 0.622 |
| OI-PBC after fine-tuning | **0.820** |

**Outlining cells (U-Net).** Compared with masks made by SAM 2, not drawn by experts:

| Cell | IoU | Dice |
|---|---|---|
| Red blood cells | 0.962 | 0.977 |
| White blood cells | 0.923 | 0.932 |
| Platelets | 0.826 | 0.866 |

## Datasets

All public. Please download them from their original sources.

| Name in the notebooks | Dataset | Used for |
|---|---|---|
| DS1 | TXL-PBC | Training the detectors |
| DS2 | OI-PBC | Testing on new images, then fine-tuning |
| DS6 | Raabin-WBC | White blood cell types |
| DS7 | BCCD | Testing on new images |

## Team

Diogo Casquinha, Gabriel Afonso, Guilherme Pereira and Vicente Soares, supervised by Simão Gonçalves.
