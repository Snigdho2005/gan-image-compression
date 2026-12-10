# 📸 Object-Centric Image Compression Pipeline
### *YOLOv8-Seg + Object Stacking Atlas + Neural Refinement*

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/YOLOv8-000000?style=for-the-badge&logo=ultralytics&logoColor=white" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Colab" />
  <img src="https://img.shields.io/badge/License-AGPL--3.0-blue.svg?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="#-key-features">Key Features</a> •
  <a href="#-architecture--pipeline">Architecture</a> •
  <a href="#-configuration">Configuration</a> •
  <a href="#-notebooks--benchmarks">Notebooks</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 💡 Overview

This repository provides an end-to-end framework for **Object-Centric Image Compression**. Traditional lossy compression methods treat all pixels uniformly, leading to equal degradation across critical foreground targets and non-essential background regions. 

By utilizing **YOLOv8-Seg** segmentation and an efficient **2D Bin-Packing (Object Stacking)** technique, our pipeline isolates critical regions, packs them into a void-free spatial atlas, downsamples non-essential background details, and uses a **Neural/GAN Refinement Network** to reconstruct high-fidelity visuals while drastically reducing file size (bpp).

---

## ✨ Key Features

* 🎯 **Smart Instance Segmentation**: Powered by `YOLOv8m-seg` for high-precision mask and bounding box detection, with fallbacks for class-agnostic FFT spectral residual saliency.
* 📦 **Compact Object Packing**: Stacks extracted foreground objects tightly into an atlas, eliminating empty pixel voids to maximize compression efficiency.
* ⚡ **Asymmetric Quality Encoding**: Separately adjusts JPEG/WebP compression levels and downscaling factors for background textures versus packed object patches.
* 🛠️ **Seamless Reconstruction**: Re-stitches cropped object elements precisely onto upscaled backgrounds using lightweight JSON coordinate metadata.
* 📈 **Comprehensive Metrics Suite**: Measures quantitative and perceptual quality across PSNR, SSIM, LPIPS, and VMAF metrics.

---

## 🔄 Architecture & Pipeline

```text
               ┌───────────────────────┐
               │    Input Raw Image    │
               └───────────┬───────────┘
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
  ┌──────────────────────┐    ┌──────────────────────┐
  │ Foreground Detection │    │ Background Separation│
  │     (YOLOv8-Seg)     │    │  (Downscaled x2/x4)   │
  └──────────┬───────────┘    └──────────┬───────────┘
             │                           │
             ▼                           │
  ┌──────────────────────┐               │
  │ Object Crop Stacking │               │
  │    (Compact Atlas)   │               │
  └──────────┬───────────┘               │
             │                           │
             └─────────────┬─────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │ Joint Compression/Pack │
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │ Reconstruction & GAN   │
              │   Neural Refinement    │
              └────────────────────────┘
```

## 📓 Notebooks & Benchmarks

| Notebook | Experiment |
| --- | --- |
| [Kodak YOLOv8 Object Stacking](Kodak_YOLOv8_ObjectStacking_3.ipynb) | Original Kodak workflow |
| [NYU Train/Test](nyu_dataset_YOLOv8_ObjectStacking_4_Train_Test.ipynb) | Original NYU training and evaluation |
| [Comparison Table](comparison_table__YOLOv8_ObjectStacking_9.ipynb) | Original comparison workflow |
| [YOLOv8 + GAN ablation experiments](yolov8-gan-4.ipynb) | Revised experiments for manuscript Section 3.4 |

Run the revised notebook from the top in a Python Jupyter environment with network access for dependencies, model weights, and datasets. A CUDA GPU is recommended for training. Section 10 runs the component ablation on the first 10 Kodak images. Section 10b runs the three-fold Kodak cross-validation and compares it with NYU-trained refinement. Section 10c sweeps loss weights and residual scale.

**Codec benchmark caveat.** The HEVC-SCC benchmark can fall back to HEVC-Main (x265) while retaining the HEVC-SCC label. Treat that row as unverified for HEVC-SCC, including any cached results. Saved cell outputs were cleared from this notebook.

## Credits

This repository builds on [the original project by parthabhakatppb](https://github.com/parthabhakatppb/GAN-BASED-IMAGE-COMPRESSION-AND-RECONSTRUCTION-). The YOLOv8 GAN ablation notebook, `yolov8-gan-4.ipynb`, was added by Snigdho2005.
