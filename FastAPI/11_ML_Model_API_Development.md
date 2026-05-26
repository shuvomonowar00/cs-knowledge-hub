# 11 - ML Model API Development

Official docs useful here:

- https://fastapi.tiangolo.com/advanced/events/
- https://fastapi.tiangolo.com/tutorial/request-files/

## ML API

**Simple Meaning**: An ML API receives input, runs a model, and returns predictions.

**Why It Exists**: It lets other systems use a model through HTTP.

## Model Loading

**Best Practice**

Load the model once during app startup, not on every request.

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_model("model.pkl")
    yield
```

## Prediction Endpoint

```python
class PredictionInput(BaseModel):
    text: str

class PredictionOutput(BaseModel):
    label: str
    confidence: float

@app.post("/predict", response_model=PredictionOutput)
def predict(data: PredictionInput, request: Request):
    model = request.app.state.model
    result = model.predict(data.text)
    return PredictionOutput(label=result.label, confidence=result.confidence)
```

## File Upload

```python
from fastapi import UploadFile, File

@app.post("/predict-file")
async def predict_file(file: UploadFile = File(...)):
    content = await file.read()
    return {"filename": file.filename, "size": len(content)}
```

## Async vs CPU/GPU Work

**Common Confusion**

`async def` helps with waiting for I/O. It does not magically make CPU-heavy inference faster.

**Best Practice**

For heavy ML workloads, consider worker queues, batching, model servers, or separate inference services.

## Batch Prediction

```python
class BatchPredictionInput(BaseModel):
    texts: list[str]

@app.post("/predict-batch")
def predict_batch(data: BatchPredictionInput):
    return {"count": len(data.texts), "predictions": []}
```

**Mini Lab**

Build `/predict`, `/predict-batch`, and `/predict-file` using a fake model loaded at startup.

