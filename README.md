# Road Surface Warning

Classifies the road surface in front of a vehicle (dry / wet / snow) from camera frames
and turns the prediction into a driver warning. Student project, prototype only.

> **Not a safety system.** This is an educational prototype. Do not rely on it while driving.

## Why

Wet and snow-covered roads increase stopping distances and skid risk. Drivers often
notice too late. A camera-based classifier can give an early warning without extra sensors.

## Status

| Component | Status |
|---|---|
| Dataset preparation (WRD v2, RGB only) | In progress |
| Baseline classifier (YOLOv8n-cls) | Planned |
| ResNet-18 / MobileNetV3 comparison (PyTorch) | Planned |
| Per-class evaluation and confusion matrix | Planned |
| Own test set (Ankara dashcam recordings) | Planned |
| Temporal smoothing and warning logic | Planned |
| Real-time demo, ONNX/TFLite latency | Planned |

## Dataset

Trained on **WRD**, an RGB-IR dataset collected in Harbin, China (winter). Only the RGB
images are used. The data is not included in this repository.

> Mingwu, L., Yunfei, Y., Wantong, L., Wanying, Z., Jundong, W., & Zejiao, D. (2026).
> *WRD: RGB-IR dual-spectral dataset for road surface classification in severe winter*
> [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.23984476

License: CC BY 4.0. Version used: v2.

Classes used: (fill in after checking the dataset structure).

## Results

(Metrics table: per-class precision / recall / F1, confusion matrix, latency.)

## Limitations

- Training data comes from one region and one winter season, so generalization to other
  roads, cameras and lighting is not guaranteed.
- (Ice is / is not covered by this dataset: fill in.)
- A "dry" prediction does not mean the road is safe, thin ice can be hard to see.

## Project structure

```
notebooks/   # Colab notebooks
src/         # data preparation, training, inference
results/     # metrics, confusion matrices, sample predictions
```

## License

Code: MIT. Dataset: see above (CC BY 4.0).
