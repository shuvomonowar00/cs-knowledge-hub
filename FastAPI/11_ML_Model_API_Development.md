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

## Deep Understanding Layer

### ML Inference API

**What It Is**

An ML inference API exposes a trained model through HTTP so other systems can request predictions.

**Why It Is Needed**

Most products do not call ML models directly from notebooks. They need stable APIs that validate input, run inference, and return predictable responses.

**Mental Model**

The API is the serving layer. The model is the brain. The schema is the contract that keeps inputs and outputs clean.

### Model Loading

**What It Is**

Model loading means reading the trained model into memory.

**Why It Is Needed**

Loading a model can be slow. If you load it per request, the API becomes very slow and wastes memory.

**Best Practice**

Load the model during startup with lifespan, store it in `app.state`, and reuse it.

### Prediction Schema

**What It Is**

Prediction schemas define what the model accepts and returns.

**Why It Is Needed**

Clients need stable input and output contracts. Your model code also needs clean validated data.

**Syntax Breakdown**

```python
class PredictionOutput(BaseModel):
    label: str
    confidence: float
```

- `label`: predicted class or result.
- `confidence`: model score.
- This schema makes the response predictable.

### Async And Heavy Work

**Common Confusion**

Async helps when waiting for I/O. It does not make CPU-heavy or GPU-heavy inference automatically faster.

**Practical Use Case**

For high traffic ML APIs, consider batching, queue workers, model servers, or separate inference services.

**Mini Lab**

Create a fake sentiment model with startup loading. Add single prediction, batch prediction, and a clear error response for empty text.
