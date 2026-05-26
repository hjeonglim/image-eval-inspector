# Image Eval Inspector

Analysis pipeline that evaluates YOLOv26 object detection on Waymo
autonomous driving data. Helps ML engineers distinguish between
model problems and data quality issues.

---

## Problem

When a computer vision model fails, is it because:

- **Model is weak?** → improve training
- **Data is bad?** → improve labels
- **Both?** → prioritize correctly

This tool answers that question systematically.

---

## What I Built

- Loaded Waymo Open Dataset (camera images + ground truth annotations)
- Ran YOLOv26 object detection on 100 validation frames
- Implemented IoU-based matching (predictions vs ground truth)
- Calculated per-frame quality metrics (precision, recall, TP/FP/FN)
- Analyzed failure patterns through class analysis + visual inspection

---

## Key Results

### Overall Performance

| Metric            | Value |
| ----------------- | ----- |
| Total Frames      | 100   |
| Total GT Boxes    | 1,236 |
| Total Predictions | 197   |
| Precision         | 64.0% |
| Recall            | 10.1% |

### Per-Class Performance

| Class      | Precision | Recall | TP  | FP  | FN  |
| ---------- | --------- | ------ | --- | --- | --- |
| Vehicle    | 96.9%     | 11.6%  | 126 | 4   | 963 |
| Pedestrian | 0.0%      | 0.0%   | 0   | 59  | 156 |
| Other      | 0.0%      | 0.0%   | 0   | 8   | 0   |

---

## Key Findings

Two distinct failure patterns identified through visual inspection:

1. **Small/distant pedestrians missed**

   - Model misses pedestrians that appear small in frame
   - COCO training data has large close-up pedestrians
   - Waymo has small, distant, occluded pedestrians

2. **Traffic cones misclassified as pedestrians**
   - COCO has no traffic cone class
   - Model maps vertical shapes to closest known class

### Root Cause: Both Data AND Model

**Data issues:**

- 100 sequential frames from single segment (low diversity)
- Traffic cones/signs not labeled in the 100 frames analyzed
  Further investigation needed to confirm if this applies to full Waymo dataset
- Limits evaluation accuracy

**Model issues:**

- No traffic cone class in COCO training data
- Training distribution mismatch (close-up vs distant objects)

---

## Next Step

- **Improve annotation coverage** by investigating whether
  traffic cones/signs are labeled in other Waymo segments
- **Scale to 1000+ diverse frames** with stratified sampling
  (different segments, weather, time of day) to validate findings
- **Build interactive dashboard** for visual exploration
  of failure patterns per frame
- **Test domain-specific model** fine-tune YOLOv26 on
  Waymo data to measure impact of domain mismatch

See [FINDINGS.md](docs/FINDINGS.md) for detailed analysis.
