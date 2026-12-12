
# YOLO11s UAV Detection - Training Report

## Model

- Architecture: YOLO11s
- Task: Object Detection
- Classes: 1 (iha)
- Parameters: 9,428,179
- GFLOPs: 21.7
- Image Size: 640

## Training Configuration

- Epochs: 100
- Batch Size: 16
- Optimizer: AdamW
- Initial Learning Rate: 0.002
- Weight Decay: 0.0005
- Seed: 0

## Validation Performance

- Precision: 0.95257
- Recall: 0.95957
- mAP50: 0.97236
- mAP50-95: 0.66188

## Best Epoch

- Epoch: 87
- Precision: 0.95257
- Recall: 0.95957
- mAP50: 0.97236
- mAP50-95: 0.66188

## Files

- training_metrics.csv: Complete training history
- performance_report.json: Model and validation information
- training_curves.png: Training and validation losses
- validation_metrics.png: Precision, Recall and mAP
- learning_rate.png: Learning rate schedule
- best_epoch.json: Best epoch information

## Dataset

The dataset is maintained separately on Kaggle.
No dataset images are included in this repository.
