# Payment API Documentation

## 📌 API Overview
The Payment API enables developers to process payments, retrieve payment details, and manage transaction records through RESTful endpoints.  
It supports:
- Creating a payment  
- Retrieving payment status  
- Listing transactions  
- Handling payment errors  

All requests and responses use JSON format.

---

## 🌐 Base URL
`
https://api.mycompany.com/v1
`
All endpoints are relative to this base URL.  
Example:  
`
https://api.mycompany.com/v1/payments
`

---

## 🔑 Authentication
The API uses Bearer Token Authentication.  
Include the token in the Authorization header.

Example:
`
Authorization: Bearer YOURAPITOKEN
`

Request Header Example:
`
GET /payments HTTP/1.1
Host: [api.mycompany.com](http://api.mycompany.com/)
Authorization: Bearer YOURAPITOKEN
Content-Type: application/json
`

---

## 📍 Endpoints

### 1. Create Payment

**Endpoint:**  
`
POST /payments
`

**Request Body:**

`json
{
  "amount": 1500,
  "currency": "USD",
  "customerid": "cust12345",
  "payment_method": "card"
}
`

**Request Parameters:**

| Field          | Type     | Description                                |
|----------------|----------|--------------------------------------------|
| amount         | integer  | Payment amount in cents                    |
| currency       | string   | Currency code (USD, INR, EUR)              |
| customer_id    | string   | Unique identifier for customer             |
| paymentmethod | string   | Payment method (card, wallet, banktransfer)|

**Example cURL Request:**

`bash
curl -X POST https://api.mycompany.com/v1/payments \
-H "Authorization: Bearer YOURAPITOKEN" \
-H "Content-Type: application/json" \
-d '{
  "amount":1500,
  "currency":"USD",
  "customerid":"cust12345",
  "payment_method":"card"
}'
`

**Success Response:**

`json
{
  "paymentid": "pay789123",
  "status": "success",
  "amount": 1500,
  "currency": "USD",
  "created_at": "2026-03-16T10:45:00Z"
}
`

---

### 2. Retrieve Payment Details

**Endpoint:**

`
GET /payments/{payment_id}
`

**Path Parameters:**

| Parameter   | Type   | Description                     |
|-------------|--------|---------------------------------|
| payment_id  | string | Unique identifier of the payment |

**Example Request:**

`bash
curl -X GET https://api.mycompany.com/v1/payments/pay_789123 \
-H "Authorization: Bearer YOURAPITOKEN"
`

**Success Response:**

`json
{
  "paymentid": "pay789123",
  "amount": 1500,
  "currency": "USD",
  "status": "success",
  "customerid": "cust12345",
  "created_at": "2026-03-16T10:45:00Z"
}
`

---

## 3. List Payments

**Endpoint:** 
 
`
GET /payments
`

**Query Parameters:**

| Parameter | Type     | Description                  |
|-----------|----------|------------------------------|
| limit     | integer  | Number of records to return  |
| offset    | integer  | Pagination offset            |

**Example Request:**

`bash
curl -X GET "https://api.mycompany.com/v1/payments?limit=10&offset=0" \
-H "Authorization: Bearer YOURAPITOKEN"
`

**Example Response:**

`json
{
  "payments": [
    {
      "paymentid": "pay789123",
      "amount": 1500,
      "currency": "USD",
      "status": "success"
    },
    {
      "paymentid": "pay456987",
      "amount": 2500,
      "currency": "USD",
      "status": "pending"
    }
  ]
}
`

---

## ⚠️ Error Codes
The API returns standard HTTP response codes:

| Status Code | Meaning                  |
|-------------|--------------------------|
| 200         | Request successful       |
| 201         | Resource created         |
| 400         | Bad request              |
| 401         | Unauthorized             |
| 404         | Resource not found       |
| 500         | Internal server error    |

**Error Response Example:**

`json
{
  "error": {
    "code": "invalid_request",
    "message": "Amount must be greater than zero"
  }
}
`

---

## 📊 Rate Limits

To ensure fair usage, the API enforces rate limits:

| Limit                | Value |
|-----------------------|-------|
| Requests per minute   | 100   |
| Requests per hour     | 5000  |

If the limit is exceeded, the API returns:
`
429 Too Many Requests
`

---

## ✅ Best Practices

- Always use HTTPS for secure communication  
- Store API tokens securely  
- Implement retry logic for transient failures  
- Handle error responses properly  
`
