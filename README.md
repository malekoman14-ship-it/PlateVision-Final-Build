# PlateVision — Final Build

ITAI 1378 Computer Vision and AI | Team proof of concept

## Problem and approach
Recognize license plates in permitted security-camera images and video. YOLOv8 detects plate candidates, OpenCV crops and enlarges them, and EasyOCR reads text. Outputs include annotated images, sampled video and CSV predictions with confidence scores and video timestamps.

## Run in Google Colab
Upload the final demo notebook (pending repository upload), trusted trained best.pt, and 5–10 permitted images. Run cells in order. Enable RUN_VIDEO for a short MP4. Section 6 automatically summarizes image OCR extraction; Section 7 exports results. No personal Google Drive or manual plate labels are needed for inference. A fresh runtime avoids stale results.

## Dataset
[License plate detection dataset (10,125 images)](https://www.kaggle.com/datasets/barkataliarbab/license-plate-detection-dataset-10125-images). Reported split: 7,057 train, 2,048 validation, 1,020 test. Confirm attribution and redistribution terms before publishing assets.

## Results
Latest supplied archive: 10 images, 9 images with candidate detections, 10 candidate detections, 10 nonempty readings (100% of candidates), mean detection confidence 79.72%, mean OCR confidence 72.31%. One image had no detection. Nonempty readings can still be incorrect or incomplete. Video CSV: 216 candidate detections, 201 nonempty readings (93.06%); repeated frames are not unique vehicles. Previously reported detector test mAP50 96.8%, precision 98.8%, recall 94.0%, mAP50–95 68.7%; not independently rerun. Original targets: mAP50 70%, exact-match OCR 80%, usable vehicle frame rate 70%. Last two targets remain unmeasured. Extraction rate is not accuracy.

## Engineering decisions and limitations
Portable upload-based demo avoids retraining and personal Drive dependency. Video samples every fifth frame, up to 450 input frames or 15 seconds. Vehicle tracking and best-frame selection from the blueprint are deferred. Blur, small plates and incomplete OCR remain failure modes. A fixed independently labeled benchmark is future work.

## Documentation
- [Dependencies](requirements.txt)
- [AI usage log (review draft)](docs/AI_usage_log.md)
- [Demo script](docs/Demo_script.md)
- [Detector metrics](results/detection_metrics.csv)
- [Automatic OCR summary](results/automatic_ocr_analysis.csv)

## Submission status
Model, notebooks, permitted sample assets, presentation PDF and narrated 3–5 minute demo link still need repository upload. Do not treat the old unverified OCR evaluation as a valid accuracy result.

## Sample Video Download

The sample input video is hosted separately in [GitHub Releases](https://github.com/malekoman14-ship-it/PlateVision-Final-Build/releases) because of its large file size.

1. Open the Releases page and select the published release.
2. Under Assets, download `sample.mp4`.
3. Open the final demonstration notebook in Google Colab and run Sections 1–4.
4. In Section 5, set `RUN_VIDEO = True` and upload the downloaded MP4 when prompted.
5. Run Sections 6–7 to summarize image OCR performance and export the results, including the processed video and timestamped predictions.

The sample video is an input for testing, not the narrated project presentation.
