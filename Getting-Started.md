# Getting Started

## Installation

```bash
pip install scomp-link
```

**Optional extras:**
```bash
pip install scomp-link[mcp]     # MCP server for AI agents
pip install scomp-link[serve]   # Flask for REST API serving
```

Requires Python 3.10+. All heavy dependencies (torch, transformers, tensorflow) are lazy-loaded.

## Your First Pipeline (CLI)

```bash
# 1. Profile data
scomp-link describe --data train.csv

# 2. Train + tune
scomp-link tune --data train.csv --target price --task regression --method optuna --n-trials 50 --save-artifact model.scomp

# 3. Validate
scomp-link validate --artifact model.scomp --data test.csv --target price --report report.html

# 4. Deploy
scomp-link serve --artifact model.scomp --port 8080
```

## Your First Pipeline (Python)

```python
from scomp_link import ScompLinkPipeline, ScompArtifact
import pandas as pd

df = pd.read_csv("train.csv")

pipe = ScompLinkPipeline("House Prices")
pipe.set_objectives(["Minimize RMSE"])
pipe.import_and_clean_data(df)
pipe.select_variables(target_col='price')
pipe.choose_model("numerical_prediction")
results = pipe.run_pipeline(task_type="regression")

# Save
artifact = ScompArtifact()
artifact.set_model(pipe.model)
artifact.set_config(task_type='regression', target_col='price')
artifact.set_metrics(results['metrics'])
artifact.save('model.scomp')
```

## YAML Pipeline (Zero Code)

```yaml
# pipeline.yaml
data: train.csv
target: price
task: regression
engineer:
  interactions: true
  log_transform: true
tune:
  method: optuna
  n_trials: 50
save: model.scomp
```

```bash
scomp-link pipeline --config pipeline.yaml
```
