# Vertex AI Model Deployment Guide

## 1. Overview
This document describes the end-to-end process for deploying a machine learning model using Google Cloud Vertex AI. It includes model upload, endpoint creation, deployment, and monitoring.

**Product Name:** SmartCredit Risk Scoring API  
**Purpose:** Provide real-time credit risk predictions for banking applications.

---

## 2. Architecture

- Model Training: Vertex AI Training (Custom Job)
- Model Registry: Vertex AI Model Registry
- Deployment: Vertex AI Endpoints
- Monitoring: Vertex AI Model Monitoring + Cloud Logging

**Flow:**  
Data → Training → Model Registry → Endpoint → Client Application

---

## 3. Prerequisites

- GCP Project with billing enabled
- Vertex AI API enabled
- IAM Roles:
  - Vertex AI Admin
  - Storage Admin
- gcloud CLI installed

---

## 4. Authentication

```bash
gcloud auth login
gcloud config set project <PROJECT_ID>
```

---

## 5. Model Upload

Upload a trained model to Vertex AI Model Registry.

```bash
gcloud ai models upload \
  --region=us-central1 \
  --display-name=credit-risk-model \
  --artifact-uri=gs://model-bucket/path/ \
  --container-image-uri=us-docker.pkg.dev/vertex-ai/prediction/sklearn-cpu.1-0:latest
```

**Parameters:**
- `artifact-uri`: GCS path where model artifacts are stored
- `container-image-uri`: Prebuilt container for prediction

---

## 6. Endpoint Creation

Create an endpoint to serve predictions.

```bash
gcloud ai endpoints create \
  --region=us-central1 \
  --display-name=credit-risk-endpoint
```

---

## 7. Model Deployment

Deploy the model to the endpoint.

```bash
gcloud ai endpoints deploy-model <ENDPOINT_ID> \
  --region=us-central1 \
  --model=<MODEL_ID> \
  --display-name=credit-risk-deployment \
  --machine-type=n1-standard-2 \
  --traffic-split=0=100
```

---

## 8. Prediction Request (API Usage)

### Endpoint
```
POST https://us-central1-aiplatform.googleapis.com/v1/projects/<PROJECT_ID>/locations/us-central1/endpoints/<ENDPOINT_ID>:predict
```

### Request Body
```json
{
  "instances": [
    {
      "income": 50000,
      "age": 35,
      "loan_amount": 20000
    }
  ]
}
```

### Response
```json
{
  "predictions": [
    {
      "risk_score": 0.23
    }
  ]
}
```

---

## 9. Error Handling

| Error Code | Description            | Resolution              |
|-----------|------------------------|--------------------------|
| 400       | Invalid input format   | Validate JSON schema     |
| 401       | Unauthorized           | Check IAM permissions    |
| 404       | Endpoint not found     | Verify endpoint ID       |
| 500       | Internal server error  | Retry or check logs      |

---

## 10. Monitoring & Logging

- Enable Vertex AI Model Monitoring
- Track:
  - Prediction latency
  - Error rate
  - Feature drift

**Example Metrics:**
- Latency < 200ms
- Error Rate < 1%

---

## 11. Security Best Practices

- Use IAM roles with least privilege
- Enable VPC Service Controls
- Encrypt data using CMEK

---

## 12. Versioning Strategy

- Maintain multiple model versions in Model Registry
- Use traffic splitting for A/B testing

---

## 13. Troubleshooting

- Check logs in Cloud Logging
- Verify container compatibility
- Ensure correct region configuration

---

## 14. Appendix

### Useful Commands

```bash
gcloud ai models list
gcloud ai endpoints list
```

### References
- https://cloud.google.com/vertex-ai/docs

---

## 15. Prompt & Provenance Log

| Field            | Details                          |
|------------------|----------------------------------|
| Tool Used        | GitHub Copilot                   |
| Prompt Intent    | Generate initial API structure   |
| Sources          | Vertex AI Docs                   |
| AI Contribution  | 60%                              |
| Human Edits      | 40% (validation, corrections)    |

---

**End of Document**