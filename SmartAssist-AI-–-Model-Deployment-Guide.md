# SmartAssist AI Chatbot Deployment Guide

## 1. Overview
This document describes the deployment and usage of the **SmartAssist AI Chatbot** built on Google Cloud Vertex AI. The chatbot enables conversational interactions for customer support using LLMs and retrieval-based responses.

**Product Name:** SmartAssist AI  
**Purpose:** Provide intelligent chatbot responses using LLM + knowledge base integration.

---

## 2. Architecture

- LLM: Vertex AI (Gemini)
- Embeddings: Vertex AI Embeddings API
- Vector Store: Matching Engine / Pinecone
- Backend: Cloud Run / Flask API
- Storage: GCS / BigQuery
- Monitoring: Cloud Logging + Cloud Monitoring

**Flow:**  
User → API → Backend → Embeddings → Vector Search → LLM → Response

---

## 3. Prerequisites

- GCP Project with billing enabled
- Vertex AI API enabled
- IAM Roles:
  - Vertex AI User
  - Storage Admin
- Python 3.9+
- Required libraries:
  - `google-cloud-aiplatform`
  - `flask`

---

## 4. Authentication

```bash
gcloud auth login
gcloud config set project <PROJECT_ID>
```

---

## 5. Model Upload

Upload the LLM or custom model (if applicable) to Vertex AI Model Registry.

```bash
gcloud ai models upload \
  --region=us-central1 \
  --display-name=smartassist-chat-model \
  --artifact-uri=gs://chatbot-model-bucket/path/ \
  --container-image-uri=us-docker.pkg.dev/vertex-ai/prediction/pytorch-cpu.1-13:latest
```

**Note:**  
- For Gemini (managed models), direct upload is not required  
- This step applies when using fine-tuned or custom models

---

## 6. Endpoint Creation

Create an endpoint to serve chatbot responses.

```bash
gcloud ai endpoints create \
  --region=us-central1 \
  --display-name=smartassist-endpoint
```

---

## 7. Model Deployment

Deploy the model to the endpoint.

```bash
gcloud ai endpoints deploy-model <ENDPOINT_ID> \
  --region=us-central1 \
  --model=<MODEL_ID> \
  --display-name=chatbot-deployment \
  --machine-type=n1-standard-2 \
  --traffic-split=0=100
```

---

## 8. Embedding Creation

Generate embeddings for documents before storing them in the vector database.

```python
from vertexai.language_models import TextEmbeddingModel

model = TextEmbeddingModel.from_pretrained("textembedding-gecko")

embeddings = model.get_embeddings([
    "What is loan interest rate?"
])
```

---

## 9. Chat API Implementation

### Sample Backend (Flask)

```python
from flask import Flask, request, jsonify
import vertexai

app = Flask(__name__)

@app.route('/chat', methods=['POST'])
def chat():
    user_input = request.json['message']
    
    # Step 1: Retrieve context (pseudo)
    context = "Loan interest rates vary between 8% to 12%."

    # Step 2: Call LLM
    response = f"Based on your query: {user_input}, {context}"

    return jsonify({"response": response})

app.run(port=8080)
```

---

## 10. Deployment (Cloud Run)

```bash
gcloud run deploy smartassist-chatbot \
  --source . \
  --region=us-central1 \
  --allow-unauthenticated
```

---

## 11. Prediction Request (API Usage)

### Endpoint

```
POST https://us-central1-aiplatform.googleapis.com/v1/projects/<PROJECT_ID>/locations/us-central1/endpoints/<ENDPOINT_ID>:predict
```

### Request Body

```json
{
  "instances": [
    {
      "message": "What is the interest rate for loans?"
    }
  ]
}
```

### Response

```json
{
  "predictions": [
    {
      "response": "Loan interest rates vary between 8% to 12%."
    }
  ]
}
```

---

## 12. API Usage (Cloud Run Chat API)

### Endpoint

```
POST https://<CLOUD_RUN_URL>/chat
```

### Request

```json
{
  "message": "What is the interest rate for loans?"
}
```

### Response

```json
{
  "response": "Loan interest rates vary between 8% to 12%."
}
```

---

## 13. Error Handling

| Error Code | Description | Resolution |
|-----------|------------|------------|
| 400 | Invalid request | Check request body |
| 401 | Unauthorized | Verify credentials |
| 404 | Endpoint not found | Check URL |
| 500 | Server error | Check logs |

---

## 14. Monitoring & Logging

- Enable Cloud Logging for request tracking
- Monitor:
  - Response time
  - Error rates
  - Request volume

**Example Metrics:**
- Latency < 300ms
- Error Rate < 2%

---

## 15. Security Best Practices

- Use IAM roles with least privilege
- Sanitize user input before sending to LLM
- Avoid logging sensitive data

---

## 16. Versioning Strategy

- Maintain prompt versions
- Track model versions (Gemini updates)
- Store API versions (`/v1/chat`)

---

## 17. Troubleshooting

- Check Cloud Run logs
- Verify API request format
- Ensure embeddings service is working

---

## 18. Appendix

### Useful Commands

```bash
gcloud run services list
gcloud ai models list
gcloud ai endpoints list
```

### References
- https://cloud.google.com/vertex-ai/docs

---

## 19. Prompt & Provenance Log

| Field | Details |
|------|--------|
| Tool Used | GitHub Copilot |
| Prompt Intent | Generate chatbot API structure |
| Sources | Vertex AI Docs |
| AI Contribution | 65% |
| Human Edits | 35% (logic refinement, validation) |

---

**End of Document**