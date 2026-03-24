# 📘 Vertex AI Text Generation API – Developer Guide

## Overview
Vertex AI provides access to Google’s generative AI models for text generation, summarization, and chat-based applications.

This guide explains how to generate text using the Vertex AI API.

---

## Prerequisites
- GCP account with billing enabled  
- Vertex AI API enabled  
- Service account with proper permissions  
- `gcloud` CLI installed  

---

## 🔧 Authentication Setup

Run:
```
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
```

---

## 🚀 Generate Text Using API

### Endpoint
```
POST https://us-central1-aiplatform.googleapis.com/v1/projects/{project}/locations/us-central1/publishers/google/models/text-bison:predict
```

---

## 📥 Sample Request
```json
{
  "instances": [
    {
      "prompt": "Explain DevOps in simple terms"
    }
  ],
  "parameters": {
    "temperature": 0.7,
    "maxOutputTokens": 200
  }
}
```

---

## 📤 Sample Response
```json
{
  "predictions": [
    {
      "content": "DevOps is a practice that combines software development and IT operations to improve collaboration and delivery speed."
    }
  ]
}
```

---

## 🧪 Python Example
```python
from google.cloud import aiplatform

aiplatform.init(project="your-project-id", location="us-central1")

client = aiplatform.gapic.PredictionServiceClient()

response = client.predict(
    endpoint="projects/YOUR_PROJECT_ID/locations/us-central1/endpoints/YOUR_ENDPOINT_ID",
    instances=[{"prompt": "What is AI?"}],
)

print(response.predictions)
```

---

## ⚙️ Key Parameters

| Parameter         | Description                          |
|------------------|--------------------------------------|
| temperature      | Controls randomness of output        |
| maxOutputTokens  | Maximum tokens in response           |
| topP             | Controls diversity of output         |

---

## 💡 Use Cases
- Chatbots  
- Content generation  
- Developer documentation automation  
- Code explanation  

---

## ⚠️ Best Practices
- Use lower temperature for factual responses  
- Validate outputs before production use  
- Monitor token usage for cost control  

---

## 🔗 Related Documentation
- Prompt Engineering Guide  
- Model Tuning Documentation  
- Authentication & IAM Setup