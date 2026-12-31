
# Bridge Corrosion Detection

## Comparative Analysis of Colour-Based and Machine Learning Methods for Corrosion Detection in Steel Bridge Components

**Author:** Subash Lamichhane  
**Completed:** December 2026

## Project Overview

This guided learning project investigates the application of computer vision and machine learning to image-based corrosion detection in steel bridge components.

The objective is to compare conventional colour-based segmentation techniques with supervised machine learning and understand their potential and limitations for infrastructure inspection.

## Methodology

Four corrosion detection approaches were implemented:

- RGB colour thresholding
- HSV colour thresholding
- Random Forest trained on 10 photographs (RF-10)
- Random Forest trained on 20 photographs (RF-20)

Both Random Forest models used 100 decision trees, a maximum depth of 12, and HSV pixel features.

The models were evaluated using 44 previously unseen photographs from the official test dataset.

## Dataset

The project uses the Corrosion Condition State Semantic Segmentation Dataset developed by Bianchi and Hebdon (2021), Virginia Tech.

- Total photographs: 440
- Official training photographs: 396
- Official test photographs: 44
- Image resolution: 512 × 512 pixels

Dataset: https://doi.org/10.7294/16624663.v2

## Final Results

| Method | Accuracy | Precision | Recall | F1 Score | IoU | Coverage MAE (pp) |
|---|---:|---:|---:|---:|---:|---:|
| RGB | 0.6931 | 0.2897 | 0.2480 | 0.2109 | 0.1326 | 16.10 |
| HSV | 0.7667 | 0.5045 | 0.5891 | 0.4487 | 0.3127 | 16.26 |
| RF-10 | 0.7810 | 0.4997 | 0.5702 | 0.4486 | 0.3131 | 14.43 |
| RF-20 | 0.8094 | 0.5807 | 0.4388 | 0.4131 | 0.2826 | 12.95 |

### Performance Comparison

![Performance Comparison](Final_Project_Results/Performance_Comparison.png)

### Visual Corrosion Detection Results

![Best and Worst Predictions](Final_Project_Results/Best_and_Worst_Predictions.png)

### Corrosion Coverage Estimation

![Coverage Error](Final_Project_Results/Coverage_Error.png)

![Actual versus Predicted Coverage](Final_Project_Results/Actual_vs_Predicted_Coverage.png)

## Key Findings

- HSV thresholding performed comparably to Random Forest in terms of mean IoU.
- RF-10 achieved the highest observed mean IoU of 0.3131, although its advantage over HSV was negligible.
- RF-20 achieved the highest accuracy and precision and the lowest mean absolute coverage error.
- Increasing the number of training photographs did not improve all evaluation metrics.
- Accuracy alone can be misleading because of class imbalance.

## Tools and Libraries

- Python
- NumPy
- OpenCV
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## How to Run

1. Download the dataset from the DOI link above.
2. Open Final_Corrosion_Detection.ipynb in Google Colab.
3. Upload the dataset ZIP file.
4. Run all notebook cells sequentially.
5. Review the generated predictions, evaluation metrics and figures.

## Limitations

- The models rely primarily on pixel colour information.
- Rust-coloured paint, soil, shadows and background objects can cause incorrect predictions.
- The number of training photographs is limited.
- Bridge-level independence between dataset partitions was not verified.
- Predicted corrosion coverage does not directly represent steel section loss or remaining structural capacity.

## Future Research Directions

- Incorporate texture and spatial features.
- Investigate balanced sampling and larger training datasets.
- Explore deep learning segmentation methods such as U-Net.
- Investigate corrosion severity classification.
- Connect image-based damage measurements with structural condition and reliability assessment.

## Project Files

- [Python Notebook](Final_Corrosion_Detection.ipynb)
- [Project Report](Corrosion_Detection_Project_Report.pdf)
- [Experimental Results](Final_Project_Results/)

## Acknowledgements

This project was completed as an AI-assisted, guided learning exercise to develop foundational skills in computer vision, machine learning and infrastructure condition assessment.

The dataset and its annotations are credited to Bianchi and Hebdon (2021), Virginia Tech.
