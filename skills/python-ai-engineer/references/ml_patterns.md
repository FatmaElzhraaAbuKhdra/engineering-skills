# ML Patterns Reference

## Standard training loop (PyTorch)

```python
def train_epoch(model, loader, optimizer, criterion, device):
    model.train()
    total_loss = 0.0

    for batch in loader:
        inputs, targets = batch
        inputs, targets = inputs.to(device), targets.to(device)

        optimizer.zero_grad()
        outputs = model(inputs)
        loss = criterion(outputs, targets)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        optimizer.step()

        total_loss += loss.item()

    return total_loss / len(loader)
```

## Evaluation pattern

```python
@torch.no_grad()
def evaluate(model, loader, device):
    model.eval()
    predictions, labels = [], []

    for inputs, targets in loader:
        outputs = model(inputs.to(device))
        predictions.extend(outputs.argmax(dim=1).cpu().numpy())
        labels.extend(targets.numpy())

    return classification_report(labels, predictions)
```

## sklearn pipeline

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.ensemble import GradientBoostingClassifier

preprocessor = ColumnTransformer([
    ("num", StandardScaler(), numeric_cols),
    ("cat", OneHotEncoder(handle_unknown="ignore"), categorical_cols),
])

pipeline = Pipeline([
    ("prep", preprocessor),
    ("model", GradientBoostingClassifier()),
])
```

## Experiment tracking (minimal)

```python
import json, hashlib, time
from pathlib import Path

def save_experiment(config: dict, metrics: dict, artifacts_dir: str = "experiments"):
    run_id = hashlib.md5(json.dumps(config, sort_keys=True).encode()).hexdigest()[:8]
    path = Path(artifacts_dir) / run_id
    path.mkdir(parents=True, exist_ok=True)
    (path / "config.json").write_text(json.dumps(config, indent=2))
    (path / "metrics.json").write_text(json.dumps(metrics, indent=2))
    return run_id
```
