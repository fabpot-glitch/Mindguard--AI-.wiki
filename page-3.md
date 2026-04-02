# API Documentation

Complete API reference for Mindguard-AI.

## 🎯 Overview

Mindguard-AI provides both a Python SDK and REST API for integration into your applications.

## 📚 Python SDK

### Installation
```bash
pip install mindguard-ai
```

### Basic Usage
```python
from mindguard import MindguardAI, Config

# Initialize with default configuration
ai = MindguardAI()

# Or with custom configuration
config = Config(
    model_name="mindguard-v2",
    max_tokens=1024,
    temperature=0.7
)
ai = MindguardAI(config=config)
```

### Core Classes

#### `MindguardAI`

Main interface for the AI system.

**Constructor:**
```python
MindguardAI(
    api_key: str = None,
    config: Config = None,
    model_path: str = None
)
```

**Methods:**

##### `predict()`
```python
predict(
    input_data: Union[str, dict, list],
    **kwargs
) -> dict
```

Makes a prediction based on input data.

**Parameters:**
- `input_data` (str|dict|list): Input data for prediction
- `temperature` (float, optional): Sampling temperature (0.0-1.0)
- `max_length` (int, optional): Maximum output length
- `top_p` (float, optional): Nucleus sampling parameter

**Returns:**
- `dict`: Prediction results with confidence scores

**Example:**
```python
result = ai.predict(
    "What is artificial intelligence?",
    temperature=0.7,
    max_length=256
)

print(result)
# {
#     'prediction': 'AI is...',
#     'confidence': 0.95,
#     'tokens_used': 145
# }
```

##### `batch_predict()`
```python
batch_predict(
    inputs: list,
    batch_size: int = 32
) -> list
```

Process multiple inputs in batches.

**Example:**
```python
inputs = ["query1", "query2", "query3"]
results = ai.batch_predict(inputs, batch_size=16)
```

##### `train()`
```python
train(
    training_data: pd.DataFrame,
    epochs: int = 10,
    learning_rate: float = 0.001,
    validation_split: float = 0.2
) -> dict
```

Fine-tune the model on custom data.

**Example:**
```python
import pandas as pd

data = pd.read_csv('training_data.csv')
metrics = ai.train(
    training_data=data,
    epochs=20,
    learning_rate=0.0001
)

print(f"Training accuracy: {metrics['accuracy']}")
```

##### `evaluate()`
```python
evaluate(
    test_data: pd.DataFrame
) -> dict
```

Evaluate model performance.

#### `Config`

Configuration management class.
```python
config = Config(
    model_name="mindguard-v2",
    max_tokens=1024,
    temperature=0.7,
    top_p=0.9,
    frequency_penalty=0.0,
    presence_penalty=0.0
)
```

## 🌐 REST API

### Base URL
```
http://localhost:8000/api/v1
```

### Authentication

Include your API key in the header:
```bash
curl -X POST http://localhost:8000/api/v1/predict \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json"
```

### Endpoints

#### POST `/predict`

Make a single prediction.

**Request:**
```json
{
  "input": "Your input text here",
  "parameters": {
    "temperature": 0.7,
    "max_length": 256,
    "top_p": 0.9
  }
}
```

**Response:**
```json
{
  "prediction": "Generated output",
  "confidence": 0.95,
  "tokens_used": 145,
  "processing_time_ms": 234
}
```

**Example:**
```bash
curl -X POST http://localhost:8000/api/v1/predict \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "input": "What is machine learning?",
    "parameters": {
      "temperature": 0.7,
      "max_length": 200
    }
  }'
```

#### POST `/batch`

Process multiple inputs.

**Request:**
```json
{
  "inputs": [
    "First input",
    "Second input",
    "Third input"
  ],
  "parameters": {
    "temperature": 0.7
  }
}
```

**Response:**
```json
{
  "results": [
    {
      "prediction": "Output 1",
      "confidence": 0.92
    },
    {
      "prediction": "Output 2",
      "confidence": 0.88
    }
  ],
  "total_tokens": 456,
  "processing_time_ms": 567
}
```

#### GET `/models`

List available models.

**Response:**
```json
{
  "models": [
    {
      "name": "mindguard-v1",
      "version": "1.0.0",
      "size_mb": 1200,
      "status": "active"
    },
    {
      "name": "mindguard-v2",
      "version": "2.0.0",
      "size_mb": 2400,
      "status": "active"
    }
  ]
}
```

#### GET `/health`

Check API health.

**Response:**
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "uptime_seconds": 12345
}
```

## 📊 Response Codes

| Code | Description |
|------|-------------|
| 200  | Success |
| 400  | Bad Request - Invalid input |
| 401  | Unauthorized - Invalid API key |
| 429  | Too Many Requests - Rate limit exceeded |
| 500  | Internal Server Error |
| 503  | Service Unavailable - Model loading |

## 🔒 Rate Limits

- **Free Tier:** 100 requests/hour
- **Pro Tier:** 1,000 requests/hour
- **Enterprise:** Custom limits

## 💡 Best Practices

1. **Batch Requests**: Use batch endpoints for multiple inputs
2. **Error Handling**: Always implement retry logic
3. **Timeouts**: Set appropriate timeout values
4. **Caching**: Cache results when possible
5. **Monitoring**: Track token usage and costs

## 📝 Example Integration
```python
import requests
import time

class MindguardClient:
    def __init__(self, api_key, base_url="http://localhost:8000/api/v1"):
        self.api_key = api_key
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }
    
    def predict(self, input_text, max_retries=3):
        url = f"{self.base_url}/predict"
        payload = {
            "input": input_text,
            "parameters": {
                "temperature": 0.7,
                "max_length": 256
            }
        }
        
        for attempt in range(max_retries):
            try:
                response = requests.post(
                    url,
                    headers=self.headers,
                    json=payload,
                    timeout=30
                )
                response.raise_for_status()
                return response.json()
            except requests.exceptions.RequestException as e:
                if attempt == max_retries - 1:
                    raise
                time.sleep(2 ** attempt)  # Exponential backoff

# Usage
client = MindguardClient(api_key="your_key_here")
result = client.predict("What is AI?")
print(result['prediction'])
```

## 🔗 Related Documentation

- [Installation Guide](Installation-Guide)
- [Architecture Overview](Architecture-and-Design)
- [FAQ](FAQ-and-Troubleshooting)

---

**Need Help?** Open an [issue](https://github.com/fabpot-glitch/Mindguard--AI-/issues) or check the [FAQ](FAQ-and-Troubleshooting).