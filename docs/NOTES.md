# Image Eval Inspector - Project Notes

## Project Goal

Build evaluation dashboard to diagnose whether model failures are due to:

- Model weakness (needs retraining)
- Data quality issues (needs relabeling)

---

## Phase 1: Data Preparation

### Step 1: Load Data

- Loaded Waymo parquet files:
  - `validation_camera_image_*.parquet` (raw images as bytes)
  - `validation_camera_box_*.parquet` (ground truth annotations)
- Initial analysis uses first 100 sequential frames.
  - Future work will include stratified sampling across diverse scenarios.

### Step 2: Match Images to Annotations

- Unique frame = segment_context_name + frame_timestamp_micros + camera_name
- Matched images to ground truth by these 3 keys
- One image can have multiple objects (multiple boxes)

### Step 3: Extract Predictions

- Ran YOLOv26 on 100 images
- YOLOv26 output: bounding boxes + confidence scores
- YOLOv26 classes (COCO): person, bicycle, car, etc.

### Step 4: Standardize Formats

- Converted YOLOv26 classes to Waymo classes:
  - person (0) → pedestrian (2)
  - bicycle (1) → cyclist (3)
  - car (2) → vehicle (1)
- Converted ground truth class IDs (1,2,3,4) to strings (vehicle, pedestrian, cyclist, other)
- Both GT and predictions now use same format:
  - center_x, center_y, size_x, size_y (center-based, Waymo format)
  - class (string)
  - confidence (predictions only)

### Step 5: Data Validation

- Frame 0: 23 GT boxes, 4 predictions
- Frame 1: 21 GT boxes, 1 prediction
- Observation: YOLOv26 misses many objects (low confidence threshold)
- This is normal and expected

---

## Phase 2: Understanding IoU (Intersection over Union)

### What is IoU?

- Measures overlap between 2 boxes (GT and prediction)
- Range: 0 (no overlap) to 1 (perfect match)
- Formula: IoU = intersection_area / union_area

### How to Calculate IoU

**Step 1: Convert center format to corners**
center_x, center_y, width, height → x1, y1, x2, y2
x1 = center_x - width/2
y1 = center_y - height/2
x2 = center_x + width/2
y2 = center_y + height/2

**Step 2: Calculate intersection (overlap)**
overlap_x = min(x2_box1, x2_box2) - max(x1_box1, x1_box2)
overlap_y = min(y2_box1, y2_box2) - max(y1_box1, y1_box2)
if overlap_x < 0 or overlap_y < 0:
    intersection_area = 0
else:
    intersection_area = overlap_x * overlap_y

**Step 3: Calculate union**
area_box1 = width1 * height1
area_box2 = width2 * height2
union_area = area_box1 + area_box2 - intersection_area

**Step 4: Calculate IoU**
iou = intersection_area / union_area

### Why IoU for Matching?

- Each prediction should match the GT box it overlaps most with
- Highest IoU = best match
- Threshold: IoU > 0.5 = good match, IoU < 0.5 = poor match

### Quality Check Insight

- High confidence (0.95) + Low IoU (0.1) = NEEDS INVESTIGATION
  - Could be: model hallucinating (false positive)
  - Could be: label is wrong (data quality issue)

---

## Phase 3: Bipartite Matching (COCO Approach)

### Step 1: Construct IoU Matrix

- Build a global N x M matrix (Rows = Predictions, Columns = GTs) of all IoU scores.
- Why: Avoids "on-the-fly" looping where early, worse predictions can "steal" a GT from a later, better-fitting prediction.

### Step 2: Global Greedy Assignment

- Flatten & Sort: Convert the matrix to a list of pairs and sort by IoU descending.
- Match Logic: Greedily lock pairs with the highest IoU. Skip if either box is already taken, or if IoU drops below threshold (e.g., < 0.5).
- Context: Use volatile array indices (matched_gt_idx) for isolated per-frame evaluation. Use persistent unique keys (matched_gt_id) for multi-frame video tracking to prevent duplicate errors.

### Step 3: Schema Update

- Store results directly in the prediction dictionary:
- matched_gt_idx (int | None): Assigned GT list index. None = False Positive.
- matched_iou (float): Final validated IoU score (0.0 if unmatched).


## Phase 4: Failure Analysis

### Visual Inspection Findings
Manually inspected missed pedestrian cases:

1. **Small/distant pedestrians**
   - Model misses pedestrians that appear very small
   - Far from camera = few pixels = hard to detect

2. **Cone misclassification**
   - Traffic cones predicted as pedestrians
   - COCO has no traffic cone class
   - Model maps vertical shapes to closest class (person)

### Root Cause: Both Data AND Model

**Data issues:**
- 100 sequential frames = low diversity
- Traffic cones/signs not labeled in Waymo GT
- Makes false positives look worse than they are

**Model issues:**
- No traffic cone class in COCO
- COCO pedestrians are large/close-up
- Waymo pedestrians are small/distant/occluded