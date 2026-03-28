# SmartAssist AI Chatbot API (Vertex AI)

## 1. Overview
**Product Name:** SmartAssist AI Chatbot  
**Platform:** Google Cloud Vertex AI (LLM + RAG)  
**Purpose:** Provides conversational AI capabilities for customer support, knowledge retrieval, and task automation.

SmartAssist AI uses a Large Language Model (LLM) with Retrieval-Augmented Generation (RAG) to deliver accurate, context-aware responses.

---

## 2. Architecture Summary
- LLM hosted on Vertex AI (e.g., Gemini / PaLM)
- RAG pipeline using Vertex AI Search / Vector Store
- Backend orchestration via Cloud Functions / Cloud Run
- API exposed via API Gateway
- Authentication via OAuth 2.0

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

### POST /chat

**Description:** Sends a user query to SmartAssist AI and returns a generated response.

---

## 6. Request Structure

### Sample Request
```json
{
  "instances": [
    {
      "user_id": "user_123",
      "session_id": "session_456",
      "query": "What is my account balance?",
      "context": {
        "channel": "mobile_app",
        "language": "en"
      }
    }
  ]
}
```

### Field Description
| Field | Type | Required | Description |
|------|------|---------|------------|
| user_id | String | Yes | Unique user identifier |
| session_id | String | Yes | Conversation session ID |
| query | String | Yes | User input message |
| context | Object | No | Additional metadata (channel, language) |

---

## 7. Response Structure

### Sample Response
```json
{
  "predictions": [
    {
      "response": "Your current account balance is ₹25,430.",
      "intent": "balance_check",
      "confidence": 0.95,
      "sources": [
        "internal_kb/account_info"
      ]
    }
  ]
}
```

### Field Description
| Field | Type | Description |
|------|------|------------|
| response | String | Generated chatbot reply |
| intent | String | Detected user intent |
| confidence | Float | Confidence score |
| sources | Array | Knowledge sources used (RAG) |

---

## 8. Error Handling

### Sample Error Response
```json
{
  "error": {
    "code": 401,
    "message": "Authentication failed: Invalid token",
    "status": "UNAUTHENTICATED"
  }
}
```

### Common Errors
| Code | Status | Description |
|------|--------|------------|
| 400 | INVALID_ARGUMENT | Missing or invalid input |
| 401 | UNAUTHENTICATED | Invalid access token |
| 403 | PERMISSION_DENIED | Access restricted |
| 429 | RESOURCE_EXHAUSTED | Rate limit exceeded |
| 500 | INTERNAL | Server error |

---

## 9. RAG (Retrieval-Augmented Generation)

### Workflow
1. User query received
2. Query embedded into vector space
3. Relevant documents retrieved from vector DB
4. Context + query sent to LLM
5. Response generated with grounded data

---

## 10. Model Details
- Model Type: Large Language Model (LLM)
- Base Model: Gemini / PaLM (Vertex AI)
- Enhancement: RAG with enterprise knowledge base
- Capabilities:
  - Q&A
  - Intent detection
  - Context-aware conversations

---

## 11. Deployment Details
- Endpoint: Vertex AI Managed Endpoint
- Region: us-central1
- Autoscaling: Enabled (min: 1, max: 10 replicas)

---

## 12. Prompt Handling

### Example Prompt Sent to Model
```
You are a banking assistant. Answer the user's question using provided context.

Context:
User account balance: ₹25,430

User Query:
What is my account balance?
```

---

## 13. Monitoring & Logging

### Tools Used
- Cloud Logging
- Vertex AI Monitoring
- Custom dashboards (Grafana)

### Metrics Tracked
- Response latency
- Token usage
- Error rate
- Hallucination rate (manual evaluation)

---

## 14. Rate Limiting
- Default: 100 requests/min per user
- Burst support: Enabled

---

## 15. AI Usage (Prompt & Provenance Log)
| Item | Details |
|------|--------|
| Tool | GitHub Copilot |
| Purpose | Draft API documentation |
| AI Contribution | ~65% |
| Human Work | Refined prompts, added RAG details |
| Validation | Verified with Vertex AI implementation |

---

## 16. Best Practices
- Maintain session_id for conversation continuity
- Use context for better personalization
- Avoid sending sensitive data in prompts
- Monitor hallucination risks

---

## 17. Versioning
- Version: v1.0  
- Last Updated: March 2026  

---

## 18. Support
- Team: SmartAssist AI Platform Team  
- Email: support@smartassist.ai