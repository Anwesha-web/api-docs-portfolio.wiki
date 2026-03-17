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

Request Body:
`json
{
  "amount": 1500,
  "currency": "USD",
  "customerid": "cust12345",
  "payment_method": "card"
}
`

#### Request Parameters:

| Field          | Type     | Description                                |
|----------------|----------|--------------------------------------------|
| amount         | integer  | Payment amount in cents                    |
| currency       | string   | Currency code (USD, INR, EUR)              |
| customer_id    | string   | Unique identifier for customer             |
| paymentmethod | string   | Payment method (card, wallet, banktransfer)|

Example cURL Request:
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

 Success Response:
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
Endpoint:  
`
GET /payments/{payment_id}
`

Path Parameters:

| Parameter   | Type   | Description                     |
|-------------|--------|---------------------------------|
| payment_id  | string | Unique identifier of the payment |

Example Request:
`bash
curl -X GET https://api.mycompany.com/v1/payments/pay_789123 \
-H "Authorization: Bearer YOURAPITOKEN"
`

Response:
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

3. List Payments
Endpoint:  
`
GET /payments
`

Query Parameters:

| Parameter | Type     | Description                  |
|-----------|----------|------------------------------|
| limit     | integer  | Number of records to return  |
| offset    | integer  | Pagination offset            |

Example Request:
`bash
curl -X GET "https://api.mycompany.com/v1/payments?limit=10&offset=0" \
-H "Authorization: Bearer YOURAPITOKEN"
`

Example Response:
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

⚠️ Error Codes
The API returns standard HTTP response codes:

| Status Code | Meaning                  |
|-------------|--------------------------|
| 200         | Request successful       |
| 201         | Resource created         |
| 400         | Bad request              |
| 401         | Unauthorized             |
| 404         | Resource not found       |
| 500         | Internal server error    |

Error Response Example:
`json
{
  "error": {
    "code": "invalid_request",
    "message": "Amount must be greater than zero"
  }
}
`

---

📊 Rate Limits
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

✅ Best Practices
- Always use HTTPS for secure communication  
- Store API tokens securely  
- Implement retry logic for transient failures  
- Handle error responses properly  
`

---<html>
<body>
<!--StartFragment--><div class="gE iv gt" style="font-size: 0.875rem; padding: 20px 0px 0px; cursor: auto; color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><br class="Apple-interchange-newline">
Anwesha Paul <apaul0102@gmail.com> | Anwesha Paul <apaul0102@gmail.com> | 3:11 PM (4 minutes ago) |   |  
-- | -- | -- | -- | --
Anwesha Paul <apaul0102@gmail.com>
to Lone | to Lone
to Lone

</div><div id=":2fc" style="color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div id=":2fb"><div class="KKSLrd"></div><div class="qQVYZb"></div></div><div class="utdU2e" id="avWBGd-59"></div><div class="wl4W9b" jsaction="LNSvUb:.CLIENT;xSdBYb:.CLIENT;CDWmBe:.CLIENT;EtHLdc:.CLIENT;pQnh7:.CLIENT;pKHw7e:.CLIENT;Z03mxd:.CLIENT;NZLNxf:.CLIENT;bXglpe:.CLIENT;mzh2Bc:.CLIENT" style="display: flex;"></div></div><div class="" style="color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="aHl" id="avWBGd-60" style="margin-left: -38px;"></div><div id=":2fr" tabindex="-1"></div><div class="ii gt" jslog="20277; u014N:xr6bB; 1:WyIjdGhyZWFkLWE6ci05Mjg5NDcxMDQ3MjczNDg5NDMiXQ..; 4:WyIjbXNnLWE6cjgzOTA1NjgzNDMwNTA0MTkzODgiLG51bGwsbnVsbCxudWxsLDEsMCxbMSwwLDBdLDUyNiwzNzIyLG51bGwsbnVsbCxudWxsLG51bGwsbnVsbCwxLG51bGwsbnVsbCxudWxsLG51bGwsbnVsbCxudWxsLG51bGwsbnVsbCxudWxsLDAsMCxudWxsLG51bGwsbnVsbCxudWxsLFsxLDBdXQ.." id=":2g0" style="direction: ltr; margin: 8px 0px 0px; padding: 0px; position: relative; font-size: 0.875rem; overflow-x: hidden;"><div class="a3s aiL" id=":2fa" style="direction: ltr; font: small / 1.5 Arial, Helvetica, sans-serif; overflow: auto hidden; position: relative;"><div id="avWBGd-63"><div dir="auto"><div dir="auto">Payment API Documentation</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📌" class="an1" alt="📌" aria-label="📌" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4cc/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>API Overview</div><div dir="auto">The Payment API enables developers to process payments, retrieve payment details, and manage transaction records through RESTful endpoints.  </div><div dir="auto">It supports:</div><div dir="auto">- Creating a payment  </div><div dir="auto">- Retrieving payment status  </div><div dir="auto">- Listing transactions  </div><div dir="auto">- Handling payment errors  </div><div dir="auto"><br></div><div dir="auto">All requests and responses use JSON format.</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🌐" class="an1" alt="🌐" aria-label="🌐" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f310/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Base URL</div><div dir="auto">`</div><div dir="auto"><a href="https://api.mycompany.com/v1" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1&amp;source=gmail&amp;ust=1773826960767000&amp;usg=AOvVaw0HlembtAacct8KhrdaOCmj" style="color: rgb(17, 85, 204);">https://api.mycompany.com/v1</a></div><div dir="auto">`</div><div dir="auto">All endpoints are relative to this base URL.  </div><div dir="auto">Example:  </div><div dir="auto">`</div><div dir="auto"><a href="https://api.mycompany.com/v1/payments" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/payments&amp;source=gmail&amp;ust=1773826960767000&amp;usg=AOvVaw3Lgjz-ztHU2PzpEmz1rwMK" style="color: rgb(17, 85, 204);">https://api.mycompany.com/v1/<wbr>payments</a></div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🔑" class="an1" alt="🔑" aria-label="🔑" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f511/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Authentication</div><div dir="auto">The API uses Bearer Token Authentication.  </div><div dir="auto">Include the token in the Authorization header.</div><div dir="auto"><br></div><div dir="auto">Example:</div><div dir="auto">`</div><div dir="auto">Authorization: Bearer YOURAPITOKEN</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Request Header Example:</div><div dir="auto">`</div><div dir="auto">GET /payments HTTP/1.1</div><div dir="auto">Host:<span> </span><a href="http://api.mycompany.com/" target="_blank" data-saferedirecturl="https://www.google.com/url?q=http://api.mycompany.com&amp;source=gmail&amp;ust=1773826960767000&amp;usg=AOvVaw3u2eRa6l-JORA93lav09qf" style="color: rgb(17, 85, 204);">api.mycompany.com</a></div><div dir="auto">Authorization: Bearer YOURAPITOKEN</div><div dir="auto">Content-Type: application/json</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📍" class="an1" alt="📍" aria-label="📍" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4cd/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Endpoints</div><div dir="auto"><br></div><div dir="auto">1. Create Payment</div><div dir="auto">Endpoint:  </div><div dir="auto">`</div><div dir="auto">POST /payments</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Request Body:</div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto">  "amount": 1500,</div><div dir="auto">  "currency": "USD",</div><div dir="auto">  "customerid": "cust12345",</div><div dir="auto">  "payment_method": "card"</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Request Parameters:</div><div dir="auto"><br></div><div dir="auto">| Field          | Type     | Description                                |</div><div dir="auto">|----------------|----------|-<wbr>------------------------------<wbr>-------------|</div><div dir="auto">| amount         | integer  | Payment amount in cents                    |</div><div dir="auto">| currency       | string   | Currency code (USD, INR, EUR)              |</div><div dir="auto">| customer_id    | string   | Unique identifier for customer             |</div><div dir="auto">| paymentmethod | string   | Payment method (card, wallet, banktransfer)|</div><div dir="auto"><br></div><div dir="auto">Example cURL Request:</div><div dir="auto">`bash</div><div dir="auto">curl -X POST<span> </span><a href="https://api.mycompany.com/v1/payments" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/payments&amp;source=gmail&amp;ust=1773826960768000&amp;usg=AOvVaw2PGD6YbBqMcESsHdRheoLv" style="color: rgb(17, 85, 204);">https://api.mycompany.com/v1/<wbr>payments</a><span> </span>\</div><div dir="auto">-H "Authorization: Bearer YOURAPITOKEN" \</div><div dir="auto">-H "Content-Type: application/json" \</div><div dir="auto">-d '{</div><div dir="auto">  "amount":1500,</div><div dir="auto">  "currency":"USD",</div><div dir="auto">  "customerid":"cust12345",</div><div dir="auto">  "payment_method":"card"</div><div dir="auto">}'</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Success Response:</div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto">  "paymentid": "pay789123",</div><div dir="auto">  "status": "success",</div><div dir="auto">  "amount": 1500,</div><div dir="auto">  "currency": "USD",</div><div dir="auto">  "created_at": "2026-03-16T10:45:00Z"</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto">2. Retrieve Payment Details</div><div dir="auto">Endpoint:  </div><div dir="auto">`</div><div dir="auto">GET /payments/{payment_id}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Path Parameters:</div><div dir="auto"><br></div><div dir="auto">| Parameter   | Type   | Description                     |</div><div dir="auto">|-------------|--------|------<wbr>---------------------------|</div><div dir="auto">| payment_id  | string | Unique identifier of the payment |</div><div dir="auto"><br></div><div dir="auto">Example Request:</div><div dir="auto">`bash</div><div dir="auto">curl -X GET<span> </span><a href="https://api.mycompany.com/v1/payments/pay_789123" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/payments/pay_789123&amp;source=gmail&amp;ust=1773826960768000&amp;usg=AOvVaw2h5frztLEEKjcQ2omTreIS" style="color: rgb(17, 85, 204);">https://api.mycompany.com/v1/<wbr>payments/pay_789123</a><span> </span>\</div><div dir="auto">-H "Authorization: Bearer YOURAPITOKEN"</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Response:</div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto">  "paymentid": "pay789123",</div><div dir="auto">  "amount": 1500,</div><div dir="auto">  "currency": "USD",</div><div dir="auto">  "status": "success",</div><div dir="auto">  "customerid": "cust12345",</div><div dir="auto">  "created_at": "2026-03-16T10:45:00Z"</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto">3. List Payments</div><div dir="auto">Endpoint:  </div><div dir="auto">`</div><div dir="auto">GET /payments</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Query Parameters:</div><div dir="auto"><br></div><div dir="auto">| Parameter | Type     | Description                  |</div><div dir="auto">|-----------|----------|------<wbr>------------------------|</div><div dir="auto">| limit     | integer  | Number of records to return  |</div><div dir="auto">| offset    | integer  | Pagination offset            |</div><div dir="auto"><br></div><div dir="auto">Example Request:</div><div dir="auto">`bash</div><div dir="auto">curl -X GET "<a href="https://api.mycompany.com/v1/payments?limit=10&amp;offset=0" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/payments?limit%3D10%26offset%3D0&amp;source=gmail&amp;ust=1773826960768000&amp;usg=AOvVaw0_0FS3fDwb5H8sGlFsDby5" style="color: rgb(17, 85, 204);">https://api.mycompany.com/v1/<wbr>payments?limit=10&amp;offset=0</a>" \</div><div dir="auto">-H "Authorization: Bearer YOURAPITOKEN"</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Example Response:</div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto">  "payments": [</div><div dir="auto">    {</div><div dir="auto">      "paymentid": "pay789123",</div><div dir="auto">      "amount": 1500,</div><div dir="auto">      "currency": "USD",</div><div dir="auto">      "status": "success"</div><div dir="auto">    },</div><div dir="auto">    {</div><div dir="auto">      "paymentid": "pay456987",</div><div dir="auto">      "amount": 2500,</div><div dir="auto">      "currency": "USD",</div><div dir="auto">      "status": "pending"</div><div dir="auto">    }</div><div dir="auto">  ]</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="⚠️" class="an1" alt="⚠️" aria-label="⚠️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/26a0_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Error Codes</div><div dir="auto">The API returns standard HTTP response codes:</div><div dir="auto"><br></div><div dir="auto">| Status Code | Meaning                  |</div><div dir="auto">|-------------|---------------<wbr>-----------|</div><div dir="auto">| 200         | Request successful       |</div><div dir="auto">| 201         | Resource created         |</div><div dir="auto">| 400         | Bad request              |</div><div dir="auto">| 401         | Unauthorized             |</div><div dir="auto">| 404         | Resource not found       |</div><div dir="auto">| 500         | Internal server error    |</div><div dir="auto"><br></div><div dir="auto">Error Response Example:</div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto">  "error": {</div><div dir="auto">    "code": "invalid_request",</div><div dir="auto">    "message": "Amount must be greater than zero"</div><div dir="auto">  }</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📊" class="an1" alt="📊" aria-label="📊" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4ca/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Rate Limits</div><div dir="auto">To ensure fair usage, the API enforces rate limits:</div><div dir="auto"><br></div><div dir="auto">| Limit                | Value |</div><div dir="auto">|-----------------------|-----<wbr>--|</div><div dir="auto">| Requests per minute   | 100   |</div><div dir="auto">| Requests per hour     | 5000  |</div><div dir="auto"><br></div><div dir="auto">If the limit is exceeded, the API returns:</div><div dir="auto">`</div><div dir="auto">429 Too Many Requests</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="✅" class="an1" alt="✅" aria-label="✅" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/2705/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Best Practices</div><div dir="auto">- Always use HTTPS for secure communication  </div><div dir="auto">- Store API tokens securely  </div><div dir="auto">- Implement retry logic for transient failures  </div><div dir="auto">- Handle error responses properly  </div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div></div></div></div></div></div><!--EndFragment-->
</body>
</html>Anwesha Paul <apaul0102@gmail.com>
3:11 PM (4 minutes ago)
to Lone

Payment API Documentation

📌 API Overview
The Payment API enables developers to process payments, retrieve payment details, and manage transaction records through RESTful endpoints.  
It supports:
- Creating a payment  
- Retrieving payment status  
- Listing transactions  
- Handling payment errors  

All requests and responses use JSON format.

---

🌐 Base URL
`
https://api.mycompany.com/v1
`
All endpoints are relative to this base URL.  
Example:  
`
https://api.mycompany.com/v1/payments
`

---

🔑 Authentication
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

📍 Endpoints

1. Create Payment
Endpoint:  
`
POST /payments
`

Request Body:
`json
{
  "amount": 1500,
  "currency": "USD",
  "customerid": "cust12345",
  "payment_method": "card"
}
`

Request Parameters:

| Field          | Type     | Description                                |
|----------------|----------|--------------------------------------------|
| amount         | integer  | Payment amount in cents                    |
| currency       | string   | Currency code (USD, INR, EUR)              |
| customer_id    | string   | Unique identifier for customer             |
| paymentmethod | string   | Payment method (card, wallet, banktransfer)|

Example cURL Request:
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

Success Response:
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

2. Retrieve Payment Details
Endpoint:  
`
GET /payments/{payment_id}
`

Path Parameters:

| Parameter   | Type   | Description                     |
|-------------|--------|---------------------------------|
| payment_id  | string | Unique identifier of the payment |

Example Request:
`bash
curl -X GET https://api.mycompany.com/v1/payments/pay_789123 \
-H "Authorization: Bearer YOURAPITOKEN"
`

Response:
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

3. List Payments
Endpoint:  
`
GET /payments
`

Query Parameters:

| Parameter | Type     | Description                  |
|-----------|----------|------------------------------|
| limit     | integer  | Number of records to return  |
| offset    | integer  | Pagination offset            |

Example Request:
`bash
curl -X GET "https://api.mycompany.com/v1/payments?limit=10&offset=0" \
-H "Authorization: Bearer YOURAPITOKEN"
`

Example Response:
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

⚠️ Error Codes
The API returns standard HTTP response codes:

| Status Code | Meaning                  |
|-------------|--------------------------|
| 200         | Request successful       |
| 201         | Resource created         |
| 400         | Bad request              |
| 401         | Unauthorized             |
| 404         | Resource not found       |
| 500         | Internal server error    |

Error Response Example:
`json
{
  "error": {
    "code": "invalid_request",
    "message": "Amount must be greater than zero"
  }
}
`

---

📊 Rate Limits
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

✅ Best Practices
- Always use HTTPS for secure communication  
- Store API tokens securely  
- Implement retry logic for transient failures  
- Handle error responses properly  
`

---
