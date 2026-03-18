# Refund API Documentation
## 📌 API Overview

The Refund API enables developers to:

- 🔄 Initiate refunds for completed payments
- 📊 Retrieve refund details
- 📡 Track refund processing status

This API supports:

- Customer returns
- Transaction corrections
- Charge reversals

Use cases:  
🛒 E-commerce • 💼 Payment platforms • 🔄 Subscription services

✨ Built on RESTful principles with JSON request/response bodies.

✨ Key Features

- 🔄 Create refunds for completed payments
- 📊 Retrieve refund status
- 📋 List refund transactions
- 📡 Webhook notifications
- 🧩 SDK integrations
- ⚖️ Rate limiting & pagination support

---

## 🌐 Base URL

`https://api.mycompany.com/v1`

**Example endpoint:**

`https://api.mycompany.com/v1/refunds`

---

## 🔑 Authentication Guide

The Refund API uses Bearer Token Authentication.  
Include your API key in the request header.

**Example Header:**

`Authorization: Bearer YOURAPIKEY`

**Example Request:**

```bash
curl https://api.mycompany.com/v1/refunds \
-H "Authorization: Bearer YOURAPIKEY"
```

🔑 Obtaining an API Key

1. Log in to the Developer Dashboard
2. Navigate to API Keys
3. Generate a new key
4. Copy & securely store the key

**Example:**

`sktestabc123xyz456`

---

## 🚀 Getting Started

Step 1 — Identify Payment
Refunds must reference an existing payment.  
**Example payment ID:**

`pay_987654`

Step 2 — Send Refund Request

**Endpoint:**

`POST /refunds`

**Example Request:**

```bash
curl -X POST https://api.mycompany.com/v1/refunds \
-H "Authorization: Bearer YOURAPIKEY" \
-H "Content-Type: application/json" \
-d '{
 "paymentid": "pay987654",
 "amount": 1500,
 "reason": "product_return"
}'
```

**Example Response:**

```json
{
 "refundid": "ref123456",
 "paymentid": "pay987654",
 "status": "processed",
 "amount": 1500
}
```

---

## 📖 API Reference

### 📝 Create Refund

**Endpoint:**

`POST /refunds`

**Response Example:**

```json
{
  "refundid": "ref123456",
  "status": "processed",
  "amount": 1500,
  "paymentid": "pay987654"
}
```

---

### 🔍 Retrieve Refund

**Endpoint:**

`GET /refunds/{refund_id}`

**Response Example:**

```json
{
  "refundid": "ref123456",
  "paymentid": "pay987654",
  "status": "processed",
  "amount": 1500,
  "reason": "product_return"
}
```

---

### 📋 List Refunds

**Endpoint:**

`GET /refunds`

**Response Example:**

```json
{
  "refunds": [
    {
      "refundid": "ref123456",
      "paymentid": "pay987654",
      "status": "processed",
      "amount": 1500
    },
    {
      "refundid": "ref654321",
      "paymentid": "pay456789",
      "status": "pending",
      "amount": 1000
    }
  ]
}
```

---

## ⚠️ Error Handling

| Code   | Meaning               |
| ------ | --------------------- |
| ✅ 200 | Successful request    |
| 🆕 201 | Resource created      |
| ❌ 400 | Invalid request       |
| 🔒 401 | Unauthorized          |
| 🔍 404 | Resource not found    |
| 💥 500 | Internal server error |

Example Error Response:

```json
{
 "error": {
  "code": "refundnotallowed",
  "message": "Refund exceeds payment amount"
 }
}
```

---

## 📡 Webhooks Guide

Webhooks notify your app when refund events occur.

Events

- 🟢 refund.created
- 🟡 refund.processed
- 🔴 refund.failed

Webhook Endpoint Example:
`https://example.com/webhooks/refunds`

Payload Example:
```json
{
  "event": "refund.processed",
  "data": {
    "refundid": "ref123456",
    "paymentid": "pay987654",
    "amount": 1500
  }
}
```

---

## 📊 Rate Limits

- ⏱️ 100 requests per minute
- 📈 5000 requests per hour

Exceeded limits return:  
`429 Too Many Requests`

---

## 💻 SDK Examples

🐍 Python
```python
import requests

url="https://api.mycompany.com/v1/refunds"
headers={
"Authorization":"Bearer YOURAPIKEY",
"Content-Type":"application/json"
}
data={
"paymentid":"pay987654",
"amount":1500,
"reason":"product_return"
}
response=[requests.post](http://requests.post/)(url,json=data,headers=headers)
print(response.json())
```

## ⚡ JavaScript

```javascript
const axios=require("axios")

[axios.post](http://axios.post/)(
"https://api.mycompany.com/v1/refunds",
{
paymentid:"pay987654",
amount:1500,
reason:"product_return"
},
{
headers:{Authorization:"Bearer YOURAPIKEY"}
}
).then(res=>console.log(res.data))
```

---

## 🛠️ Troubleshooting

This section helps developers resolve common integration issues.

---

🔑 Authentication Error
Problem:
`401 Unauthorized`

Solution:

- ✅ Verify API key
- ✅ Ensure Authorization header format is correct

---

💸 Invalid Refund Amount
Problem:
`refundnotallowed`

Solution:

- ✅ Ensure refund amount does not exceed original payment

---

📡 Webhook Not Received

Possible Causes:

- ❌ Incorrect webhook URL
- ❌ Firewall blocking requests
- ❌ Server returning non-200 response

Solution:

- ✅ Verify webhook endpoint
- ✅ Check server logs
- ✅ Confirm webhook configuration

---

## 📜 Changelog

This section records all API changes.

| Version | Date       | Changes                            |
| ------- | ---------- | ---------------------------------- |
| v1.2    | 2026-03-15 | ✨ Added webhook support           |
| v1.1    | 2026-02-10 | 💳 Added partial refund capability |
| v1.0    | 2026-01-01 | 🚀 Initial API release             |

---

📝 Release Notes

🔖 Version 1.2
New features:

- 🔔 Added refund webhook events
- 🛠️ Improved error messages
- ⚡ Performance optimizations for refund processing

🔖 Version 1.1
Enhancements:

- 💳 Support for partial refunds
- ✅ Improved response validation

---

## 🔄 Migration Guide

This guide helps developers migrate between API versions.

📦 Migrating from v1.0 ➝ v1.1

Changes introduced:

- 💳 Partial refunds supported
- 📑 Updated refund response format

🧾 Old response:

```json
{
  "refundid": "ref123456",
  "status": "processed"
}
```

🧾 New response:

```json
{
  "refundid": "ref123456",
  "paymentid": "pay987654",
  "status": "processed",
  "amount": 1500
}
```

---

### 🛠️ Migration Steps

1. 🔄 Update API endpoint version if required
2. 🧩 Update response parsing logic
3. 📑 Handle additional fields in responses
4. 🧪 Test integration in staging environment

---

## ✅ Best Practices

- ✔️ Validate payment before issuing refunds
- 🔁 Implement retry logic for API calls
- 📝 Log refund events for auditing
- 📡 Monitor webhook notifications

---

## 🔮 Next Steps

Extend refund workflows with:

- 📦 Bulk refunds
- 🤖 Automated refund workflows
- 📊 Refund analytics dashboards
- 📢 Customer notification systems
