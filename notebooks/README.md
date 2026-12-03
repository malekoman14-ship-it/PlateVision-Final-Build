# PlateVision — Notebooks

## Overview

This folder contains the Google Colab notebooks
used to develop, train, evaluate, and demonstrate
the PlateVision license plate detection and
recognition system.

## Notebook Files

| Notebook | Description |
|---|---|
| Training_and_Evaluation.ipynb | Model training and performance evaluation using YOLOv8 |
| PlateVision_Final_Demo_1-2.ipynb | Final demonstration of license plate detection and OCR using images and videos |

## Technologies Used

- Python
- YOLOv8n
- Ultralytics
- OpenCV
- EasyOCR
- Pandas
- NumPy
- Google Colab

## 1. Training and Evaluation Notebook

This notebook contains the model training and
evaluation workflow.

### Main Tasks

- Dataset preparation
- YOLOv8 model configuration
- License plate detection model training
- Model performance evaluation
- Trained model export

### Dataset

The project uses a license plate detection dataset
containing 10,125 images.

- Training: 7,057 images
- Validation: 2,048 images
- Testing: 1,020 images

[Download Dataset](https://www.kaggle.com/datasets/barkataliarbab/license-plate-detection-dataset-10125-images)

## 2. Final Demo Notebook

This notebook demonstrates license plate detection
and text extraction using the trained best.pt model.

[Open Final Demo in Google Colab](https://colab.research.google.com/github/malekoman14-ship-it/PlateVision-Final-Build/blob/main/notebooks/PlateVision_Final_Demo_1-2.ipynb)

### How to Run

1. Open the final demo notebook in Google Colab.
2. Select a GPU runtime if available.
3. Install the required dependencies.
4. Upload the trained best.pt model.
5. Upload the original sample images.
6. Run the image detection and OCR sections.
7. Enable video processing using RUN_VIDEO=True.
8. Upload the original sample video.
9. Run the remaining sections.
10. Download the generated results ZIP file.

The final demonstration does not require model
retraining or access to a personal Google Drive.

## Required Files

- [Trained Model](../models/best.pt)
- [Original Images](../demo_samples/Orignal%20images)
- [Original Video](../demo_samples/VIDEO-2026-12-03-10-35-01.mp4)
- [Dependencies](../requirements.txt)

## Generated Outputs

- Annotated images
- Image predictions CSV
- Processed video
- Video predictions CSV
- Automatic OCR analysis

[View Project Results](../results)

## Reported Model Performance

| Metric | Result |
|---|---:|
| mAP@50 | 96.8% |
| Precision | 98.8% |
| Recall | 94.0% |
| mAP@50–95 | 68.7% |
| Image OCR extraction rate | 83.33% |
| Video OCR extraction rate | 97.44% |

## Limitations

- OCR may produce incomplete or incorrect text.
- Small and blurry license plates may affect results.
- Text extraction rate is not exact-match OCR accuracy.
- Exact-match OCR accuracy has not been measured.
- Vehicle tracking is not implemented.
- Reported training metrics have not been
  independently reproduced from the uploaded
  training notebook.

## Conclusion

These notebooks demonstrate the development and
implementation of PlateVision as an AI-based proof
of concept for automated license plate detection
and text extraction from images and videos.
