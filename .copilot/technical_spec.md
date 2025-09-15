# ECG-X Technical Specification

This document defines the system at both high and low levels to ensure consistent implementation and reproducibility.

Version: 0.1 (2025-09-15)
Owner: Michael Koo

---

## 1. Objectives and Scope
- Build an end-to-end ECG arrhythmia classification system on PTB-XL (12-lead, 10s).
- Deliver data preprocessing, baseline + deep models, interpretability, evaluation, and a deployable API + minimal UI.
- Ensure reproducibility (scripts, seeds), testing, and CI.

Non-goals:
- Real-time streaming ingestion; out-of-scope for v0.1.
- Clinical use; research/portfolio only.

---

## 2. Data and Tasks
- Input: PTB-XL-derived assets present under `data/`.
  - Labels: `labels/ptbxl_statements.csv` (scp-based tokens) and `labels/12sl_statements.csv` (12SL tokens), each keyed by `ecg_id`.
  - Waveforms: `median_beats/12sl/*/*_medians`, `median_beats/unig/*/*_medians` (per-lead median beats, not full 10s). Fiducial annotations under `fiducial_points/` (ECGDELI).
  - Features: `features/12sl_features.csv` (large, tabular), `features/feature_description.csv` (schema and units).
- Tasks: Multi-label classification over clinically-meaningful groups (Normal, MI, Conduction, Arrhythmia, ST/T changes). Token-to-group mapping defined in Appendix.
- Training modalities supported:
  1) Feature-based (XGBoost) using `12sl_features.csv` → quickest baseline.
  2) Median-beat deep model (12 leads × beat-length) using `median_beats/*` for morphology classification.
  3) Optional: full 10s 100 Hz track if raw WFDB signals are added later.
- Sampling (for raw 10s track): Resample to 100 Hz; 10s → 1000 samples per lead.
- Preprocessing (raw): Bandpass 0.5–40 Hz; per-lead z-score using train stats.
- Splitting: Patient-level where patient IDs are available; otherwise, use official PTB-XL splits or a provided split file to avoid leakage; fixed seed.
- Output tensors (deep, raw): (N, 12, 1000). Labels: multi-hot vectors length C (C≈4–5).

---

## 3. Architecture Overview
- Data pipeline: preprocessing → processed arrays + `labels.csv` + splits JSON.
- Feature baseline: `features.py` generates tabular features for XGBoost.
- Deep models: ResNet1D as primary; optional Transformer encoder.
- Training: `train.py` handles both classical and deep via flags; logs to W&B.
- Evaluation: `evaluate.py` computes metrics and plots; outputs to `results/`.
- Interpretability: `explain.py` (SHAP for XGB, Captum IG for deep) → `reports/`.
- Serving: FastAPI (`server/app.py`) loads TorchScript model and serves `/predict`.
- Frontend: Minimal React app visualizing waveform and attributions.

---

## 4. Detailed Components

### 4.1 Preprocessing
- Inputs:
  - Feature track: `features/12sl_features.csv` (no signal preprocessing required).
  - Median-beat track: `median_beats/{vendor}/{bucket}/{id}_medians` (load, scale units to mV per `feature_description.csv` guidance if needed, normalize per-lead).
  - Raw track (optional future): raw WFDB signals → resample/bandpass/normalize.
- Artifacts:
  - Feature track: `features/features.parquet` (subset/cleaned), `labels/labels.parquet` (multi-hot), and `splits.json`.
  - Median-beat track: `data/processed/median/{record_id}.npy` (float32, L×12) with standardized length via padding/cropping; plus `labels.parquet` and `splits.json`.
  - Raw track: `data/processed/signals/{record_id}.npy` (float32, 12×1000), labels, and splits as above.
- Config: CLI args (`--track {features|median|raw}`, `--seed`, split fractions, normalization options).
- Constraints: no leakage; normalization stats from train only; consistent units (mV, ms) using `feature_description.csv`.

### 4.2 Feature Track (XGB)
- Use provided `12sl_features.csv` to avoid redundant feature engineering initially.
- Minimal cleaning: drop constant/mostly-null columns, unify units per schema, impute rare NAs with median.
- Optional later: compute additional handcrafted features from median beats if beneficial.
- Output: `features/features.parquet` with `record_id` index aligned to labels.

### 4.3 Models
- XGBoost (multi-label via one-vs-rest or binary relevance); early stopping on AUROC.
- ResNet1D:
  - Stem: Conv1d(12→64, k=7, s=2, p=3) + BN + ReLU.
  - Blocks: 3 stages, channels [64,128,256], each with 2 residual blocks.
  - GAP + Linear(C) with sigmoid.
  - Params ~1–2M; input (B,12,1000).
- Transformer (optional): 1D patch embedding, n_heads=8, d_model=128, depth=4.
 - Median-beat CNN variant: treat each median beat as a fixed-length 1D signal per lead (stacked as channels), same ResNet1D with adjusted input length.

### 4.4 Training
- Optimizer: AdamW, lr=1e-3, wd=1e-5; cosine decay; warmup 5 epochs.
- Loss: BCEWithLogitsLoss with class-wise pos_weight.
- Batch: 32 (adjust on CPU); AMP on GPU.
- Augmentations: gaussian noise (σ=0.01–0.05), lead scaling (±10%), time masking optional.
- Checkpointing: best by val macro-F1.
- Reproducibility: seed everything; deterministic flags when feasible.

### 4.5 Evaluation
- Metrics: per-class P/R/F1, macro/weighted F1, macro AUROC, PR curves.
- Plots: confusion matrix (for multi-class view), ROC/PR per class, calibration curve.
- Embeddings: UMAP/t-SNE of penultimate layer.

### 4.6 Interpretability
- XGB: SHAP summary, per-record force plots.
- Deep: Captum IG over input; aggregate to heatmaps (lead × time).

### 4.7 Serving
- TorchScript export; FastAPI `/predict` accepts JSON or .npy; returns labels, probs, attribution array (downsampled to save bandwidth).
- Pydantic schemas: Request with shape validation; Response with floats and label names.

### 4.8 CI / Testing
- Pytest unit tests for preprocessing, features, and model forward pass.
- GitHub Actions: Python 3.11, install minimal deps, run `black --check` and `pytest -q`.

---

## 5. Dependencies
- Python 3.11; numpy, pandas, scipy, wfdb, mne, scikit-learn, xgboost, torch, matplotlib, seaborn, shap, captum, fastapi, uvicorn, pydantic, pytest, black, pre-commit, wandb.
- Optional: neurokit2 for R-peak detection.

---

## 6. Data Governance
- Keep data under `data/` (already present). Do not commit large binaries.
- Use `.gitignore` for `data/*`, `experiments/*`, `models/*` except tiny samples.
- For CI/tests, derive a ≤5MB sample slice:
  - `features/12sl_features_sample.parquet` (e.g., 100 rows × selected columns).
  - `median_beats_sample/` with 3–5 records for forward-pass tests.

---

## 7. Performance Targets
- Baseline XGB macro-F1 > 0.45 (ballpark); ResNet1D macro-F1 > 0.55 with tuning on GPU.
- Inference: CPU forward < 100 ms per record for ResNet1D on M2 (estimate; verify later).

---

## 8. Deliverables
- As listed in the project brief: scripts, notebooks, server, web demo, tests, CI, Dockerfile, README, and saved results.

---

## 9. Milestones and Acceptance Criteria
1) Preprocessing done: `data/processed/` populated; unit tests pass for data utils.
2) Features + XGB results: saved metrics/plots; SHAP outputs.
3) Deep model: trained checkpoint and export; IG examples saved.
4) API: `/predict` returns outputs for a sample; smoke test passes.
5) CI green on main; README complete with results.

---

## 10. Appendix
- Label mapping strategy from tokens to superclasses (initial draft):
  - Normal: {NORM, NSR, NML}
  - MI/Ischemia: {IMI, ASMI, LMI, NST, NSTT, ST&, LT}
  - Conduction: {RBBB, LBBB, IRBBB, IVCD, IVCB, LAFB, LPFB, BIFB}
  - Arrhythmia: {AFIB, AFLT/FLUT, SARRH, SBRAD, SAR, PAC/PSVC, PVC}
  - ST/T changes: {STDEP, ST elevation/depression tokens, T-wave anomalies}
- Final tokens to be verified against `labels/ptbxl_statements.csv` and `labels/12sl_statements.csv` distributions.
