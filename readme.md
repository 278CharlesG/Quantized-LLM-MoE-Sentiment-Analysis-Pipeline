# Quantized LLM + Sparse MoE Financial Sentiment Pipeline

> **Project Context:** This repository documents my individual modeling branch within a 6-person financial NLP benchmark project at The Hong Kong Polytechnic University (PolyU), focused on sentiment classification of stock-crash tweets. Dataset deduplication, cleaning variants, and the shared evaluation splits were established collaboratively; all feature extraction, Mixture-of-Experts (MoE) modeling, leakage guards, diagnostics, and visualization code described here were implemented and run by me.

---

## Overview

This pipeline evaluates whether a **frozen, 4-bit quantized Large Language Model (`Qwen3-8B`)** paired with a lightweight **from-scratch sparse Mixture-of-Experts (MoE) classification head** can effectively classify noisy, imbalanced financial social-media posts under tight consumer-GPU VRAM constraints.

- **Dataset:** 1,698 stock-crash tweets (1,662 deduplicated; class balance **37% positive / 34% neutral / 29% negative**).
- **Evaluation Regimes:** Evaluated across **4 dataset variants** — noisy original labels (matching VADER 94.5%) and 3 reviewed/translated variants (light cleaning, full cleaning, and full cleaning + 90 AI-generated counterfactual tweets) — on a shared **329-tweet reviewed test set**.
- **Hardware & Stack:** PyTorch `2.11.0+cu128`, CUDA `12.8`, `Qwen3-8B` (4-bit NF4, `bfloat16`), **NVIDIA GeForce RTX 5060 Ti (17.1 GB, cc 12.0)**.

---

## Architecture & Engineering Highlights

### 1. VRAM-Aware Multi-Layer Feature Extraction
Because fitting an 8B model alongside full training graphs exceeds 17 GB VRAM, feature extraction and head training are strictly decoupled:
- Loaded frozen `Qwen3-8B` in **4-bit NF4** (`bfloat16`, eager attention, `max_length=96`, batch size `4`).
- Attached **PyTorch forward hooks** across **7 transformer depths** (layers `2, 8, 13, 19, 25, 30, 36`) and applied **attention-mask mean pooling** (`4,096`-d) on the fly — never persisting full token-level hidden-state tensors.
- Extracted and cached all **3,482 unique texts** across the 4 dataset variants once, then explicitly freed the backbone (**`0.00 GB` allocated VRAM verified**) prior to head training.
- Reduced downstream MoE training time to **`0.75–1.38 s` per fit**, enabling fast, systematic layer sweeps and hyperparameter grid searches.

### 2. From-Scratch Sparse MoE Classifier Head
Instead of a standard linear probe, I implemented a sparse MoE MLP head in PyTorch:
- **Parameter Efficiency:** `4.21M` trainable params (4 experts) / `5.27M` (5 experts) — only **`0.05%–0.07%`** of the frozen 8B backbone.
- **Routing & Regularization:** Top-2 linear gating with a load-balancing auxiliary loss (`0.01` / `0.05`).
- **Imbalance Handling:** Balanced class-weighted cross-entropy to address the minority negative class (29%).
- **Training Protocol:** 5-fold stratified CV (seed `42`) with a 10% inner early-stopping split across a 7-layer sweep plus a 6-configuration grid search.

### 3. Leakage Guards & Reproducible Handoff
- All layer selection and hyperparameter tuning were restricted strictly to **training folds**.
- All **90 AI counterfactual tweets** were excluded from validation folds.
- Any synthetic augmentation row whose parent tweet (`source_id`) appeared in a validation fold was **programmatically dropped** before training.
- Reported **95% bootstrap confidence intervals** on the shared 329-tweet reviewed test set.
- Exported standardized predictions, expert routing tables, and `source_id`-keyed OOF/test probability caches (`.npz`) to support downstream ensembling.

---

## Key Results

### Across Label Regimes
| Evaluation Set | 5-Fold CV Macro-F1 | Test Macro-F1 | Test Accuracy | Key Comparison |
| :--- | :---: | :---: | :---: | :--- |
| **Original (Noisy / VADER-like)** | `0.587–0.600` | `0.5293` | `53.15%` | Trails tuned TF-IDF (`0.6162`) by `8.7 pts` |
| **Reviewed (Light Clean)** | — | **`0.5525`** | **`55.32%`** | 95% CI: `0.497–0.608` |

### Against Baselines on Reviewed Sets (329 Tweets)
- **vs. Tuned TF-IDF:** Outperformed across **all 4 reviewed variants** by **`+0.7` to `+3.9 pts`** macro-F1.
- **vs. GloVe BiLSTM-Attention:** Outperformed on both reviewed runs (**`+8.2 pts`** full-clean, **`+2.3 pts`** light-clean), including a **`+14.7 pts`** jump on full-clean negative-class F1.
- **Pre-registered Discipline:** Retained CV-selected checkpoints over higher-scoring test defaults (`0.5423` vs. `0.5542`) to avoid test-set peeking.

---

## Diagnostics & Error Analysis

### 1. Why Didn't Scale Beat Smaller Prompted Sentence-Embedding Models?
Prompted sentence-embedding peers in the broader team benchmark reached `0.666–0.716` macro-F1. Three concrete bottlenecks explain the gap:
- **4-bit NF4 quantization noise** degrading fine-grained sentiment representations.
- **Order-blind mean pooling** diluting negation and crash/rebound polarity cues.
- **Small training regime** (~1.3k tweets per fold), limiting how well a 4.2M–5.3M param head can exploit 4,096-d features.

### 2. Layer Depth vs. Label Noise
- **Shallow layer `8`** best fit the noisy, VADER-like original labels (relying more on surface lexical cues).
- **Deep layers `25–30`** won all 3 reviewed/translated sets, where contextual semantics matter more than keyword heuristics.

### 3. Counterfactual Augmentation Transfer
- Adding 90 AI-generated counterfactual tweets on the `clean_full` variant **hurt generalization (`-1.4 pts` macro-F1 vs. no-aug)**, indicating synthetic distribution shift relative to organic tweets.

### 4. Router Interpretability (Soft Topic Specialization)
Auditing top-2 expert gating weights revealed meaningful unsupervised domain clustering across market segments:
- **Expert 1:** Heavily weighted toward **India equities (`0.822`)** and **US stocks (`0.627`)**.
- **Expert 3:** Specialized toward **crypto tweets (`0.438`)**.

---

## Other Contributions to the Team Project
- Edited and formatted the group interim report.
- Generated cross-model comparison figures used in the final report.
- Designed the presentation slide deck and led two team rehearsals.

---

## Note on Reproduction & Artifacts
- Feature extraction, MoE training, leakage checks, and routing audits were executed in `M6_qwen3_moe.ipynb` (cached `.npz` OOF/test probabilities enable fast downstream blending without re-running `Qwen3-8B`).