# image-eval-inspector

## Results

Analyzed 100 Waymo validation frames using YOLOv8 as reference model:

- **Precision**: 64.0% (when model detects, usually correct)
- **Recall**: 10.1% (model misses 90% of objects)
- **Root Cause**: Domain mismatch (COCO vs autonomous driving)
- **Implication**: Model needs fine-tuning on driving data

See [FINDINGS.md](docs/FINDINGS.md) for detailed analysis.
