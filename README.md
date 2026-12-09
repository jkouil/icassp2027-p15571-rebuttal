# Supplementary Material for Rebuttal: Paper #15571

**Title:** FEATURE-STATISTICS AUGMENTATION AND SPATIAL SELF-CHALLENGING FOR ONE-CLASS AUDIO-VISUAL DEEPFAKE DETECTION  
**Authors:** Qiwu Wen, Jahangir Alam (Luqia Technologies)

This document provides configuration definitions, task-specific adaptation details, paired confidence intervals, and reviewer-to-response mappings for ICASSP 2027 Paper #15571.

---

## 1. Configuration Naming Reference & Adaptation Context

MixStyle and RSC have previously been explored in computer vision tasks. To the best of our knowledge, this work is the first to investigate their combination for one-class audio-visual deepfake detection. We adapt both methods to modality-specific authenticity supervision and video-clip processing without additional inference computation.

- **`OC`**: Base one-class detector (`MSOC / OC`) with MixStyle and RSC disabled (FAC macro fusion AUROC: `75.947%`).
- **`OC + MixStyle`**: One-class detector with modality-authenticity-matched MixStyle (`A/C` vs. `B/D` for audio; `A/B` vs. `C/D` for video) and clip-consistent transformations; RSC disabled (`77.405%`, `+1.458 pp` vs. `OC`).
- **`OC + RSC`**: One-class detector with MixStyle disabled and spatial RSC guided by gradients of label-signed visual OC scores, using spatial masks shared across frames and channels (`76.362%`, `+0.415 pp` vs. `OC`).
- **`OC + MixStyle + RSC`**: Full proposed training-time combination with both methods enabled (`78.271%`, `+2.324 pp` vs. `OC`), without additional inference computation.
- **`Random-Mask Control`**: Training-time control matching `OC + MixStyle + RSC` in MixStyle, clip/spatial masking ratios, layer placement, cross-frame sharing, and training procedure, but replacing gradient-guided spatial selection with random selection (`76.997%` macro fusion AUROC).

The FAC evaluation uses two held-out manipulation recipes: FaceSwap for video-only forgery (`AC`) and FaceSwap–Wav2Lip for joint audio-visual forgery (`AD`). Both recipes are excluded from training and source validation. This protocol evaluates generalization to unseen manipulation recipes, rather than claiming that every underlying generation algorithm is unseen.

---

## 2. Key Paired Comparisons & 95% Confidence Intervals (5 Seeds)

*Unadjusted 95% paired t-intervals across five training seeds on the fixed FakeAVCeleb test split. AUROC and EER differences are reported in percentage points (pp).*

| Comparison / Metric | Mean Difference | 95% CI | Seed Consistency / Interpretation |
| :--- | :---: | :---: | :--- |
| **(`OC + MixStyle + RSC`) − (`Random-Mask Control`)** (Macro Fusion AUROC) | `+1.274 pp` | `[-0.008, 2.556]` | 4/5 seeds positive |
| **(`OC + MixStyle + RSC`) − (`Random-Mask Control`)** (Macro EER) | `-1.700 pp` | `[-4.128, 0.728]` | 5/5 seeds lower EER |
| **(`OC + MixStyle + RSC`) − (`OC + MixStyle`)** (Macro Fusion AUROC) | `+0.866 pp` | `[-0.153, 1.885]` | 4/5 seeds positive |
| **(`OC + MixStyle + RSC`) − (`OC + MixStyle`)** (Macro EER) | `-1.300 pp` | `[-2.339, -0.261]` | Mean EER reduction |
| **(`OC + MixStyle + RSC`) − (`OC + MixStyle`)** (`AC` Fusion AUROC) | `+1.108 pp` | `[-0.753, 2.969]` | 4/5 seeds positive |
| **(`OC + MixStyle + RSC`) − (`OC`)** (`AC` Fusion AUROC) | `+3.638 pp` | `[-2.882, 10.158]` | Improvement over the OC baseline |
| **(`OC + MixStyle + RSC`) − (`Random-Mask Control`)** (`AC` Fusion AUROC) | `+1.650 pp` | `[-0.922, 4.222]` | Improvement over random training masking |
| **Interaction** (Macro Fusion AUROC) | `+0.451 pp` | `[-0.689, 1.591]` | Does not establish a consistently positive interaction |

The random-masking control directly evaluates whether random spatial masking at the same rates can reproduce the improvement of gradient-guided RSC. Relative to `OC + MixStyle`, random masking reduces mean macro fusion AUROC by `0.408 pp`, whereas guided RSC increases it by `0.866 pp`.

The paired comparisons support the observed mean improvements while showing uncertainty across training seeds. In particular, the main AUROC confidence intervals include zero. The combined configuration achieves the highest mean macro fusion AUROC among the evaluated OC configurations, without establishing a consistently positive interaction between MixStyle and RSC.

The random-mask experiment isolates spatial selection at the reported settings; it does not independently evaluate all donor-matching, gradient-target, masking-ratio, or temporal-sharing choices.

---

## 3. Reviewer-to-Response Mapping

| Reviewer / Item | Core Concern | Response and Supporting Evidence |
| :--- | :--- | :--- |
| **Reviewer 2147 (Comment 2)** | Limited novelty; technical contribution of adapting established methods | We investigate the task-specific combination of MixStyle and RSC for one-class AV deepfake detection. MixStyle uses modality-authenticity-matched donors and clip-consistent transformations; RSC uses visual OC-score-guided spatial masking across frames. The combined method improves macro fusion AUROC by `2.324 pp` over `OC` without additional inference computation. |
| **Reviewer 2147 (Comment 3); Reviewer 5BBC (Weakness 1)** | Test feedback influenced method development | FAC feedback influenced the decision to focus component comparisons on OC and to select `OC + MixStyle + RSC` as the main configuration. Individual checkpoints were selected using source-validation fusion AUROC. |
| **Reviewer 2147 (Comment 4); Reviewer 1263 (Weakness 1)** | Narrow OOD evaluation and weak performance on difficult conditions | The evaluation holds out FaceSwap and FaceSwap–Wav2Lip recipes from training and validation. The full method improves `AC` fusion AUROC over `OC` by `3.638 pp`, although `AC` remains challenging (`57.285%` versus `99.256%` on `AD`). The evidence supports cross-recipe generalization within the evaluated FAC protocol. |
| **Reviewer 2147 (Comment 5); Reviewer 1263 (Weakness 4); Reviewer 5BBC (Weakness 2)** | Specific donor/masking choices versus generic regularization; insufficient design ablations | We added a matched training-time random-masking control. Guided RSC improves mean macro fusion AUROC over random masking by `1.274 pp` across five seeds. This isolates spatial selection at the evaluated settings, rather than all design choices. |
| **Reviewer 1263 (Weakness 3); Reviewer 5BBC (Weakness 3)** | Statistical support for modest improvements and interpretation of interaction | We provide paired confidence intervals across five training seeds, including the `+0.866 pp` AUROC increment from adding RSC to MixStyle. The interaction estimate is `+0.451 pp` with a confidence interval spanning zero. We therefore report the highest observed mean AUROC without claiming consistent positive interaction. |
| **Reviewer 1263 (Weakness 2) — Fairness of Baseline Comparisons** | As the official MSCT implementation was not publicly available when we conducted our experiments, we implemented its two core modules, Multi-Scale Self-Attention (MSSA) and Differential Cross-Modal Attention (DCA), within the MSOC architecture. This allows us to compare the attention mechanisms under consistent training and evaluation settings.

The original MSCT paper reports 98.83% AUC on FakeAVCeleb, but does not specify a manipulation-recipe-disjoint evaluation split. In contrast, our protocol explicitly excludes FaceSwap and FaceSwap–Wav2Lip recipes from training and validation and evaluates on these held-out attacks. Consequently, the published MSCT AUC and our results are not directly comparable, as they evaluate different protocols. Our comparison instead focuses on the implemented MSSA and DCA components under the same held-out evaluation protocol used for the other methods.|

As stated in the submitted manuscript, we could not reproduce the reported FreeVC performance using the released MSOC implementation in our experimental setup. The reported FAC evaluation was therefore restricted to `AC` and `AD`, excluding `E/F`. Broader cross-dataset validation remains outside the scope of the reported experiments.
