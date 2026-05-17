# Lift-Splat-Shoot (Reproduced — Main Body Only)

PyTorch reproduction of **Lift, Splat, Shoot: Encoding Images From Arbitrary Camera Rigs by Implicitly Unprojecting to 3D** (ECCV 2020), by Jonah Philion & Sanja Fidler.

- Paper: <https://arxiv.org/abs/2008.05711>
- Project page: <https://nv-tlabs.github.io/lift-splat-shoot/>
- Upstream repo: <https://github.com/nv-tlabs/lift-splat-shoot>

This bundle contains **only the source code** (the "main body"). The pre-trained checkpoint and the nuScenes dataset are hosted separately on Google Drive — see [Required external files](#required-external-files).

---

## Reproduction status

Verified working on Windows 10 + RTX-class GPU, PyTorch ≥ 2.x.

| Phase | Status | Evidence |
|---|---|---|
| Data loading (nuScenes mini) | OK | `compile_data` returns train/val loaders |
| Model loading (`model525000.pt`) | OK | Loads via `torch.load(..., weights_only=True)` |
| BEV inference / visualization | OK | 80+ `eval######_###.jpg` produced by `viz_model_preds` |
| Reported IOU | 33.03 (paper: 32.07) | per upstream README |

---

## Local modifications vs. upstream

These are the only edits applied to the original NVIDIA code so it runs cleanly on modern PyTorch / torchvision and offline:

1. **`src/models.py` — `CamEncode.__init__`**
   - Loads EfficientNet-B0 weights from a **local file** `efficientnet-b0-355c32eb.pth` (placed at the repo root) when present, instead of always hitting the torch-hub cache. Falls back to `EfficientNet.from_pretrained("efficientnet-b0")` if the local file is missing.
   - Reason: avoids network download every run and works on air-gapped machines.

2. **`src/models.py` — `BevEncode.__init__`**
   - `resnet18(weights=None, zero_init_residual=True)` instead of the deprecated `pretrained=False` kwarg.
   - Reason: compatibility with torchvision ≥ 0.13.

3. **`src/explore.py` — `eval_model_iou` and `viz_model_preds`**
   - `torch.load(modelf, map_location=device, weights_only=True)`
   - Reason: silences the PyTorch 2.4+ FutureWarning and matches the new safe-loading default.

4. **`src/explore.py` — `viz_model_preds`**
   - Wrapped `get_nusc_maps(map_folder)` in `try/except FileNotFoundError`. If the nuScenes map-expansion pack is not downloaded, the script now prints a warning and runs **without** the map overlay (only the BEV vehicle segmentation + ego car are drawn) instead of crashing.

No model architecture, training loop, loss, or data-augmentation logic was modified — the network is bit-for-bit the upstream Lift-Splat-Shoot.

---

## Repository layout (this bundle)

```
lift-splat-shoot-mainbody/
├── main.py                 # Fire CLI entry point
├── README.md               # this file
├── LICENSE                 # NVIDIA Source Code License (unchanged)
├── requirements.txt        # pinned/loose deps
├── .gitignore
├── imgs/                   # demo gifs from upstream
│   ├── check.gif
│   └── eval.gif
└── src/
    ├── __init__.py
    ├── data.py             # NuscData / VizData / SegmentationData
    ├── explore.py          # lidar_check, cumsum_check, eval_model_iou, viz_model_preds
    ├── models.py           # CamEncode, BevEncode, LiftSplatShoot
    ├── tools.py            # geometry, augmentations, losses, IOU, map utils
    └── train.py            # training loop
```

---

## Required external files (download from Google Drive)

These are **not** in the bundle. Place them as shown:

| File | Where it goes | Size | Source |
|---|---|---|---|
| `efficientnet-b0-355c32eb.pth` | repo root | ~21 MB | EfficientNet-PyTorch release |
| `model525000.pt` | anywhere (pass via `--modelf=`) | ~58 MB | upstream Google Drive |
| nuScenes **v1.0-mini** (extracted) | `./mini/` or `./v1.0-mini/` | ~4 GB | <https://www.nuscenes.org/> |
| nuScenes **map expansion** (optional, for `viz_model_preds` overlay) | inside the dataset folder | ~150 MB | nuScenes website |

Final on-disk layout when ready to run:

```
<work_dir>/
├── lift-splat-shoot-mainbody/   # this bundle, unzipped
├── efficientnet-b0-355c32eb.pth # next to main.py OR inside the bundle root
├── model525000.pt
└── mini/                        # nuScenes v1.0-mini extracted here
    ├── maps/
    ├── samples/
    ├── sweeps/
    └── v1.0-mini/
```

---

## Setup

```bash
# Python 3.10+ recommended
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/Mac

pip install -r requirements.txt
```

---

## Usage

All commands are dispatched through `main.py` via [Fire](https://github.com/google/python-fire).

### 1. Sanity-check the data pipeline (extrinsics / intrinsics)
```bash
python main.py lidar_check mini --dataroot=./ --viz_train=False
```
Outputs `lcheck###_#####_##.jpg` showing camera images + projected LiDAR + BEV ground truth.

### 2. Evaluate IOU of the pre-trained model
```bash
python main.py eval_model_iou mini --modelf=./model525000.pt --dataroot=./ --gpuid=0
```
Expected: `{'loss': ..., 'iou': ~0.33}` on the mini-val split.

### 3. Visualize BEV predictions
```bash
python main.py viz_model_preds mini --modelf=./model525000.pt --dataroot=./ --map_folder=./mini --gpuid=0
```
Outputs `eval######_###.jpg` — one image per (batch, sample-in-batch). If the map-expansion pack is missing, the script prints a warning and continues without map overlay.

### 4. Train from scratch (optional)
```bash
python main.py train mini --dataroot=./ --logdir=./runs --gpuid=0
tensorboard --logdir=./runs --bind_all
```

### CLI argument cheatsheet
| Flag | Default | Meaning |
|---|---|---|
| `version` (positional) | — | `mini` or `trainval` |
| `--dataroot` | `/data/nuscenes` | folder **containing** `mini/` or `trainval/` |
| `--modelf` | — | path to the `.pt` checkpoint |
| `--map_folder` | `/data/nuscenes/mini` | folder containing the `maps/` subdir |
| `--gpuid` | `1` | CUDA device index, or `-1` for CPU |
| `--bsz` | `4` | batch size |
| `--nworkers` | `10` | DataLoader workers (set lower on Windows: 0–2) |

> **Windows tip:** if you hit DataLoader multiprocessing issues, append `--nworkers=0`.

---

## Citation

```bibtex
@inproceedings{philion2020lift,
    title     = {Lift, Splat, Shoot: Encoding Images From Arbitrary Camera Rigs
                 by Implicitly Unprojecting to 3D},
    author    = {Jonah Philion and Sanja Fidler},
    booktitle = {Proceedings of the European Conference on Computer Vision},
    year      = {2020},
}
```

## License

NVIDIA Source Code License — see `LICENSE`. All code copyright © 2020 NVIDIA Corporation.
