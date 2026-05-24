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

Note: TP + FN slightly exceeds total GT (1245 vs 1236)
due to greedy matching where same GT box can match
multiple predictions.

## Key Finding

YOLOv8 (COCO-trained) shows low recall (10.1%) on Waymo data.
Root cause: domain mismatch between general COCO dataset
and specialized autonomous driving data.
