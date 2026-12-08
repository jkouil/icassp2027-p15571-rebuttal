# Supplementary Material for Rebuttal: Paper #15571

**Title:** FEATURE-STATISTICS AUGMENTATION AND SPATIAL SELF-CHALLENGING FOR ONE-CLASS AUDIO-VISUAL DEEPFAKE DETECTION  
**Authors:** Qiwu Wen, Jahangir Alam (Luqia Technologies)

This file provides configuration definitions, cross-task adaptation context, paired confidence intervals (including the random-masking control), and a reviewer-to-response mapping for ICASSP 2027 Paper #15571.

---

## 1. Configuration Naming Reference & Adaptation Context

Both MixStyle and spatial RSC originate from visual domain generalization / cross-domain image recognition and are adapted here to one-class audio-visual deepfake detection without adding inference-time overhead:

- **`OC`**: Base one-class detector (`MSOC / OC`) with MixStyle off and RSC off (FAC macro fusion AUROC: `75.947%`).
- **`OC + MixStyle`**: One-class detector with modality-authenticity-matched MixStyle enabled (`A/C` vs. `B/D` for audio, `A/B` vs. `C/D` for video) and clip-consistent transformations; RSC off (`77.405%`, `+1.458 pp` vs. `OC`).
- **`OC + RSC`**: One-class detector with MixStyle off and spatial RSC adapted to label-signed visual OC score gradients with shared frame/channel masks (`76.362%`, `+0.415 pp` vs. `OC`).
- **`OC + MixStyle + RSC`**: Full proposed training-time combination with both modules enabled (`78.271%`, `+2.324 pp` vs. `OC` with no added inference computation).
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
| **Reviewer 2147 (Comment 2)**, **Reviewer 1263 (Weakness 4)** | Cross-task adaptation vs. existing MixStyle / RSC; ablation coverage | Adapted from visual domain generalization to one-class AV deepfake detection: MixStyle uses modality-authenticity donor grouping (`A/C` vs. `B/D` audio; `A/B` vs. `C/D` video) with clip-consistent transformations; RSC uses gradients of label-signed visual OC scores with shared frame/channel masks (`+2.324 pp` macro fusion AUROC over `OC` with no added inference compute). The random-mask comparison isolates spatial selection at reported settings rather than all design factors. |
| **Reviewer 2147 (Comments 3–4)**, **Reviewer 1263 (Weakness 1)**, **Reviewer 5BBC (Weakness 1)** | Held-out OOD protocol, `AC` difficulty, multi-seed stability, development feedback, excluded E/F | Held-out `C faceswap` and `D faceswap-wav2lip` make cross-recipe OOD challenging, especially video-only `AC` (`57.285%` AUROC vs. `99.256%` on `AD`). FAC feedback guided focusing ablations on OC and selecting `OC + MixStyle + RSC`, while checkpoints use source-validation fusion AUROC. Conditions E/F were excluded because the official MSOC reproduction code did not yield results similar to those reported. Scope generalization claims to evaluated FAC protocol. |
| **Reviewer 2147 (Comment 5)**, **Reviewer 1263 (Weaknesses 3–4)**, **Reviewer 5BBC (Weaknesses 2–3)** | General regularization vs. spatial selection; paired CIs; conclusion phrasing | Added `Random-Mask Control` (`+1.274 pp` macro fusion AUROC, 95% CI `[-0.008, 2.556]`, 4/5 positive). Reported paired 95% $t$-intervals across metrics and interaction (`+0.451 pp`, `[-0.689, 1.591]`). Avoid claiming a consistently positive interaction; state highest mean macro fusion AUROC among tested OC configurations. |
| **Reviewer 1263 (Weakness 2)** | Fairness of baseline comparisons | Core ablations (`OC` variants) use the same encoder architecture, OC objectives, and continuous fusion rule. `CE` serves as a head control, and `MRDF`/`MSCT` are common-framework adaptations rather than native full-system rankings. |
