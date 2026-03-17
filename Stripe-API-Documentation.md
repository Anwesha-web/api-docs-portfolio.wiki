# Stripe API Documentation

## Introduction

Stripe is a payment processing platform that enables businesses to accept and manage online payments. The Stripe API allows developers to integrate payment functionality into applications, websites, and online stores.

Using the Stripe API, developers can manage financial transactions, retrieve payment information, and automate financial operations for online businesses.

This API is commonly used for:

- Online store payment processing
- Subscription billing
- Financial transaction management
- Payment tracking and reporting

---

## How to Connect to the Stripe API

To connect to the Stripe API, you must use the following base URL:

```
https://api.stripe.com
```

Before making API requests, you must create an account on the Stripe platform.

Steps:

1. Go to https://stripe.com  
2. Register for a Stripe account  
3. Obtain your API keys  
4. Use the API key to authenticate your requests  

---

## How to Authenticate to the Stripe API

Stripe API uses **Bearer Token Authentication**.

To authenticate your requests, include the following header:

```
Authorization: Bearer YOUR_API_KEY
```

### Example Authorization Header

```
Authorization: Bearer sk_test_51MD5fJIKqGepvEqghszNVi0n1TbFWKSASBDe2suzfWNzD7cfJCX2pcbR8fyXLGLcKIxBL1JJAA22WbLdTcP5Im4B00nCRyL1RX
```

Replace the API key with your own key from the Stripe dashboard.

---

## Requests and Responses

Stripe API communicates using **HTTP requests and JSON responses**.

### Common HTTP Response Codes

| Code | Meaning |
|-----|------|
| 200 | OK – Request successful |
| 400 | Bad Request – Invalid parameters |
| 401 | Unauthorized – Invalid API key |
| 404 | Not Found – Resource does not exist |
| 500 | Internal Server Error |

---

## Functionality

Using the Stripe API, developers can perform several operations such as:

- Check account balance
- Process payments
- Manage subscriptions
- Retrieve transaction data
- Manage customers
- Generate financial reports

---

## Balance

The **Balance API** allows developers to retrieve the current balance available in the Stripe account.

This request returns both:

- Available balance
- Pending balance

Only the **GET method** is supported for this operation.

---

## Endpoint

```
GET /v1/balance
```

### Full Endpoint URL

```
{{baseUrl}}/v1/balance
```

Example:

```
https://api.stripe.com/v1/balance
```

---

## Example Request

```http
GET /v1/balance
Host: api.stripe.com
Authorization: Bearer YOUR_API_KEY
```

---

## Responses

Responses from the Stripe API return standard HTTP response codes.

### Response Code: 200 OK

```json
{
  "object": "balance",
  "available": [
    {
      "amount": 0,
      "currency": "bgn",
      "source_types": {
        "card": 0
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "bgn",
      "source_types": {
        "card": 0
      }
    }
  ]
}
```

---

## Parameters

| Parameter | Description | Type | Required | Example |
|-----------|-------------|------|----------|---------|
| parameter1 | Specifies when the parameter should be used in the request | String | Optional | example_value |

---

## Summary

The Stripe API provides developers with powerful tools to manage online payments and financial operations. By authenticating requests using an API key and interacting with available endpoints, developers can easily integrate payment functionality into their applications.