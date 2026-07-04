# Bengali Emotion Classification

Emotion classification for Bengali social-media comments across six emotion categories, using a benchmark of ten neural architectures (custom CNN/BiLSTM/attention models and transformer encoders) plus a confidence-aware ensemble.

## Overview

- **Task**: 6-class emotion classification (Happiness, Anger, Sadness, Fear, Disgust, Surprise) on Bengali social-media text
- **Dataset**: 5,401 labeled comments (Inter-Annotator Agreement: Fleiss' κ = 0.78)
- **Best result**: Confidence-Aware Ensemble (BanglaBERT + XLM-RoBERTa) — **91.31% accuracy**, 0.9128 weighted F1
- **Validation**: McNemar's test, bootstrap confidence intervals (10,000 resamples), 5-fold cross-validation (91.18% ± 0.47%)
- **Explainability**: LIME and SHAP analysis of model predictions

## Dataset

`finalemotion2.csv` — 5,401 Bengali social-media comments labeled with one of six emotions. Data is drawn from public social-media pages; see the paper for ethical considerations and annotation methodology.

## Pipeline

1. Non-Bengali character removal (Unicode range `ঀ–৿`)
2. Punctuation & emoji removal
3. Tokenization
4. Sequence padding (max length = 64, based on 95th-percentile coverage)
5. Rare-token / spelling normalization
6. Data augmentation — SMOTE + synonym replacement (train split only, to prevent leakage)

## Models

| # | Model | Notes |
|---|-------|-------|
| 1 | CNN+BiLSTM | Multi-filter CNN + Bidirectional LSTM |
| 2 | CNN+BiLSTM+Attn | Bahdanau attention over BiLSTM |
| 3 | HAN | Hierarchical word + sentence attention |
| 4 | BiLSTM+Self-Attn | Scaled dot-product self-attention |
| 5 | BanglaBERT | Pretrained Bengali BERT, fine-tuned |
| 6 | IndicBERT | Indic multilingual BERT |
| 7 | XLM-R | Cross-lingual RoBERTa |
| 8 | BanglaBERT+BiLSTM | Contextual embeddings + BiLSTM head |
| 9 | BanglaBERT+BiLSTM+CBAM | + Channel/Spatial attention (CBAM) |
| 10 | BiLSTM+CBAM | Standalone BiLSTM with CBAM attention |

Plus soft-voting and confidence-aware ensembles (CAE) built from the strongest pairs/triples of the above.

## Results

- **Best single config**: CAE (BanglaBERT + XLM-RoBERTa) — 91.31% accuracy, 0.9128 weighted F1
- Statistically significant improvement over individual models (McNemar's χ², p < 0.05) and non-overlapping bootstrap CIs
- 5-fold stratified CV confirms results are not an artifact of a single split (91.18% ± 0.47%)
- Error analysis covers overlapping-emotion confusion pairs, code-mixed text, sarcasm, and multi-label ambiguity

## Explainability

- **LIME**: token-level explanations for individual predictions
- **SHAP**: per-class global feature importance (Kernel SHAP, 2,000 background samples)
- LIME–SHAP agreement: Spearman ρ = 0.84 (top-5), 0.79 (top-10)

## Reproducibility

- Random seed: 42 (Python, NumPy, PyTorch)
- Framework versions: PyTorch 1.13.0, Transformers 4.27.0, scikit-learn 1.2.1, NumPy 1.24.1

## Repository structure

- `Bengali_Emotion_Analysis_reviewer_revision_executed.ipynb` — full, executed pipeline (EDA → preprocessing → 10 models → ensembles → explainability → statistical validation)
- `finalemotion2.csv` — labeled dataset
- `bengali_emotion_paper.pdf` / `.tex` — manuscript
- `REVISION_SUMMARY.md` — summary of reviewer-requested revisions

## Citation

If you use this work, please cite the accompanying paper (see `https://www.jenrs.com/v05/i06/p004/`).
