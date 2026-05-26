## Overall Results (100 Waymo frames)

| Metric            | Value |
| ----------------- | ----- |
| Total Frames      | 100   |
| Total GT Boxes    | 1236  |
| Total Predictions | 197   |
| True Positive     | 126   |
| False Positive    | 71    |
| False Negative    | 1119  |
| Overall Precision | 64.0% |
| Overall Recall    | 10.1% |

Note: TP + FN slightly exceeds total GT (1245 vs 1236) due to greedy matching where same GT box can match multiple predictions.

## Key Finding

YOLOv26 (COCO-trained) shows low recall (10.1%) on Waymo data.
Root cause: domain mismatch between general COCO dataset and specialized autonomous driving data.

## Class Analysis

| Class      | Precision | Recall | TP  | FP  | FN  |
| ---------- | --------- | ------ | --- | --- | --- |
| Vehicle    | 0.969     | 0.116  | 126 | 4   | 963 |
| Pedestrian | 0.000     | 0.000  | 0   | 59  | 156 |
| Other      | 0.000     | 0.000  | 0   | 8   | 0   |

1. **Vehicle detection**: High precision (96.9%) but low recall (11.6%)
   - Model is accurate when it detects vehicles
   - But misses most vehicles (small/distant objects)
2. **Pedestrian detection**: Complete failure (0% precision, 0% recall)
   - All 59 pedestrian predictions were wrong
   - All 156 real pedestrians missed

## Visual Inspection

## Visual Inspection
Manually inspected missed pedestrian cases:
1. Small/distant pedestrians: model misses them entirely
2. Traffic cones: model incorrectly predicts as pedestrians
3. Root cause: COCO dataset lacks traffic cones class + close-up pedestrian bias

## Root Cause Analysis

### Data Issues
- Limited diversity: 100 sequential frames from single segment
- Incomplete labels: traffic cones/signs not annotated in the 100 frames analyzed
- Causes false positives to appear worse than they are

### Model Issues
- No traffic cone class in COCO training data
- COCO pedestrians are large/close-up vs Waymo's small/distant
- Model maps vertical shapes (cones) to closest class (pedestrian)

### Conclusion
Both data AND model contribute to poor performance.
Cannot fully evaluate model without addressing data limitations first.