# 📍 FADIM

Official repository for the PyTorch implementation of our paper. 🤩

> **On the Feasibility of Identity Manipulation for Diffusion-Based Face Privacy Preservation**  
> Xuemei Jia<sup>1</sup>, Jiawei Du<sup>2</sup>, Jiawei Liu<sup>1</sup>, Xin Zhang<sup>2</sup>, Jun Chen<sup>1</sup>, Zheng Wang<sup>1,*</sup>, Joey Tianyi Zhou<sup>3,2</sup>  
> <sup>1</sup> Wuhan University · <sup>2</sup> A*STAR · <sup>3</sup> Singapore Management University  
> <sup>*</sup> Corresponding author

**Code release:** The implementation and reproduction instructions are being prepared for release.

<!-- Add the verified paper link and publication details to the title above. -->

## 📝 Abstract

Face privacy preservation aims to suppress identity-related information while maintaining realistic facial appearance, for which diffusion models have recently emerged as a powerful paradigm. However, identity manipulation under diffusion-based generation exhibits inconsistent behavior during denoising, where certain perturbations are progressively attenuated while others are amplified into unstable distortions. This phenomenon suggests that identity manipulation can be affected by the underlying diffusion denoising dynamics. In this work, we study identity manipulation under such dynamics and empirically observe that effective perturbations tend to occupy an intermediate operating regime along the denoising trajectory. Building on this insight, we propose **FADIM (Feasibility-Aware Diffusion-based Identity Manipulation)**. The framework anchors latent updates to a reference diffusion state and regularizes optimization toward a local neighborhood, supporting effective identity suppression while controlling visual degradation. Extensive experiments demonstrate strong robustness and competitive image quality over existing diffusion-based face privacy methods.

<!--
Add the method figure here once the image is available:
![FADIM overview](docs/assets/overview.png)
-->

## 👩🏻‍💻 Usage and Examples

The workflow below outlines the preparation, generation, and evaluation stages. Executable examples will be added alongside the public implementation.

### Environment 🌏

The current dependency specification includes:

- PyTorch: `2.2.1+cu121`
- Torchvision: `0.17.1+cu121`
- Diffusers: `0.9.0`

The complete environment specification and installation instructions will accompany the code release.

### Prepare Models and Data 📂

We follow the asset preparation workflow of [WDP / Facial Privacy Protection](https://github.com/parham1998/Facial-Privacy-Protection), with the directory layout adapted to FADIM. Run the preparation commands from the FADIM repository root after the source code is released.

**1. Download the face recognition models**

Download the asset archive provided by [AMT-GAN](https://github.com/CGCL-codes/AMT-GAN#setup): [Google Drive](https://drive.google.com/file/d/1Vuek5-YTZlYGoeoqyM5DlvnaXMeii4O8/view?usp=sharing) or [Baidu Netdisk](https://pan.baidu.com/s/1hiIV1GVZTwV1o2Q4DfC2Cg) (extraction code: `1bpv`). The archive contains pretrained face recognition models and a CelebA-HQ evaluation subset.

Extract the archive and place the recognition checkpoints in `assets/face_recognition_models/`. FADIM loads the following filenames:

| Recognition model | Checkpoint filename |
| :--- | :--- |
| IRSE50 | `irse50.pth` |
| IR152 | `ir152.pth` |
| FaceNet | `facenet.pth` |
| MobileFace | `mobile_face.pth` |

Keep the corresponding model definitions (`irse.py`, `ir152.py`, and `facenet.py`) in the same directory. For black-box verification, one recognition model is held out for evaluation and the other three are used as surrogates.

**2. Prepare the Stable Diffusion model**

FADIM uses **Stable Diffusion 2 Base**. Prepare a complete local checkpoint in **Hugging Face Diffusers format**, for example under `assets/stable-diffusion-2-base/`. The directory must contain `model_index.json` and the model components, including `unet/`, `vae/`, `text_encoder/`, `tokenizer/`, and `scheduler/`. Retain any additional components referenced by `model_index.json`.

When running `main_group.py`, set `--sd_model_path assets/stable-diffusion-2-base`, or replace this path with your existing local model directory. The loader expects a complete Diffusers directory; a standalone `.ckpt` or `.safetensors` file requires conversion before use.

<!-- Add a verified public Stable Diffusion 2 Base download source before the code release. -->

**3. Prepare and align the datasets**

- **CelebA-HQ:** Use the evaluation images from the AMT-GAN assets. The manuscript evaluates a subset of 1,000 images. Put the unaligned source images in `assets/datasets/CelebA-HQ/`.
- **LADN:** Obtain the dataset from the [official LADN repository](https://github.com/wangguanzhi/LADN#download-makeup-dataset). Use the non-makeup images as inputs; the manuscript evaluates 332 samples. Place the unaligned images in `assets/datasets/LADN_raw/`.
- **LFW:** Prepare the original LFW images for the identification experiments. A [download mirror](https://ndownloader.figshare.com/files/5976018) is referenced by the [scikit-learn LFW loader](https://github.com/scikit-learn/scikit-learn/blob/main/sklearn/datasets/_lfw.py). The manuscript uses 1,000 identities, with a gallery image and a different probe image for each identity. Preserve the identity labels when organizing these images.

Align the source images before protection. For example:

```bash
python align.py --input_imgs_path assets/datasets/CelebA-HQ --output_imgs_path assets/datasets/CelebA-HQ_align
python align.py --input_imgs_path assets/datasets/LADN_raw --output_imgs_path assets/datasets/LADN_align
```

The script uses dlib's 68-point facial landmarks and writes aligned **256 × 256 PNG** images. It downloads and caches the landmark predictor under `temp/` on the first run. Each input directory should contain image files directly; process nested folders separately. Check the generated images, as inputs without detected faces produce no aligned output.

For the four-target verification protocol, organize the selected aligned images into subdirectories named `1`, `2`, `3`, and `4`. Each group corresponds to the target identity with the same index. The current `main_group.py` uses:

- `--dataset_name CelebA` → `assets/datasets/CelebA-HQ_align_group/`
- `--dataset_name LADN` → `assets/datasets/LADN/`

Use the same sample lists and group assignments to reproduce the reported results. The exact benchmark split files are pending the code release.

**4. Organize the assets**

The verification assets should have the following layout. Raw and intermediate alignment folders can be kept alongside these directories.

```text
assets/
├── datasets/
│   ├── CelebA-HQ_align_group/
│   └── LADN/
├── face_recognition_models/
│   ├── facenet.py
│   ├── facenet.pth
│   ├── ir152.py
│   ├── ir152.pth
│   ├── irse.py
│   ├── irse50.pth
│   └── mobile_face.pth
├── stable-diffusion-2-base/
│   ├── model_index.json
│   ├── scheduler/
│   ├── text_encoder/
│   ├── tokenizer/
│   ├── unet/
│   ├── vae/
│   └── ...
├── target_images/
├── test_images/
└── obfs_target_images/           # optional: WDP-style obfuscation
```

LFW identification uses a separate gallery/probe setup and is configured through its own image paths and pair metadata.

**5. Prepare the target and test images**

For the default four-target protocol, use the reference images from the [WDP assets](https://github.com/parham1998/Facial-Privacy-Protection/tree/main/assets). Place the optimization targets in `assets/target_images/` and the corresponding evaluation images in `assets/test_images/`:

| Target / group index | Target image | Test image |
| :---: | :--- | :--- |
| `1` | `005869.jpg` | `008793.jpg` |
| `2` | `085807.jpg` | `047073.jpg` |
| `3` | `116481.jpg` | `055622.jpg` |
| `4` | `169284.jpg` | `166607.jpg` |
| `5` | ······


Each target/test pair contains different photographs of the same identity. The target image guides optimization, while the test image is used for verification. Keep the supplied reference images at their original resolution and filenames: the default loader applies fixed crop coordinates to these images.

### Generate Protected Images 🏃🏻‍♀️

FADIM obtains a reference latent through partial DDIM inversion, adapts the denoising model with LoRA, and optimizes identity changes using reference-latent regularization and attention consistency. The output is a protected face image that balances identity suppression and visual fidelity.

<!-- Add verified generation commands and their output locations here after the entry points are finalized. -->

### Evaluate Protection and Image Quality 🧮

Evaluate the protected images against held-out recognition models. We report **protection success rate (PSR)** for verification, **rank-based metrics** for identification, and **FID, PSNR, and SSIM** for image quality.

<!-- Add verified evaluation commands here with the matching dataset and recognition protocol. -->

## 📊 Results

Selected FADIM results from the manuscript are shown below. All success rates are percentages, and higher values indicate stronger performance under the stated protocol.

### Black-box Face Verification

For each evaluated model, the other three recognition models serve as surrogates. Verification thresholds are calibrated at **FAR = 0.01**. This target-conditioned protocol measures manipulation strength and transferability.

| Dataset | IRSE50 | IR152 | FaceNet | MobileFace |
| :--- | ---: | ---: | ---: | ---: |
| CelebA-HQ | 89.98 | 68.34 | 59.32 | 91.18 |
| LADN | 96.69 | 74.10 | 64.76 | 97.29 |

### Untargeted Face Identification

On LFW, **R1-U** and **R5-U** measure the proportion of protected probes whose source identity is absent from the top-1 and top-5 retrieval results, respectively.

| Recognition model | R1-U (%) | R5-U (%) |
| :--- | ---: | ---: |
| IRSE50 | 97.70 | 96.10 |
| IR152 | 98.50 | 97.30 |
| FaceNet | 97.10 | 92.09 |
| MobileFace | 97.90 | 95.40 |
| **Average** | **97.80** | **95.22** |

The manuscript also includes targeted identification results, image quality comparisons, commercial recognition API evaluations, robustness analyses, and ablation studies.

<!--
Add qualitative results here once the image is available:
![Qualitative comparison of protected face images](docs/assets/qualitative_comparison.png)
-->

## 🙋🏻‍♀️ Citation

If FADIM contributes to your research, please cite our paper. The paper link and BibTeX entry will be added here once the bibliographic details are confirmed.

<!-- Add the verified BibTeX entry here, matching the title and author order above. -->

## 🤝 Acknowledgements

Our implementation builds on [WDP / Facial Privacy Protection](https://github.com/parham1998/Facial-Privacy-Protection) and [Prompt-to-Prompt](https://github.com/google/prompt-to-prompt). We also thank [AMT-GAN](https://github.com/CGCL-codes/AMT-GAN) for the face recognition resources and evaluation protocol used in this line of work.

