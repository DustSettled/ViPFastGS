# ViPFastGS

ViPFastGS is a dynamic 3D Gaussian Splatting project for reconstructing and rendering time-varying scenes. The codebase extends a canonical Gaussian representation with learned deformation fields, affine velocity fields, FastGS-guided densification/pruning, and optional MPM-based physics regularization.

The main goal is to improve dynamic Gaussian training and rendering efficiency while keeping motion physically more plausible for dynamic objects and indoor dynamic scenes.

## Repository Structure

```text
.
├── train_gui.py                         # Main training entry, with optional DearPyGui viewer
├── render.py                            # Render train/val/test and interpolation videos
├── metrics.py                           # SSIM, PSNR, MAE-PSNR, LPIPS evaluation
├── seg.py                               # Gaussian clustering/segmentation utility
├── arguments/                           # CLI argument groups
├── gaussian_renderer/                   # Python render wrapper around CUDA rasterizer
├── scene/                               # Dataset loading, cameras, GaussianModel, DeformModel
├── utils/                               # Losses, FastGS scoring, physics/PINNs/velocity utilities
├── mpm_core/                            # MPM simulator, physics state, materials, kernels
├── submodules/
│   ├── diff-gaussian-rasterization_fastgs/
│   ├── simple-knn/
│   └── fused-ssim/
├── tests/                               # Lightweight utility tests
├── env.yml                              # Conda environment skeleton
├── requirements.txt                     # Python package pins
└── train.sh                             # Example training/evaluation commands
```

## Environment Setup

### 1. Create Conda Environment

```bash
conda create -n vipfast python=3.10
conda activate vipfast
```

### 2. Install PyTorch

Install the PyTorch build that matches your CUDA driver/toolkit. Example for CUDA 12.4:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
```

### 3. Install Runtime Utilities

Some scripts import optional utilities that are not pinned in `requirements.txt`:

```bash
pip install dearpygui opencv-python warp-lang
```

### 4. Build CUDA Submodules

From the repository root:

```bash
pip install ./submodules/simple-knn
pip install ./submodules/fused-ssim
pip install ./submodules/diff-gaussian-rasterization_fastgs
pip install -r requirements.txt
```

## Data Preparation

The loader supports several dataset layouts:

- COLMAP: directory contains `sparse/`
- Blender/D-NeRF: directory contains `transforms_train.json`
- DTU-style: directory contains `cameras_sphere.npz`
- Nerfies/HyperNeRF: directory contains `dataset.json`
- Plenoptic Video: directory contains `poses_bounds.npy`

Set `-s` or `--source_path` to the dataset root. Outputs are written to `-m` or `--model_path`.

## Training

Basic command:

```bash
bash train_eval.sh
```

## Rendering

Render a trained model:

```bash
python render.py \
  -m output/your_experiment \
  --mode render \
  --skip_train
```

Rendered images are saved under:

```text
output/your_experiment/{train,val,test}/ours_<iteration>/
├── renders/
├── gt/
└── depth/
```

## Evaluation

Compute metrics on the rendered test split:

```bash
python metrics.py -m output/your_experiment -s test --half_res
```

For validation:

```bash
python metrics.py -m output/your_experiment -s val --half_res
```

The script writes:

```text
results_<split>_halfres.json
per_view_<split>_halfres.json
```

## Segmentation Utility

Gaussian clustering can be run after training:

```bash
python seg.py -m output/your_experiment --K 3 --vis
```

This is useful for inspecting motion groups or object-level dynamic components.

## Citation

This repository uses and modifies components from 3D Gaussian Splatting and its CUDA rasterization pipeline. If you use this code for research, also cite the original 3DGS work and any relevant upstream methods used by your experiment.

