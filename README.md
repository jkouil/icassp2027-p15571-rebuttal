# Supplementary Material for Rebuttal: Paper #15571

**Title:** FEATURE-STATISTICS AUGMENTATION AND SPATIAL SELF-CHALLENGING FOR ONE-CLASS AUDIO-VISUAL DEEPFAKE DETECTION  
**Authors:** Qiwu Wen, Jahangir Alam (Luqia Technologies)[cite: 1]

This file provides clear definitions of our configurations, key paired confidence intervals (including the new random-masking control), a reviewer-to-response mapping, and reference tables from the manuscript[cite: 1, 3, 4].

---

## 1. Configuration Naming Reference

To avoid internal shorthand in the response and tables, configurations are referred to by their full names:
* **`OC`**: Base one-class detector (`MSOC / OC`) with MixStyle off and RSC off[cite: 1, 3, 4].
* **`OC + MixStyle`**: One-class detector with modality-authenticity-matched MixStyle enabled and RSC off[cite: 1, 4].
* **`OC + RSC`**: One-class detector with MixStyle off and OC-guided clip-spatial RSC enabled[cite: 1, 4].
* **`OC + MixStyle + RSC`**: Full proposed training-time combination with both modules enabled[cite: 1, 4].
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
| **2147 (C2)**, **1263 (W4)** | Novelty & adaptation vs. existing MixStyle / RSC; ablation coverage | Global fake labels do not always match per-modality authenticity (`B` vs. `C`). MixStyle matches donors by modality authenticity with clip-consistent transformations; RSC uses visual OC heads/labels and shared masks for spatial selection. Added `Random-Mask Control`; explicitly scope remaining unablated design factors[cite: 1]. |
| **2147 (C3/C4)**, **1263 (W1)**, **5BBC (W1)** | Held-out OOD protocol, `AC` difficulty, multi-seed stability, development feedback, excluded E/F | Held-out `C faceswap` and `D faceswap-wav2lip` make cross-recipe OOD (`AC` in particular) challenging; 5-seed runs reduce single-run randomness[cite: 1, 3]. Visual features show stronger spatial-cue sensitivity while audio is comparatively strong, motivating visual-only RSC[cite: 1, 2]. FAC feedback guided focusing on OC and selecting `OC + MixStyle + RSC`, while checkpoints use source-validation fusion AUROC[cite: 1, 3]. E/F were excluded due to FreeVC reproduction issues locally[cite: 3]. Scope generalization claims to evaluated protocol. |
| **2147 (C5)**, **1263 (W3/W4)**, **5BBC (W2/W3)** | General regularization vs. spatial selection; paired CIs; conclusion phrasing | Added `Random-Mask Control` (`+1.274 pp` macro fusion AUROC, 95% CI `[-0.008, 2.556]`, 4/5 positive). Reported paired 95% $t$-intervals across metrics and interaction (`+0.451 pp`, `[-0.689, 1.591]`). Replace `"complementary gains"` with metric-specific wording. |
| **1263 (W2)** | Fairness of baseline comparisons | Core ablations (`OC` variants) share encoders, OC objectives, and continuous fusion[cite: 1, 3]. `CE`, `MRDF`, and `MSCT` entries are common-framework adaptations rather than native full-system reproductions[cite: 3, 4]. |

---

## 4. Manuscript Reference Tables

### Table 1: Same-Framework Results (Mean ± Sample SD over 5 Seeds)
AUROC/EER in %; minDCF is normalized; OOD averages AC/AD[cite: 3].

| Method | AC AUROC ↑ | AC EER ↓ | AC minDCF ↓ | AD AUROC ↑ | AD EER ↓ | AD minDCF ↓ | OOD Macro AUROC ↑ | OOD Macro EER ↓ | OOD Macro minDCF ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MSOC / OC | 53.6 ± 3.3 | 48.6 ± 3.6 | 0.870 ± 0.032 | 98.2 ± 1.2 | 5.6 ± 3.3 | 0.098 ± 0.049 | 75.9 ± 2.1 | 27.1 ± 2.9 | 0.484 ± 0.034 |
| IOC (fixed scales) | 55.1 ± 4.8 | 47.4 ± 4.1 | 0.816 ± 0.056 | 98.7 ± 0.7 | 5.8 ± 2.2 | 0.090 ± 0.032 | 76.9 ± 2.6 | 26.6 ± 3.1 | 0.453 ± 0.043 |
| DOC (Eq. 4 L2) | 53.2 ± 2.5 | 49.2 ± 2.4 | 0.876 ± 0.046 | 98.8 ± 0.8 | 4.8 ± 1.9 | 0.074 ± 0.028 | 76.0 ± 1.1 | 27.0 ± 1.2 | 0.475 ± 0.017 |
| ACS | 49.5 ± 6.4 | 49.6 ± 4.3 | 0.872 ± 0.034 | 90.4 ± 4.1 | 19.2 ± 5.2 | 0.266 ± 0.074 | 70.0 ± 1.9 | 34.4 ± 0.8 | 0.569 ± 0.023 |
| CE heads | 49.4 ± 3.7 | 50.8 ± 4.3 | 0.900 ± 0.054 | 96.4 ± 2.1 | 8.6 ± 4.2 | 0.142 ± 0.084 | 72.9 ± 0.9 | 29.7 ± 1.3 | 0.521 ± 0.019 |
| MRDF-CMR adapt. | 49.5 ± 3.5 | 50.0 ± 4.3 | 0.906 ± 0.044 | 96.6 ± 2.0 | 8.4 ± 4.4 | 0.148 ± 0.077 | 73.0 ± 0.9 | 29.2 ± 1.3 | 0.527 ± 0.019 |
| MRDF-CMR/WMR adapt. | 51.9 ± 4.0 | 49.0 ± 3.7 | 0.874 ± 0.044 | 96.8 ± 2.0 | 8.0 ± 4.1 | 0.134 ± 0.079 | 74.3 ± 2.3 | 28.5 ± 2.0 | 0.504 ± 0.036 |
| MSCT adapt. | 47.4 ± 2.5 | 52.0 ± 2.6 | 0.914 ± 0.011 | 97.4 ± 1.4 | 7.4 ± 3.1 | 0.118 ± 0.057 | 72.4 ± 1.2 | 29.7 ± 0.8 | 0.516 ± 0.031 |
| IOC + MS (Ours ablation) | 53.6 ± 4.5 | 48.0 ± 4.0 | 0.872 ± 0.064 | 98.2 ± 0.9 | 6.0 ± 1.4 | 0.104 ± 0.038 | 75.9 ± 2.5 | 27.0 ± 2.9 | 0.488 ± 0.041 |
| OC + MS (Ours ablation) | 56.2 ± 1.8 | 46.4 ± 1.9 | 0.830 ± 0.025 | 98.6 ± 0.8 | 4.4 ± 1.5 | 0.082 ± 0.030 | 77.4 ± 1.2 | 25.4 ± 1.4 | 0.456 ± 0.027 |
| **OC + MS + RSC (Ours)** | **57.3 ± 2.6** | **45.2 ± 1.9** | 0.836 ± 0.040 | **99.3 ± 0.4** | **3.0 ± 1.0** | **0.046 ± 0.015** | **78.3 ± 1.3** | **24.1 ± 1.0** | **0.441 ± 0.022** |[cite: 3]

### Table 2: OC Component Ablation (OOD Macro Metrics, Mean ± Sample SD)

| MixStyle | RSC | AUROC ↑ | EER ↓ | minDCF ↓ |
| :---: | :---: | :---: | :---: | :---: |
| Off | Off | 75.9 ± 2.1 | 27.1 ± 2.9 | 0.484 ± 0.034 |
| On | Off | 77.4 ± 1.2 | 25.4 ± 1.4 | 0.456 ± 0.027 |
| Off | On | 76.4 ± 1.3 | 25.4 ± 1.6 | 0.470 ± 0.015 |
| **On** | **On** | **78.3 ± 1.3** | **24.1 ± 1.0** | **0.441 ± 0.022**[cite: 4]

### Table 3: AC Fusion AUROC (%) Under Inference-Time Spatial Masking (Fraction $q$)

| MixStyle | RSC | $q = 0$ | $q = 1/6$ | $q = 1/3$ |
| :---: | :---: | :---: | :---: | :---: |
| Off | Off | 53.6 ± 3.3 | 52.0 ± 3.0 | 50.8 ± 2.8 |
| On | Off | 56.2 ± 1.8 | 55.0 ± 1.7 | 53.3 ± 0.9 |
| Off | On | 53.8 ± 2.8 | 53.1 ± 2.7 | 52.8 ± 2.9 |
| **On** | **On** | **57.3 ± 2.6** | **56.8 ± 2.6** | **56.3 ± 2.7**[cite: 4]

### Table 4: Paired OOD AUROC Gains (pp) from Adding RSC (5 Seeds)

| Branch | Without MixStyle | With MixStyle | Wins (With MixStyle) |
| :--- | :---: | :---: | :---: |
| SA | -0.86 ± 1.59 | +0.57 ± 1.89 | 2/5 |
| SV | +3.38 ± 8.94 | +1.27 ± 5.11 | 3/5 |
| AV | -0.47 ± 2.15 | +1.60 ± 1.10 | 5/5 |
| Fusion | +0.41 ± 1.49 | +0.87 ± 0.82 | 4/5[cite: 4]
