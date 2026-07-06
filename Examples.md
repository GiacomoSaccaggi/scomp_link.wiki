# Examples

scomp-link includes **34 runnable example scripts** in the `examples/` directory.

```bash
python examples/example_01_numerical_small.py
```

## Index

| # | Topic | Key concepts |
|---|-------|-------------|
| 01-08 | Core pipeline | Regression, classification, clustering (small → large data) |
| 09-13 | Text & Image | Text classification, image CNN, image clustering |
| 14-18 | Advanced ML | Ensemble, anomaly detection, time series, HTML reports, contrastive |
| 19 | RAWGraphs | All 31 SVG chart types |
| 20-26 | New features | Tuning, drift, persistence, feature engineering, forecasting, fairness, quality |
| 27-34 | Coverage boost | RegressorOptimizer, ClassifierOptimizer, Validator, Pipeline (ensemble+cv), CLI, Highcharts, supervised text, unsupervised text |

## Running All

```bash
# Via tox (multi-Python)
tox

# With coverage
python -m coverage run --source=scomp_link -m pytest tests/ && \
for f in examples/example_*.py; do python -m coverage run --append --source=scomp_link "$f"; done && \
python -m coverage report
```

Current coverage: **81%** (279 tests + 34 examples).
