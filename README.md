# Mammography Classification using YOLOv8

## Abstract
This repository presents an experimental study on classifying mammography images into three categories: **benign**, **malignant**, and **normal**. The classification is performed using a fine-tuned **YOLOv8n-cls** (YOLOv8 Nano for classification) model. The model achieved a Top-1 Accuracy of **99.82%** on the validation/test set, demonstrating highly effective feature extraction and classification capabilities for medical imaging.

## Dataset
The dataset utilized in this study is a compiled mammography dataset sourced from INbreast, MIAS, and DDSM with CLAHE (Contrast Limited Adaptive Histogram Equalization) applied. It is available on Kaggle: [Mammography dataset from INbreast, MIAS and DDSM](https://www.kaggle.com/datasets/emiliovenegas1/mammography-dataset-from-inbreast-mias-and-ddsm).

- **Total Images**: 26,602
- **Classes**: 3 (`benign`, `normal`, `malignant`)
- **Data Split**:
  - **Training Set (70%)**: 18,621 images
  - **Validation Set (15%)**: 3,990 images
  - **Test Set (15%)**: 3,991 images

## Methodology
The **YOLOv8n-cls** architecture was chosen for its optimal balance between speed and accuracy. The model was trained from scratch/pre-trained weights using the Ultralytics framework.

### Training Configuration
- **Model**: `yolov8n-cls.pt`
- **Epochs**: 25
- **Image Size**: 224x224 pixels
- **Batch Size**: 32
- **Optimizer**: AdamW (lr=0.001429, momentum=0.9)
- **Hardware**: NVIDIA Tesla T4 GPU

## Results
The training process converged smoothly over 25 epochs, achieving state-of-the-art results on the provided dataset.

| Metric | Value |
| :--- | :--- |
| **Top-1 Accuracy** | 0.9982 (99.82%) |
| **Top-5 Accuracy** | 1.0000 (100.0%) |
| **Final Train Loss** | 0.0338 |
| **Final Val Loss** | 0.0054 |

*Note: Visualizations of the confusion matrix, training curves, and batch predictions are available in the `classify/yolov8_mammography_cls/run_mammography_classification-2/` directory.*

## Repository Structure
```
.
├── mammography-yolov8n.ipynb   # Main Jupyter Notebook containing data prep, training, and inference code
├── classify/                   # YOLOv8 output directory
│   ├── yolov8_mammography_cls/
│   │   └── run_mammography_classification-2/ # Detailed logs, metrics, plots, and weights
│   │       ├── weights/
│   │       │   ├── best.pt     # Best model weights
│   │       │   └── last.pt     # Last epoch weights
│   │       ├── confusion_matrix.png
│   │       ├── results.png     # Training curves
│   │       └── results.csv     # Epoch-by-epoch metrics
└── README.md                   # This file
```

## How to Run
1. **Install Dependencies**:
   ```bash
   pip install ultralytics pandas opencv-python matplotlib ipywidgets
   ```

2. **Training & Inference**:
   Open and execute the cells in `mammography-yolov8n.ipynb`. The notebook covers:
   - Splitting the dataset into train/val/test.
   - Training the YOLOv8 classification model.
   - Validating the model.
   - Running inference on new, uploaded local images using a built-in Jupyter widget.

## Acknowledgements
- Dataset provided by Emilio Venegas via [Kaggle](https://www.kaggle.com/datasets/emiliovenegas1/mammography-dataset-from-inbreast-mias-and-ddsm) (from INbreast, MIAS, and DDSM).
- Model architecture provided by [Ultralytics](https://github.com/ultralytics/ultralytics).
