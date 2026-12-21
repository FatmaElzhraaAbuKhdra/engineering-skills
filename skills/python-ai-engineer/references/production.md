# Production AI Reference

## FastAPI model server

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import torch

app = FastAPI()
model = None  # loaded at startup

@app.on_event("startup")
async def load_model():
    global model
    model = torch.load("model.pt", weights_only=True)
    model.eval()

class PredictRequest(BaseModel):
    features: list[float]

class PredictResponse(BaseModel):
    label: int
    confidence: float

@app.post("/predict", response_model=PredictResponse)
async def predict(request: PredictRequest):
    with torch.no_grad():
        tensor = torch.tensor(request.features).unsqueeze(0)
        logits = model(tensor)
        probs = torch.softmax(logits, dim=-1)
        label = probs.argmax().item()
        confidence = probs.max().item()
    return PredictResponse(label=label, confidence=confidence)
```

## Model versioning checklist

- [ ] Pin all library versions in `requirements.txt`
- [ ] Hash training data splits (store hash, not data)
- [ ] Log hyperparameters and seed
- [ ] Save `state_dict`, not the whole model object
- [ ] Tag the git commit that produced the model

## Dockerfile for ML service

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Monitoring basics

- Track input distribution (mean, std, % nulls) per request batch.
- Alert when prediction distribution shifts by >15% from baseline.
- Log latency p50/p95/p99 — model inference and total request.
- Shadow mode: run new model in parallel, compare outputs before full rollout.
