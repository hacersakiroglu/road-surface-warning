# Road Surface Warning

Classifies the road surface in front of a vehicle (dry / wet / snow / ice) from camera
images and turns the prediction into a driver warning. Student project, prototype only.

> **Not a safety system.** This is an educational prototype. Do not rely on it while driving.

## Why

Wet, snow-covered and icy roads increase stopping distances and skid risk. Drivers often
notice too late. A camera-based classifier can give an early warning without extra sensors.

## Status

| Component | Status |
|---|---|
| Dataset inspection and leakage check (WRD v2, RGB only) | Done |
| Leakage-free re-split and subsampling | Done |
| Baseline classifier (YOLOv8n-cls) | Done |
| Per-class evaluation and confusion matrix (baseline) | Done |
| ResNet-18 / MobileNetV3 comparison (PyTorch) | Planned |
| Own test set (Ankara dashcam recordings) | Future work |
| Temporal smoothing and warning logic | Future work |
| Real-time demo, ONNX/TFLite latency | Future work |

## Dataset

Trained on **WRD**, an RGB-IR dataset collected in Harbin, China (winter). Only the RGB
images are used. They are cropped road-surface patches, not full dashcam frames.
The data is not included in this repository.

> Mingwu, L., Yunfei, Y., Wantong, L., Wanying, Z., Jundong, W., & Zejiao, D. (2026).
> *WRD: RGB-IR dual-spectral dataset for road surface classification in severe winter*
> [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.23984476

License: CC BY 4.0. Version used: v2. See also the accompanying paper
*RGB-IR bispectral dataset for estimating tire-road friction coefficient in severe winter*
(Scientific Data).

**Classes used (4):**

| Label | WRD folders merged |
|---|---|
| `dry` | dry_asphalt, dry_concrete, dry_sand_gravel |
| `wet` | wet_asphalt, wet_concrete |
| `snow` | snow |
| `ice` | ice |

The `di_asphalt` folder was excluded because its meaning is not documented in the dataset
record.

### Data leakage in the original split

The original WRD train/val/test folders each contain frames from the same four recording
days (2025-11-26, 2025-11-27, 2025-12-30, 2026-01-15) and cover the same frame-number
ranges. The split is therefore random at frame level, and near-duplicate neighbouring
frames can end up in both train and test, which inflates accuracy.

To avoid this, the three original splits were merged and re-split by **contiguous
frame blocks** (300 frames per block, 70/15/15 per class). Frames were then subsampled
evenly in time:

| Split | Images per class | Total |
|---|---|---|
| train | 600 | 2400 |
| val | 120 | 480 |
| test | 200 | 800 |

The archive is 18.9 GB and the Zenodo server rate-limits requests, so only the selected
images are fetched with HTTP range requests that respect the `x-ratelimit-*` headers.

## Results

Baseline: YOLOv8n-cls (ImageNet-pretrained), 15 epochs, 224×224, batch 64, seed 0,
trained on the leakage-free block split described above. Test set: 800 images
(200 per class), single run.

| Class | Precision | Recall | F1 |
|---|---|---|---|
| dry | 0.960 | 0.835 | 0.893 |
| ice | 0.932 | 0.960 | 0.946 |
| snow | 0.984 | 0.950 | 0.967 |
| wet | 0.855 | 0.970 | 0.909 |

Overall accuracy: 92.9 % (743 / 800), macro F1: 0.929.

![Confusion matrix](results/confusion_yolov8n.png)

Full report: [`results/classification_report_yolov8n.txt`](results/classification_report_yolov8n.txt)

**Main error:** 29 of 200 dry images were predicted as wet (false alarms). In the
other direction, only 7 of 600 wet/snow/ice images were predicted as dry (2 of them
ice). With few independent test blocks per class and a single training run, these
numbers carry wide uncertainty and should not be read as real-world performance.

## Limitations

- Training data comes from one region and four recording days, so generalization to other
  roads, cameras and lighting is not guaranteed.
- Images are cropped road-surface patches, not full dashcam frames. Using the model on real
  dashcam video would need a road-region crop first.
- Ice is covered by the dataset, but black ice on a road that looks dry is visually subtle
  and is expected to be the hardest case.
- The test set contains only a few independent recording blocks per class, especially for
  snow, so per-class numbers have wide uncertainty.
- Subsampling means the models see only a small fraction of the available data.
- Results come from a single training run with one seed; no confidence intervals yet.
- A "dry" prediction does not mean the road is safe.

## Project structure

```
notebooks/   # Colab notebooks
src/         # data preparation, training, inference
results/     # metrics, confusion matrices, sample predictions
```

## License

Code: MIT. Dataset: see above (CC BY 4.0).
