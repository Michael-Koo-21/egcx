# ECG-X Development Log

Purpose: Track decisions, progress, blockers, and next steps. This is the single source of truth for project execution.

Owner: Michael Koo
Project: ECG-X (ECG arrhythmia classification + explainability)

---

## 2025-09-15 — Project planning kickoff
- Context: Dataset already downloaded at `data/`.
- Actions today:
  - Created `.copilot/` planning folder.
  - Drafted project scope, specs, and design rules (see sibling docs to keep development aligned).
- Ran a lightweight EDA over attached files to ground the specs (see findings below).
 High-level plan (milestones):
  1) Repo skeleton + planning docs
  2) Data pipeline (use existing labels + median beats/features; add raw-10s ingestion if needed)
  3) EDA + feature extraction
  4) Baseline XGBoost + SHAP
  5) ResNet1D training + Captum IG (GPU on Colab)
  6) Inference server (FastAPI) + minimal React UI
  7) CI (pytest + black) + Docker
  8) README polish + resume bullets
- Assumptions:
  - Use PTB-XL at 100 Hz, 10s segments, 12 leads.
  - Multi-label classification with diagnostic_superclass (4–5 classes) and optional multi-class variant.
  - Use W&B for experiment tracking (optional offline mode allowed).
- Risks:
  - Class imbalance; mitigate via class weights/pos_weight and threshold tuning.
  - M2 CPU performance; use Colab for heavy deep learning.
  - Data leakage risk across splits; enforce patient-level grouping.
- Next actions:
  - Implement preprocessing pipeline consuming existing `data/` and writing `data/processed/` + `labels.csv`.
  - Create EDA notebook scaffolds.

---

## Running notes
- Decisions are recorded here with a short rationale and a date.
- Keep entries brief; link to commits or issues as needed.

### Decision log
- [2025-09-15] Dataset: PTB-XL (already present locally) — chosen for clinical relevance and scale.
- [2025-09-15] Task: Multi-label using `diagnostic_superclass`; secondary multi-class for simplicity demos.
- [2025-09-15] Sampling: Resample to 100 Hz; bandpass 0.5–40 Hz.
- [2025-09-15] Baseline: XGBoost features; Deep: ResNet1D + optional Transformer.
- [2025-09-15] Explainability: SHAP for XGB; Integrated Gradients for deep.

### Quick EDA findings (2025-09-15)
- `labels/ptbxl_statements.csv` and `labels/12sl_statements.csv` each have ~21.8k rows (lines reported ≈ 21801), keyed by `ecg_id`. Label fields are list-like strings (e.g., `scp_codes`, `statements`) with tuples or token arrays; multi-label is common (e.g., NSR + others, AFIB/AFLT etc.).
- `RECORDS` lists many `median_beats/.../*_medians` files; file length ≈ 42,709 entries, indicating both `unig` and `12sl` vendors/variants across id buckets (00000–21000).
- `features/feature_description.csv` documents a rich, clinically-aligned feature schema mapping UNIG/12SL/ECGDELI feature names to descriptions and units (e.g., P/R/S amplitudes, durations, QT/QRS intervals, axes). Units appear consistent and mV scaling noted (0.001 multipliers in columns `consistent_units_*`).
- `features/12sl_features.csv` is large (>50MB); schema likely matches `feature_description.csv` with per-lead and global metrics; suitable for an immediate XGBoost baseline without heavy preprocessing.

Implications:
- We can stand up a fast baseline using `12sl_features.csv` joined to `ptbxl_statements.csv` (multi-label target) with patient-level grouping derived from metadata (to be located/derived; if absent, we’ll approximate grouping via id ranges or vendor metadata until patient IDs are found).
- For deep learning, we may need raw 10s signals; current tree prominently exposes median-beat waveforms under `median_beats/` (per-lead morphological medians). We’ll support two tracks: (A) median-beat models (12×L beat window) for morphology classification, and (B) optional raw-10s ingestion if/when raw WFDB signals are available locally.

### Open items
- Define exact class list mapping from available labels to 4–5 superclasses (Normal, MI, Conduction, Arrhythmia, ST/T changes) using tokens in `ptbxl_statements.csv`.
- Confirm patient identifiers availability; if not present, determine grouping proxy (e.g., provided PTB-XL metadata or a stable split file) to avoid leakage.
- Select subset of records for unit tests (e.g., 20) and a tiny feature slice from `12sl_features.csv` for CI.
- Pick final metrics to headline in README (macro-F1, AUROC).

### Links
- PTB-XL: https://physionet.org/content/ptb-xl/
- W&B: https://wandb.ai
