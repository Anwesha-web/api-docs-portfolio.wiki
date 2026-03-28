# SmartLoan AI Risk Scoring Service (Vertex AI)

## 1. Overview
**Product Name:** SmartLoan AI Risk Scoring Service  
**Platform:** Google Cloud Vertex AI  
**Purpose:** Predicts loan default risk using a production-grade ML model deployed on Vertex AI endpoints.

This API enables banking and fintech systems to evaluate loan applications in real time by returning a risk score and classification (Low, Medium, High).

---

## 2. Architecture Summary
- Model trained using Vertex AI AutoML (Tabular)
- Deployed via Vertex AI Managed Endpoint
- Secured using Google Cloud IAM (OAuth 2.0)
- API exposed through API Gateway for validation and routing

---

## 3. Base URL
https://us-central1-aiplatform.googleapis.com/v1/projects/{project_id}/locations/us-central1/endpoints/{endpoint_id}:predict

---

## 4. Authentication

### Method: OAuth 2.0 Bearer Token

### Headers
Authorization: Bearer <ACCESS_TOKEN>  
Content-Type: application/json  

---

## 5. Endpoint Details

### POST /predict

**Description:** Returns loan risk prediction for a given applicant.

---

## 6. Request Structure

### Sample Request
```json
{
  "instances": [
    {
      "age": 35,
      "income": 75000,
      "credit_score": 680,
      "loan_amount": 20000,
      "employment_years": 5
    }
  ]
}
```

### Field Description
| Field | Type | Required | Description |
|------|------|---------|------------|
| age | Integer | Yes | Applicant age |
| income | Float | Yes | Annual income |
| credit_score | Integer | Yes | Credit score (300–850) |
| loan_amount | Float | Yes | Loan amount requested |
| employment_years | Integer | Yes | Years of employment |

---

## 7. Response Structure

### Sample Response
```json
{
  "predictions": [
    {
      "risk_score": 0.27,
      "risk_level": "Low",
      "confidence": 0.92
    }
  ]
}
```

### Field Description
| Field | Type | Description |
|------|------|------------|
| risk_score | Float | Default probability (0–1) |
| risk_level | String | Low / Medium / High |
| confidence | Float | Model confidence |

---

## 8. Error Handling

### Sample Error Response
```json
{
  "error": {
    "code": 400,
    "message": "Invalid input: credit_score out of range",
    "status": "INVALID_ARGUMENT"
  }
}
```

### Common Errors
| Code | Status | Description |
|------|--------|------------|
| 400 | INVALID_ARGUMENT | Invalid request input |
| 401 | UNAUTHENTICATED | Missing/invalid token |
| 403 | PERMISSION_DENIED | Access denied |
| 500 | INTERNAL | Server failure |

---

## 9. Model Details
- Type: Binary Classification
- Algorithm: AutoML Tabular
- Training Data: Historical loan datasets
- Features: Age, Income, Credit Score, Employment

---

## 10. Deployment Details
- Endpoint: Vertex AI Managed Endpoint
- Region: us-central1
- Autoscaling: Enabled (1–5 nodes)

---

## 11. AI Usage (Prompt & Provenance Log)
| Item | Details |
|------|--------|
| Tool | GitHub Copilot |
| Purpose | Generate initial API doc draft |
| AI Contribution | ~60% |
| Human Work | Validation, correction, structuring |
| Verification | Checked with GCP Vertex AI docs |

---

## 12. Best Practices
- Validate inputs before API call
- Use batch prediction for bulk requests
- Monitor latency via Cloud Monitoring
- Enable request/response logging

---

## 13. Versioning
- Version: v1.0  
- Last Updated: March 2026  

---

## 14. Support
- Team: Cloud AI Platform Team  
- Email: support@bankai.example.com

## 15. Model Deployment Reference

This API is powered by a model deployed using Vertex AI.

Refer to:
👉 Vertex AI Model Deployment Guide

Details:
- Model Name: credit-risk-model
- Endpoint ID: <endpoint_id>
- Region: us-central1