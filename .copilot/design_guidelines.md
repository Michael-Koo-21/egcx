# ECG-X Design Guidelines and Rules

This document codifies principles, conventions, and rules to keep the project consistent, maintainable, and on-scope.

Version: 0.1 (2025-09-15)
Owner: Michael Koo

---

## 1) Design Principles
- End-to-end but minimal: favor clear, small, composable modules.
- Reproducibility first: deterministic seeds, versioned configs, scriptable runs.
- Clinical caution: this is research; do not claim medical utility.
- Explainability baked-in: every model must support attribution generation.
- Performance pragmatism: CPU-friendly defaults locally; scale up on Colab.

## 2) Project Structure Rules
- Follow the prescribed repo layout; do not add new top-level folders without justification.
- All scripts runnable via CLI with `--help` and sensible defaults.
- Separate data ingestion/preprocessing from training/evaluation.
 - Support three data tracks explicitly: `features` (12SL features), `median` (median beats), `raw` (optional full 10s). Keep track-specific code paths cleanly separated.

## 3) Coding Standards
- Python 3.11, type hints where helpful; docstrings for public functions/classes.
- Formatting via `black`; lint before commits (pre-commit hook optional).
- Tests with `pytest`; keep unit tests < 2s each; mark slow tests.

## 4) Data Handling
- Do not commit raw dataset files. Use `.gitignore` to exclude large artifacts.
- Always perform patient-level splits to avoid leakage.
- Save intermediate artifacts with explicit schema and version in filenames when changed.
 - For CI, create and use tiny samples: `12sl_features_sample.parquet` and 3–5 median-beat files; never load the full 50MB+ feature CSV in CI.

## 5) Configuration & Secrets
- Use argparse or YAML config files; do not hardcode file paths.
- No secrets in repo. W&B API keys via environment variables.

## 6) Modeling Rules
- Baseline first: features + XGBoost before deep learning.
- For multi-label: use `BCEWithLogitsLoss` and threshold tuning (default 0.5; report tuned).
- Compute and log class-wise metrics; never report accuracy alone.

## 7) Interpretability
- XGB: SHAP summary + 3 example force plots required per experiment.
- Deep: Integrated Gradients on at least 3 validation samples per class.
- Store plots under `reports/` with run IDs.
 - For median-beat track, overlay IG heatmaps on beat waveforms per lead; for feature track, provide SHAP bar/bee swarm plots.

## 8) Evaluation & Reporting
- Use patient-level grouped CV or fixed split. Report macro-F1 and macro-AUROC.
- Provide confusion matrix for multi-class view and PR curves per class.

## 9) Serving/API
- Only load TorchScript/ONNX for deep models in the API; avoid raw Python model state for security.
- Validate request payloads strongly (shape, dtype ranges).
- Cap payload size; reject inputs >60s or different sample rate unless explicitly supported.

## 10) CI/CD
- GitHub Actions to run on PR and main: `black --check` and `pytest -q`.
- Keep CI dependencies minimal to avoid long setup.

## 11) Git Workflow
- Default branch: `main`.
- Use feature branches and small PRs; squash merge.
- Commit messages: imperative mood, concise summary + context if needed.

## 12) Documentation
- Keep `README.md` updated with runnable steps and latest results.
- Notebooks must be lightweight: prefer sampling data; keep outputs small.

## 13) Performance & Optimization
- Profile only after correctness. Prefer vectorized numpy/torch.
- Use dataloader workers where available; pin memory on GPU.

## 14) Safeguards and Non-Goals
- No PHI/PII; PTB-XL public data only.
- Not a medical device.

---

Checklist before merging a feature:
- [ ] Code formatted with black
- [ ] Unit tests added/updated and pass locally
- [ ] Docs updated (README or inline)
- [ ] No data leakage; patient-level grouping validated where relevant
- [ ] Plots/outputs under `results/` or `reports/` with sensible names
