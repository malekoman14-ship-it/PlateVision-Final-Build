# PlateVision — Final Build

ITAI 1378 Computer Vision and AI | Team proof of concept

# Team Members
- Oman Malek
- Camila Ferreira
- Rida Kashan
- Kim Nguyen
- Faizan

## Problem and approach
Recognize license plates in permitted security-camera images and video. YOLOv8 detects plate candidates, OpenCV crops and enlarges them, and EasyOCR reads text. Outputs include annotated images, sampled video and CSV predictions with confidence scores and video timestamps.

## Run in Google Colab
1. Open the [final demo notebook](https://colab.research.google.com/github/malekoman14-ship-it/PlateVision-Final-Build/blob/main/notebooks/PlateVision_Final_Demo_1-2.ipynb).
2. Download [best.pt](models/best.pt), the [10 original images](demo_samples/Orignal%20images), and the [short original input video](demo_samples/VIDEO-2026-12-03-10-35-01.mp4). The older 184 MB sample is also available in Releases.
3. Select a GPU runtime if available. Start fresh and run Sections 1–4 in order, uploading the model and images when prompted.
4. In Section 5, leave RUN_VIDEO=True and upload the short original MP4. Sections 6–7 summarize image OCR and export the ZIP.
5. No personal Google Drive or manual labels are needed for inference. For retraining, use the [training notebook](notebooks/Training_and_Evaluation.ipynb) with the dataset ZIP in your own Drive.

## Sample video
[Short original input video](demo_samples/VIDEO-2026-12-03-10-35-01.mp4) is available in the repository. The older release provides an alternative test input. Confirm the short clip matches the latest saved outputs when reproducing results.
[Published release v1.0](https://github.com/malekoman14-ship-it/PlateVision-Final-Build/releases/tag/v1.0) | [Download sample.mp4](https://github.com/malekoman14-ship-it/PlateVision-Final-Build/releases/download/v1.0/sample.mp4) | [Processed output video](results/video_demo.mp4)

## Dataset
[License plate detection dataset (10,125 images)](https://www.kaggle.com/datasets/barkataliarbab/license-plate-detection-dataset-10125-images). Reported split: 7,057 train, 2,048 validation, 1,020 test. Confirm attribution and redistribution terms before publishing assets.

## Results
The currently committed [image predictions](results/predictions.csv) contain 12 candidate detections across 10 images, with 10 nonempty OCR readings and 2 empty readings (83.33% extraction). The committed [OCR summary](results/automatic_ocr_analysis.csv) reports mean detection confidence 63.78% and mean OCR confidence 61.44%. Nonempty readings may be incorrect or incomplete. The committed [video predictions](results/video_predictions.csv) contain 117 candidate detections across 90 sampled timestamps, with 114 nonempty OCR readings (97.44% extraction). 26 readings are TEXAS rather than a registration number. Extraction is not exact-match accuracy. Repeated frames are not unique vehicles.

| Metric | Blueprint target | Reported result |
|---|---:|---:|
| Detector mAP50 | 70% | 96.8% |
| Precision | — | 98.8% |
| Recall | — | 94.0% |
| mAP50–95 | — | 68.7% |
| Exact-match OCR | 80% | Not measured |
| Usable vehicle frame rate | 70% | Not measured |

Detector metrics are recorded in the repository CSV; the uploaded training notebook has no saved execution outputs, so these metrics have not been independently reproduced here. Extraction rate is not accuracy.

## Engineering decisions and limitations
Portable upload-based demo avoids retraining and personal Drive dependency. Video samples every fifth frame, up to 450 input frames or 15 seconds. Vehicle tracking and best-frame selection from the blueprint are deferred. Blur, small plates and incomplete OCR remain failure modes. A fixed independently labeled benchmark is future work.

## Documentation
- [Dependencies](requirements.txt)
- [AI usage log (review draft)](docs/AI_usage_log.md)
- [Demo script](docs/Demo_script.md)
- [Detector metrics](results/detection_metrics.csv)
- [Automatic OCR summary](results/automatic_ocr_analysis.csv)

## Submission status
- Uploaded: trained model, both notebooks, ten original images, ten annotated images in [results](results), short input video, input video release, processed video, prediction CSVs, dependencies, AI log draft and [final presentation PDF](docs/PlateVision%20Final.pdf).
- Remaining: verify the ten annotated JPGs correspond to the committed CSVs; record and link a 3–5 minute narrated demonstration showing a success and a failure; review the AI usage log with the team.
- Reconcile the presentation, notebook outputs and CSVs before submission. Verify that the original input video matches the committed processed video and CSV; the short original clip is now uploaded but its correspondence has not been independently verified. Do not claim exact-match OCR accuracy without independent labels.

