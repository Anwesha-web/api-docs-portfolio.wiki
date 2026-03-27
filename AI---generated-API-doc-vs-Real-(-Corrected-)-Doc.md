# 🔴 Scenario: AI-generated API doc vs Real (Corrected) Doc

## 🧠 Context
**API:** Get Loan Risk Score  
Used in a banking AI system.

---

## 🤖 1. AI-Generated Documentation (RAW – Incorrect)

```http
POST /risk-score
```

**Description:**  
Returns the risk score for a user.

### Request
```json
{
  "user_id": "12345"
}
```

### Response
```json
{
  "risk_score": 0.82,
  "status": "approved"
}
```

---

## ❌ Problems in AI Output

### 1. Missing Authentication
- No mention of API key or OAuth

### 2. Wrong Business Logic
- AI assumed:
  - `risk_score = 0.82 → approved`

**Actual Logic:**
- Score > 0.7 = **HIGH RISK → REJECTED**

---

### 3. Missing Required Fields
Actual API requires:
- `income`
- `credit_history_length`
- `existing_loans`

---

### 4. No Error Handling
Missing:
- 400 errors
- 401 unauthorized
- 500 failures

---

### 5. No Edge Cases
- Missing data scenarios
- Model failure cases

---

### 6. Misleading for Developers
- Can lead to incorrect implementation

---

## ✅ 2. Corrected Documentation (By Technical Writer)

---

## **POST /v1/risk-score**

### 🔹 Overview
Generates a credit risk score using an ML model based on applicant financial data.

---

### 🔐 Authentication
```http
Authorization: Bearer <API_TOKEN>
```

---

### 📥 Request Body
```json
{
  "user_id": "12345",
  "income": 50000,
  "credit_history_length": 5,
  "existing_loans": 2
}
```

---

### 📤 Response
```json
{
  "risk_score": 0.82,
  "risk_level": "HIGH",
  "decision": "REJECTED"
}
```

---

### 📊 Decision Logic

| Risk Score Range | Risk Level | Decision  |
|------------------|-----------|-----------|
| 0.0 – 0.4        | LOW       | APPROVED  |
| 0.4 – 0.7        | MEDIUM    | REVIEW    |
| 0.7 – 1.0        | HIGH      | REJECTED  |

---

### ⚠️ Error Responses

#### 400 Bad Request
```json
{
  "error": "Missing required field: income"
}
```

#### 401 Unauthorized
```json
{
  "error": "Invalid or missing API token"
}
```

#### 500 Internal Server Error
```json
{
  "error": "Model inference failed"
}
```

---

### 🔁 Retry Guidelines
- Retry only for **5xx errors**
- Use exponential backoff (max 3 retries)

---

### ⚡ Notes
- Risk score generated using **Vertex AI deployed model**
- Model version: `risk-model-v3.2`
- Average response time: ~200ms

---

## 🔥 Key Difference

| AI Output | Technical Writer Output |
|----------|------------------------|
| Generic | System-aware |
| Sometimes incorrect | Verified |
| No structure | Proper sections |
| No edge cases | Covers real-world usage |
| Unsafe to use | Production-ready |

---

## 🎯 Interview Explanation

> AI generated an initial draft, but it lacked accuracy, business logic, and structure. I validated it against the actual system, corrected logic errors, added authentication, error handling, and edge cases, and transformed it into a production-ready document.