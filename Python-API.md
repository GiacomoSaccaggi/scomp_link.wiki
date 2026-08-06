# Python API Reference

## Core Pipeline

### `ScompLinkPipeline`

```python
from scomp_link import ScompLinkPipeline

pipe = ScompLinkPipeline("Project Name")
pipe.set_objectives(["Minimize RMSE"])
pipe.import_and_clean_data(df)                    # pandas DataFrame
pipe.select_variables(target_col='y', feature_cols=['x1', 'x2'])  # feature_cols optional
pipe.choose_model("numerical_prediction", metadata={})  # see model selection below
results = pipe.run_pipeline(
    task_type="regression",          # regression | classification | clustering | text | image | image_clustering
    test_size=0.2,
    models_to_test=None,             # dict for RegressorOptimizer/ClassifierOptimizer
    use_ensemble=False,              # voting/stacking ensemble
    ensemble_strategy='voting',      # voting | stacking
    advanced_cv=False,               # Enable LOOCV + Bootstrap
    cv_methods=['bootstrap'],        # loocv | bootstrap
    bootstrap_iterations=1000,
    # Text-specific:
    text_col=None,                   # column with text data
    use_contrastive=True,            # BERT contrastive vs TF-IDF
    text_model='bert-base-uncased',
    epochs=3, batch_size=32,
    # Image-specific:
    image_col=None,                  # column with image arrays
    # Clustering-specific:
    n_clusters=None,
)
pipe.save_model('./staging')
pipe.load_model('./staging')
predictions = pipe.predict(X_new)
```

**`choose_model` objective types:**
- `"numerical_prediction"` → auto-selects Ridge/Lasso/GBR based on data size
- `"categorical_known"` → auto-selects SVC/NaiveBayes/GBR based on features
- `"categorical_unknown"` → KMeans or MeanShift
- `"numerical_study"` → PCA / Geostatistical / UCM
- `"multi_numerical_prediction"` → VAR/VARMA or MLP

## Persistence

### `ScompArtifact`

```python
from scomp_link import ScompArtifact

# Save
artifact = ScompArtifact()
artifact.set_model(model)
artifact.set_preprocessor(scaler)                # optional sklearn transformer
artifact.set_config(task_type='regression', target_col='y', feature_cols=['x1', 'x2'])
artifact.set_metrics({'r2': 0.95, 'rmse': 2.1})
artifact.set_feature_schema(X_train)             # stores dtype/range per feature
artifact.set_sample_data(X_train, max_rows=200)  # for drift detection
artifact.set_metadata(author='team', version='1.0', description='...')
artifact.save('model.scomp')

# Load
loaded = ScompArtifact.load('model.scomp')
predictions = loaded.predict(X_new)              # chains preprocessor + model
info = loaded.info()                             # dict with all metadata
schema = loaded.feature_schema                   # dict {col: {dtype, min, max, mean}}
sample = loaded.sample_data                      # DataFrame

# Validate
ScompArtifact.is_scomp_file('model.scomp')      # returns bool
```

## Preprocessing

### `Preprocessor`

```python
from scomp_link import Preprocessor

prep = Preprocessor(df)                          # accepts pandas or polars
cleaned_df = prep.clean_data(remove_outliers=True, outlier_threshold=3.0)
integrated_df = prep.integrate_data(other_df, on='id', how='left')
features = prep.feature_selection(target_col='y', n_features=10)
eda = prep.run_eda()                             # returns dict with shape, missing, dtypes
X_train, X_test, y_train, y_test = prep.prepare_datasets(target_col='y', test_size=0.2)
```

### `FeatureEngineer`

```python
from scomp_link import FeatureEngineer

fe = FeatureEngineer(
    interactions=True,        # polynomial interactions between numeric features
    log_transform=True,       # log1p for skewed features (skew > threshold)
    skew_threshold=0.8,       # skewness threshold for log transform
    date_features=True,       # extract year/month/dow/weekend from date columns
    target_encode=True,       # target-encode high-cardinality categoricals
    target_encode_threshold=8,  # min unique values to trigger target encoding
    auto_bin=True,            # quantile binning
    n_bins=5,                 # number of bins
)
X_train_eng = fe.fit_transform(X_train, y_train)
X_test_eng = fe.transform(X_test)
```

### `DataQualityReport`

```python
from scomp_link import DataQualityReport

dqr = DataQualityReport(df)
report = dqr.generate()    # returns dict with: overview, missing, constants, duplicates, correlations, cardinality
dqr.save_html('quality.html')
```

## Models

### `RegressorOptimizer`

```python
from scomp_link import RegressorOptimizer
from sklearn.linear_model import Ridge, Lasso
from sklearn.ensemble import GradientBoostingRegressor

models_to_test = {
    'Ridge': {'model': Ridge(), 'params_grid': {'alpha': [0.1, 1.0, 10.0]}},
    'GBR': {'model': GradientBoostingRegressor(), 'params_grid': {'n_estimators': [50, 100], 'max_depth': [3, 5]}},
}

opt = RegressorOptimizer(df, 'target', x_cols, x_complexity_col='x1',
                         models_to_test=models_to_test, select_features=True)
opt.estimate_optimization_time(time_per_combination=2)
opt.test_models_regression()
opt.grafico_fit_con_errore('Ridge')  # matplotlib plot
# Results: opt.model_results dict with Model, Params, fitted values
```

### `ClassifierOptimizer`

```python
from scomp_link import ClassifierOptimizer

opt = ClassifierOptimizer(df, 'target', x_cols, models_to_test=models, select_features=True)
opt.test_models_classification()
opt.print_results()
# Results: opt.model_results dict with Model, Params, Report, Confusion_Matrix
```

### `AnomalyDetector`

```python
from scomp_link import AnomalyDetector

detector = AnomalyDetector(
    contamination=0.05,
    methods=['iforest', 'lof', 'tabnet', 'transformer'],
    consensus_threshold=2,
    tabnet_epochs=50,
    transformer_epochs=80,
)
results = detector.fit_predict(df, features=['col1', 'col2'])
# results['data'] — DataFrame with is_anomaly column
# results['comparison'] — method-by-method stats
```

### `TimeSeriesForecaster`

```python
from scomp_link import TimeSeriesForecaster

fc = TimeSeriesForecaster(method='auto', horizon=30, seasonal_period=12)
fc.fit(series)                          # pandas Series
forecast = fc.predict()                 # Series of predicted values
ci = fc.predict_with_ci(steps=10)       # DataFrame with forecast, lower, upper
cv = fc.walk_forward_cv(series, n_splits=5, horizon=12)  # dict with mean_mae, mean_rmse, mean_mape
```

### Tuning

```python
from scomp_link import OptunaOptimizer, HalvingSearchOptimizer, EarlyStoppingCV

# Optuna
def param_space(trial):
    return {'n_estimators': trial.suggest_int('n_estimators', 50, 500), ...}
opt = OptunaOptimizer(ModelClass, param_space, scoring='r2', n_trials=100)
best_model = opt.optimize(X_train, y_train)

# Halving
halving = HalvingSearchOptimizer(model, param_grid, scoring='r2')
best_model = halving.optimize(X_train, y_train)
```

## Validation

### `Validator`

```python
from scomp_link import Validator

val = Validator(model)
metrics = val.evaluate(y_true, y_pred, task_type='regression')  # mse, rmse, mae, r2
scores = val.k_fold_cv(X, y, k=5)
loocv_scores = val.loocv(X, y)
val.generate_validation_report(y_true, y_pred, task_type='regression', report_name='report.html')
```

### `FairnessMetrics`

```python
from scomp_link import FairnessMetrics

fm = FairnessMetrics(y_true, y_pred, sensitive_feature=gender_array)
report = fm.compute_all()      # demographic_parity, disparate_impact, equalized_odds
summary = fm.summary(report)   # DataFrame
fig = fm.plot_fairness_report(report)
```

## Monitoring

### `DriftDetector`

```python
from scomp_link import DriftDetector

detector = DriftDetector(reference_df, psi_threshold=0.2, ks_alpha=0.05)
report = detector.detect(current_df, features=['col1', 'col2'])  # optional feature subset
summary = detector.summary(report)   # dict: drifted_features, total_features, max_psi, worst_feature
fig = detector.plot_drift_report(report)
fig_dist = detector.plot_feature_distribution('col1', current_df)
```

## Explainability

```python
from scomp_link import ShapExplainer, LimeExplainer

# SHAP
shap_exp = ShapExplainer(model, X_background[:100])
shap_exp.explain(X_test)
importance = shap_exp.feature_importance()  # DataFrame: feature, importance
fig = shap_exp.plot_importance(top_n=10)

# LIME
lime_exp = LimeExplainer(model, X_train, task='regression')  # or 'classification'
exp = lime_exp.explain_instance(X_test.iloc[0], num_features=5)
exp.as_list()   # [(feature_rule, weight), ...]
fig = lime_exp.plot_explanation(exp)
```


## Pipeline DSL (`>>` operator)

Compose ML pipelines and HTML reports with Airflow-style `>>` syntax. All steps are lazy — `>>` builds the chain, `.run()` executes it.

### ML Pipeline

```python
from scomp_link import CleanStep, SelectStep, ModelStep, TrainStep

results = (
    CleanStep(df)
    >> SelectStep("price", features=["sqm", "rooms", "floor"])
    >> ModelStep("numerical_prediction", metadata={"only_numerical_exogenous": True})
    >> TrainStep("regression", test_size=0.2, use_ensemble=False)
).run()
# returns: {"status": "success", "model_type": ..., "metrics": {...}}
```

Use an existing `ScompLinkPipeline` instance:
```python
pipeline = ScompLinkPipeline("My Project")
pipeline.import_and_clean_data(df)

results = (
    pipeline
    >> SelectStep("price")
    >> ModelStep("numerical_prediction")
    >> TrainStep("regression")
).run()
```

### Report Pipeline

```python
from scomp_link import SectionStep, TitleStep, TextStep, TableStep, GraphStep, SaveStep
from scomp_link.utils.report_html import ScompLinkHTMLReport

report = ScompLinkHTMLReport("Q4 Report")

(
    SectionStep("Results")
    >> TitleStep("Model Performance")
    >> TextStep("Trained on 10,000 samples.")
    >> TableStep(metrics_df, "Key Metrics")
    >> GraphStep(fig, "RMSE over folds")
    >> SaveStep("q4_report.html")
).run(report)
```

### LogStep (inspection)

```python
from scomp_link import LogStep

# Insert anywhere in a chain — logs state without modifying it
(
    CleanStep(df)
    >> LogStep("after clean")       # logs df shape + model_type
    >> SelectStep("y")
    >> LogStep("after select")
    >> TrainStep("regression")
).run()
```

### Step Reference

| Step | Context | Wraps |
|------|---------|-------|
| `CleanStep(df)` | ML | `pipeline.import_and_clean_data(df)` |
| `SelectStep(target, features=None)` | ML | `pipeline.select_variables()` |
| `ModelStep(objective, metadata=None)` | ML | `pipeline.choose_model()` |
| `TrainStep(task, **kwargs)` | ML | `pipeline.run_pipeline()` |
| `SectionStep(title)` | Report | `report.open_section()` (auto-closes previous) |
| `TitleStep(title)` | Report | `report.add_title()` |
| `TextStep(text)` | Report | `report.add_text()` |
| `GraphStep(fig, title)` | Report | `report.add_graph_to_report()` |
| `TableStep(df, title)` | Report | `report.add_dataframe()` |
| `RawGraphStep(svg, title)` | Report | `report.add_rawgraphs_to_report()` |
| `SaveStep(path)` | Report | `report.save_html()` (auto-closes section) |
| `LogStep(message=None)` | Both | transparent — logs state, passes through |


## Report Builder — Advanced Methods

New interactive components added to `ScompLinkHTMLReport`:

### `add_kpi_cards(metrics, cols=3)`
Row of colored KPI cards with optional trend indicators and status badges.
```python
report.add_kpi_cards({
    "RMSE": {"value": 0.81, "trend": "-0.05", "status": "good"},
    "R²":   {"value": 0.92, "trend": "+0.02", "status": "good", "subtitle": "test set"},
    "MAE":  0.65,   # simple value, no coloring
})
```

### `add_plotly_grid(figures, cols=2, titles=None, height=None)`
Multiple Plotly figures in a responsive CSS grid (not subplots).
```python
report.add_plotly_grid([fig1, fig2, fig3, fig4], cols=2, titles=["A","B","C","D"])
```

### `add_tabs(tabs, title="")`
Horizontal tabs switching between HTML, Plotly figures, or DataFrames.
```python
report.add_tabs({
    "Overview": "<p>Summary</p>",
    "Chart": plotly_fig,
    "Data": df,
}, title="Results")
```

### `add_cascading_content(title, dimensions, content_map, cascade=False)`
N-dimensional interactive dropdown navigation. Content can be HTML or Plotly figures.
```python
report.add_cascading_content(
    title="Results by Client × Year",
    dimensions=[
        {"label": "Client", "options": ["Alpha", "Beta"]},
        {"label": "Year",   "options": ["2024", "2025"]},
    ],
    content_map={
        ("Alpha", "2024"): fig_alpha_2024,
        ("Beta",  "2025"): "<p>No data</p>",
    },
    cascade=True,  # child options filter by parent selection
)
```

### `add_comparison_table(df, baseline_col, compare_cols, metric_col=None, higher_is_better=None)`
Comparison table with color-coded Δ deltas between columns.
```python
report.add_comparison_table(
    df=metrics_df,
    baseline_col="Model v1",
    compare_cols=["Model v2", "Model v3"],
    higher_is_better={"R2": True, "RMSE": False},
)
```

### `add_summary_stats(df, title="Data Summary")`
Auto-generated data profiling: type, non-null count, missing %, unique values, distribution.
```python
report.add_summary_stats(df, title="Training Data Overview")
```

### `add_dark_mode_toggle()`
Floating dark/light mode button (top-right corner).
```python
report.add_dark_mode_toggle()
```

### `add_dataframe()` — enhanced with `thresholds`
Conditional cell coloring based on thresholds (fully backward-compatible).
```python
report.add_dataframe(df, "Metrics", thresholds={
    "error": (0.10, 0.25, False),   # (green_max, red_min, higher_is_better)
    "r2":    (0.80, 0.50, True),
})
```

## Plotly Utilities — New Functions

New functions in `scomp_link.utils.plotly_utils`:

```python
from scomp_link.utils.plotly_utils import (
    fill_timeslots,
    normalize_to_index,
    index_chart,
    stacked_area_comparison,
)

# Pad/truncate array to exactly n slots
arr = fill_timeslots([1, 2, 3], n_slots=5, fill_value=0.0)  # [1, 2, 3, 0, 0]

# Normalize so mean == baseline (100 = average)
indexed = normalize_to_index([80, 100, 120], baseline=100)

# Index chart with toggle buttons (one per series group)
fig = index_chart({"Series A": [100,110,95], "Series B": [90,105,115]},
                  x_labels=["Jan","Feb","Mar"], title="Index Chart")

# Side-by-side 100% stacked area comparison
fig = stacked_area_comparison(
    data_left={"Cat A": [30,40,50], "Cat B": [70,60,50]},
    data_right={"Cat A": [20,30,45], "Cat B": [80,70,55]},
    categories=["Cat A", "Cat B"],
    x_labels=["2023","2024","2025"],
    title="Composition Comparison",
)
```

