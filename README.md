# Satellite SAR Oil Spill — PCA Dimensionality Pipeline

Marine Remote Sensing: Principal Component Analysis feature compression before classification/regression on the Satellite SAR Oil Spill dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`RandomForest`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.8351, f1=0.8042 |
| RandomForest | accuracy=0.8404, f1=0.8237 |
| ExtraTrees | accuracy=0.8191, f1=0.7994 |
| HistGradientBoosting | accuracy=0.8404, f1=0.8231 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-08-23`) represent a synthetic retrospective demonstration timeline.
