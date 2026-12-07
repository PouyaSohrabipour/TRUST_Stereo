
---
layout: page
title: TRUST-Stereo
permalink: /index.html
description: Real-time stereo matching
nav: false
---
---

<div style="text-align: center; margin-top: 30px;">

<h1><strong>TRUST-Stereo</strong></h1>

<h3>Teacher-Assisted Robust Uncertainty-Guided Search and Transfer for Fast Stereo Matching</h3>

<p style="font-size: 18px;">
<strong>Pouya Sohrabipour</strong>,
Yihong Feng,
Chaitanya Kumar Reddy Pallerla,
Tuan Dang,
Ngan Le,
Dongyi Wang
</p>

<p>University of Arkansas</p>

<p><strong>arXiv Preprint · 2026</strong></p>

<p>
<a href="https://arxiv.org/abs/2611.05689" target="_blank">📄 Paper</a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<a href="https://arxiv.org/pdf/2611.05689" target="_blank">PDF</a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<a href="https://github.com/PouyaSohrabipour" target="_blank">GitHub Profile</a>
</p>

</div>

---

## Highlights

| Inference Time | Synthetic Training Pairs | ETH3D Bad 1.0 |
| :---: | :---: | :---: |
| **~50 ms** | **1.4 Million** | **2.13%** |

## Abstract

Coarse-to-fine stereo matching enables efficient disparity estimation but remains sensitive to errors in propagated disparity, which may place ground-truth correspondences outside subsequent local search ranges.

We introduce **TRUST-Stereo**, a fast and robust stereo matching framework that addresses this limitation through uncertainty-guided residual search and teacher-assisted knowledge distillation.

Our proposed Uncertainty-Guided Residual Search Module (UGRSM) estimates the reliability of propagated disparity and adaptively relocates local cost-volume centers without increasing the search radius.

Additionally, a two-stage Senior–Junior Teacher Assistant (SJTA) knowledge distillation strategy transfers rich monocular representations from a large vision foundation model to a lightweight backbone.

TRUST-Stereo demonstrates strong zero-shot generalization across KITTI 2012, KITTI 2015, ETH3D, and Middlebury while maintaining inference at approximately 50 ms per stereo pair.

---

## Methodology

### 1. TRUST-Stereo Architecture

TRUST-Stereo employs a coarse-to-fine recurrent stereo matching architecture with three refinement stages at 1/16, 1/8, and 1/4 of the input resolution.

The framework integrates:

- Global matching at the coarsest resolution.
- Uncertainty-guided local cost-volume construction.
- ConvGRU-based iterative disparity refinement.
- Lightweight monocular foundation-model guidance.
- Mono-stereo mutual refinement.

### 2. Uncertainty-Guided Residual Search Module (UGRSM)

Conventional coarse-to-fine stereo matching relies heavily on accurate disparity propagation between resolution stages.

UGRSM predicts the reliability of propagated disparity relative to the subsequent local search radius and generates uncertainty-guided residual offsets to relocate the local search centers.

This improves correspondence coverage without expanding the search radius or increasing the number of disparity candidates.

### 3. Senior–Junior Teacher Assistant (SJTA)

SJTA transfers knowledge from a pretrained Depth Anything V2 ViT-L teacher to a lightweight ViT-S student.

- **Stage 1:** Cross-attention and self-attention construct a teacher-enriched intermediate representation.
- **Stage 2:** The Senior Teacher Assistant supervises the lightweight student through feature-level distillation.

Only the lightweight student is retained during inference, avoiding additional distillation-related computational overhead.

---

## Zero-Shot Generalization

TRUST-Stereo is evaluated on four real-world stereo benchmarks without target-domain fine-tuning.

### SceneFlow-Only Training

| Dataset | Metric | TRUST-Stereo |
| :--- | :--- | ---: |
| KITTI 2012 | D1 (%) | 4.30 |
| KITTI 2012 | EPE (px) | 0.93 |
| KITTI 2015 | D1 (%) | 5.78 |
| KITTI 2015 | EPE (px) | 1.16 |
| ETH3D | Bad 1.0 (%) | 8.79 |
| Middlebury-H | Bad 2.0 (%) | 10.14 |

### Million-Scale Synthetic Training

Using approximately 1.4 million synthetic stereo pairs without real-world pseudo-labeled training data:

| Dataset | Metric | TRUST-Stereo |
| :--- | :--- | ---: |
| KITTI 2012 | D1 (%) | 3.20 |
| KITTI 2012 | EPE (px) | 0.77 |
| KITTI 2015 | D1 (%) | 3.49 |
| KITTI 2015 | EPE (px) | 0.91 |
| ETH3D | Bad 1.0 (%) | 2.13 |
| Middlebury-H | Bad 2.0 (%) | 6.79 |

All values are reported in Table 1 of the arXiv manuscript. Lower values indicate better performance.

---

## Fine-Tuned Benchmark Results

### KITTI 2012

| 3-noc | 3-all | 4-noc | 4-all |
| ---: | ---: | ---: | ---: |
| 1.15% | 1.52% | 0.87% | 1.12% |

### KITTI 2015

| D1-bg | D1-fg | D1-all |
| ---: | ---: | ---: |
| 1.42% | 2.74% | **1.64%** |

---

## Citation

If you find our research useful, please consider citing:

```bibtex
@article{sohrabipour2026truststereo,
  title={TRUST-Stereo: Teacher-Assisted Robust
         Uncertainty-Guided Search and Transfer
         for Fast Stereo Matching},
  author={Sohrabipour, Pouya and
          Feng, Yihong and
          Pallerla, Chaitanya Kumar Reddy and
          Dang, Tuan and
          Le, Ngan and
          Wang, Dongyi},
  journal={arXiv preprint arXiv:2611.05689},
  year={2026}
}
```

---

<div style="text-align: center;">
University of Arkansas · 2026
</div>
