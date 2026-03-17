## Overview

This guide helps developers quickly integrate and make their first payment request using the Payment API.

By the end of this guide, you will:
- Obtain an API key
- Configure authentication
- Send your first API request
- Process the response

---

## Prerequisites

Before using the Payment API, ensure you have the following:
- Basic knowledge of REST APIs
- A tool for making HTTP requests (Postman, curl, or any HTTP client)
- An API key from the developer portal
- Internet access

---

### Step 1: Create a Developer Account
To start using the API, create a developer account:
1. Visit the developer portal  
2. Sign up with your email  
3. Verify your email address  
4. Log in to the dashboard  

After registration, you can generate your API credentials.

---

### Step 2: Generate an API Key
Navigate to Dashboard → API Keys:
- Click Generate New Key
- Copy the generated API key

_**Example:**_

```text
sktestabc123xyz456
```

> ⚠️ Store your API key securely. Never expose it in public repositories.

---

### Step 3: Base URL

All API requests must use the following base URL:

```text
https://api.mycompany.com/v1
```

_**Example endpoint:**_

```text
https://api.mycompany.com/v1/payments
```

---

### Step 4: Authentication

The Payment API uses Bearer Token Authentication.  
Include your API key in the request header.

_**Example Header:**_

```text
Authorization: Bearer sktestabc123xyz456
```

---

### Step 5: Make Your First API Request

Create a payment using the Create Payment endpoint.

_**Endpoint:**_

```http
POST /payments
```

_**Example Request (cURL):**_

```bash
curl -X POST https://api.mycompany.com/v1/payments \
-H "Authorization: Bearer sktestabc123xyz456" \
-H "Content-Type: application/json" \
-d '{
  "amount": 1500,
  "currency": "USD",
  "customerid": "cust12345",
  "payment_method": "card"
}'
```

_**Request Body:**_

```json
{
  "amount": 1500,
  "currency": "USD",
  "customerid": "cust12345",
  "payment_method": "card"
}
```

_**Request parameters**_

| Field | Type | Description |
|----------------|----------|----------------------------------|
| amount | integer | Payment amount in cents |
| currency | string | Currency code |
| customer_id | string | Unique customer identifier |
| payment_method | string | Payment method used |

---

### Step 6: API Response

If the request succeeds, the API returns a JSON response.

_**Example Response:**_

```json
{
  "paymentid": "pay987654",
  "status": "success",
  "amount": 1500,
  "currency": "USD",
  "created_at": "2026-03-17T10:15:00Z"
}
```

---

### Step 7: Verify Payment Status

Check the payment status using the Retrieve Payment endpoint.

_**Endpoint:**_

```http
GET /payments/{payment_id}
```

_**Example Request:**_

```bash
curl -X GET https://api.mycompany.com/v1/payments/pay_987654 \
-H "Authorization: Bearer sktestabc123xyz456"
```

_**Example Response:**_

```json
{
  "paymentid": "pay987654",
  "status": "success",
  "amount": 1500,
  "currency": "USD"
}
```

---

## Handling Errors

If the request fails, the API returns an error message.

_**Example Error Response:**_

```json
{
  "error": {
    "code": "invalid_request",
    "message": "Currency is not supported"
  }
}
```

---

## Next Steps

Now that you made your first API call, you can explore additional features:
- Refund payments
- List transactions
- Manage customers
- Set up webhooks for payment notifications

Refer to the API documentation for more details.

---

## Helpful Tools
Developers commonly use these tools when testing APIs:
- Postman
- curl
- Insomnia
- HTTPie
