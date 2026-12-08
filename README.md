# Supplementary Material for Rebuttal: Paper #15571

**Title:** FEATURE-STATISTICS AUGMENTATION AND SPATIAL SELF-CHALLENGING FOR ONE-CLASS AUDIO-VISUAL DEEPFAKE DETECTION  
**Authors:** Qiwu Wen, Jahangir Alam (Luqia Technologies)

This file provides clear definitions of our configurations, key paired confidence intervals (including the new random-masking control), a reviewer-to-response mapping, and reference tables from the manuscript.

---

## 1. Configuration Naming Reference

To avoid internal shorthand in the response and tables, configurations are referred to by their full names:
* **`OC`**: Base one-class detector (`MSOC / OC`) with MixStyle off and RSC off.
* **`OC + MixStyle`**: One-class detector with modality-authenticity-matched MixStyle enabled and RSC off.
* **`OC + RSC`**: One-class detector with MixStyle off and OC-guided clip-spatial RSC enabled.
* **`OC + MixStyle + RSC`**: Full proposed training-time combination with both modules enabled.
* **`Random-Mask Control`**: Training-time control matching `OC + MixStyle + RSC` in MixStyle, clip/spatial mask ratios, layer placement, cross-frame sharing, and update procedure, replacing gradient-guided spatial selection with random spatial selection.

---

## 2. Key Paired Comparisons & 95% Confidence Intervals (5 Seeds)

*Note: Unadjusted 95% paired $t$-intervals over five seeds on the fixed FakeAVCeleb test split; AUROC/EER differences are in percentage points (pp).*

| Comparison / Metric | Mean / Diff | 95% CI | Notes / Seed Consistency |
| :--- | :---: | :---: | :--- |
| **(`OC + MixStyle + RSC`) − (`Random-Mask Control`)** (Macro Fusion AUROC) | `+1.274 pp` | `[-0.008, 2.556]` | 4/5 seeds positive (`Random-Mask Control` vs. `OC + MixStyle` is `-0.408 pp`, vs. `+0.866 pp` for adding RSC) |
| **(`OC + MixStyle + RSC`) − (`Random-Mask Control`)** (Macro EER) | `-1.700 pp` | `[-4.128, 0.728]` | 5/5 seeds lower EER |
| **(`OC + MixStyle + RSC`) − (`OC + MixStyle`)** (Macro Fusion AUROC) | `+0.866 pp` | `[-0.153, 1.885]` | 4/5 seeds positive |
| **(`OC + MixStyle + RSC`) − (`OC + MixStyle`)** (Macro EER) | `-1.300 pp` | `[-2.339, -0.261]` | EER reduction |
| **(`OC + MixStyle + RSC`) − (`OC + MixStyle`)** (`AC` Fusion AUROC) | `+1.108 pp` | `[-0.753, 2.969]` | 4/5 seeds positive on difficult `AC` split |
| **(`OC + MixStyle + RSC`) − (`OC`)** (`AC` Fusion AUROC) | `+3.638 pp` | `[-2.882, 10.158]` | Over `OC` baseline |
| **(`OC + MixStyle + RSC`) − (`Random-Mask Control`)** (`AC` Fusion AUROC) | `+1.650 pp` | `[-0.922, 4.222]` | Over random training mask |
| **Interaction** (Fusion AUROC) | `+0.451 pp` | `[-0.689, 1.591]` | 5-seed interaction estimate |

---

## 3. Reviewer-to-Response & Revision Mapping

| Reviewer / Item | Core Concern | Key Response & Planned Revision |
| :--- | :--- | :--- |
| **2147 (C2)**, **1263 (W4)** | Novelty &
