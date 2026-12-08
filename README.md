# Supplementary Material for Rebuttal: Paper #15571

**Title:** FEATURE-STATISTICS AUGMENTATION AND SPATIAL SELF-CHALLENGING FOR ONE-CLASS AUDIO-VISUAL DEEPFAKE DETECTION  
**Authors:** Qiwu Wen, Jahangir Alam (Luqia Technologies)

This file provides clear definitions of our configurations, key paired confidence intervals (including the new random-masking control), and a reviewer-to-response mapping for ICASSP 2027 Paper #15571.

---

## 1. Configuration Naming Reference

All configurations are referred to by their full names:
- **`OC`**: Base one-class detector (`MSOC / OC`) with MixStyle off and RSC off.
- **`OC + MixStyle`**: One-class detector with modality-authenticity-matched MixStyle enabled and RSC off.
- **`OC + RSC`**: One-class detector with MixStyle off and OC-guided clip-spatial RSC enabled.
- **`OC + MixStyle + RSC`**: Full proposed training-time combination with both modules enabled.
- **`Random-Mask Control`**: Training-time control matching `OC + MixStyle + RSC` in MixStyle, clip/spatial mask ratios, layer placement, cross-frame sharing, and update procedure, replacing gradient-guided spatial selection with random spatial selection.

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
| **Reviewer 2147 (Comment 2)**, **Reviewer 1263 (Weakness 4)** | Novelty & adaptation vs. existing MixStyle / RSC; ablation coverage | Global fake labels do not always match per-modality authenticity (`B` vs. `C`). MixStyle matches donors by modality authenticity with clip-consistent transformations; RSC uses visual OC heads/labels and shared masks for spatial selection. Added `Random-Mask Control`; explicitly scope remaining unablated design factors. |
| **Reviewer 2147 (Comments 3–4)**, **Reviewer 1263 (Weakness 1)**, **Reviewer 5BBC (Weakness 1)** | Held-out OOD protocol, `AC` difficulty, multi-seed stability, development feedback, excluded E/F | Held-out `C faceswap` and `D faceswap-wav2lip` make cross-recipe OOD (`AC` in particular) challenging; 5-seed runs reduce single-run randomness. Visual features show stronger spatial-cue sensitivity while audio is comparatively strong, motivating visual-only RSC. FAC feedback guided focusing on OC and selecting `OC + MixStyle + RSC`, while checkpoints use source-validation fusion AUROC. Conditions E/F were excluded because the official MSOC reproduction code did not yield results similar to those reported, so we omitted them from our protocol for rigor. Scope generalization claims to evaluated protocol. |
| **Reviewer 2147 (Comment 5)**, **Reviewer 1263 (Weaknesses 3–4)**, **Reviewer 5BBC (Weaknesses 2–3)** | General regularization vs. spatial selection; paired CIs; conclusion phrasing | Added `Random-Mask Control` (`+1.274 pp` macro fusion AUROC, 95% CI `[-0.008, 2.556]`, 4/5 positive). Reported paired 95% $t$-intervals across metrics and interaction (`+0.451 pp`, `[-0.689, 1.591]`). Replace `"complementary gains"` with metric-specific wording. |
| **Reviewer 1263 (Weakness 2)** | Fairness of baseline comparisons | Core ablations (`OC` variants) share encoders, OC objectives, and continuous fusion. `CE`, `MRDF`, and `MSCT` entries are common-framework adaptations rather than native full-system reproductions. |
