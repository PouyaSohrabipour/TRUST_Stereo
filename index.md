---
layout: page
title: TRUST-Stereo
permalink: /
nav: false
---

<div style="text-align: center;">
  <h2>Teacher-Assisted Robust Uncertainty-Guided Search and Transfer for Fast Stereo Matching</h2>
  <p><strong>Pouya Sohrabipour</strong>, Yihong Feng, Chaitanya Kumar Reddy Pallerla, Tuan Dang, Ngan Le, Dongyi Wang</p>
  <p>University of Arkansas</p>
  <p>arXiv Preprint · 2026</p>
  <p><a href="https://arxiv.org/abs/2611.05689">Paper</a> &nbsp; | &nbsp; <a href="https://arxiv.org/pdf/2611.05689">PDF</a></p>
</div>

## Highlights

| Inference per stereo pair | Synthetic training pairs | ETH3D Bad 1.0 |
| :-----------------------: | :----------------------: | :-----------: |
|          ~50 ms           |       1.4 million        |     2.13%     |

## Abstract

TRUST-Stereo is a fast coarse-to-fine stereo matching framework that addresses disparity propagation errors through uncertainty-guided residual search and teacher-assisted knowledge distillation. The framework adaptively relocates local cost-volume centers without expanding the search radius and transfers monocular foundation-model representations to a lightweight backbone. Experiments demonstrate strong zero-shot generalization across KITTI 2012, KITTI 2015, ETH3D and Middlebury-H.

## Methodology

### Coarse-to-fine architecture

TRUST-Stereo combines global matching at 1/16 resolution with local matching at 1/8 and 1/4 resolution, ConvGRU-based iterative disparity refinement, and monocular guidance.

### Uncertainty-Guided Residual Search Module (UGRSM)

UGRSM estimates propagated disparity reliability relative to the next-stage search radius. Predicted uncertainty modulates residual offsets to relocate local cost-volume centers without increasing the number of disparity candidates.

### Senior–Junior Teacher Assistant (SJTA)

A two-stage distillation strategy transfers representations from a pretrained Depth Anything V2 ViT-L teacher to a lightweight ViT-S student. Cross-attention and self-attention construct a teacher-enriched intermediate representation, which subsequently supervises the student through feature-level distillation. Only the lightweight student is retained at inference.

## Zero-shot generalization

| Dataset      | Metric      | SceneFlow only | 1.4M synthetic pairs |
| :----------- | :---------- | -------------: | -------------------: |
| KITTI 2012   | D1 (%)      |           4.30 |                 3.20 |
| KITTI 2012   | EPE (px)    |           0.93 |                 0.77 |
| KITTI 2015   | D1 (%)      |           5.78 |                 3.49 |
| KITTI 2015   | EPE (px)    |           1.16 |                 0.91 |
| ETH3D        | Bad 1.0 (%) |           8.79 |                 2.13 |
| Middlebury-H | Bad 2.0 (%) |          10.14 |                 6.79 |

Results from Table 1 of the preprint; lower is better. No target-domain fine-tuning is used in these evaluations.

## Fine-tuned benchmark results

| Dataset    | Metric | Error (%) |
| :--------- | :----- | --------: |
| KITTI 2012 | 3-noc  |      1.15 |
| KITTI 2012 | 3-all  |      1.52 |
| KITTI 2012 | 4-noc  |      0.87 |
| KITTI 2012 | 4-all  |      1.12 |
| KITTI 2015 | D1-bg  |      1.42 |
| KITTI 2015 | D1-fg  |      2.74 |
| KITTI 2015 | D1-all |      1.64 |

Results from Table 2 of the preprint.

## Citation

```bibtex
@article{sohrabipour2026truststereo,
  title={{TRUST-Stereo}: Teacher-Assisted Robust Uncertainty-Guided Search and Transfer for Fast Stereo Matching},
  author={Sohrabipour, Pouya and Feng, Yihong and Pallerla, Chaitanya Kumar Reddy and Dang, Tuan and Le, Ngan and Wang, Dongyi},
  journal={arXiv preprint arXiv:2611.05689},
  year={2026}
}
```
