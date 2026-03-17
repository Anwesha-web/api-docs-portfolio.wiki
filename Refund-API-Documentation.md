---

💳 Refund API Documentation

---

📘 Overview
The Refund API enables developers to:  
- 🔄 Initiate refunds for completed payments  
- 📊 Retrieve refund details  
- 📡 Track refund processing status  

Use cases:  
🛒 E-commerce • 💼 Payment platforms • 🔄 Subscription services  

✨ Built on RESTful principles with JSON request/response bodies.  

---

✨ Key Features
- 🔄 Create refunds for completed payments  
- 📊 Retrieve refund status  
- 📋 List refund transactions  
- 📡 Webhook notifications  
- 🧩 SDK integrations  
- ⚖️ Rate limiting & pagination support  

---

🏗️ Architecture Overview

`text
+-------------------+
| Client App |
| (Web / Mobile) |
+---------+---------+
          |
          | API Request
          |
+---------v---------+
| API Gateway |
| Authentication |
| Rate Limiting |
+---------+---------+
          |
          |
+---------v---------+
| Refund Service |
| Business Logic |
| Validation |
+---------+---------+
          |
          |
+---------v---------+
| Payment Database |
| Transaction Data |
+---------+---------+
          |
          |
+---------v---------+
| Webhook Service |
| Event Notification|
+---------+---------+
          |
          |
+---------v---------+
| Merchant System |
| Refund Updates |
+-------------------+
`

---

🔑 Authentication Guide
Uses Bearer Token Authentication.  
Include your API key in the request header:  

`
Authorization: Bearer YOURAPIKEY
`

---

🚀 Getting Started

Step 1 — Identify Payment
Refunds must reference an existing payment.  
Example payment ID:  
`
pay_987654
`

Step 2 — Send Refund Request
Endpoint:  
`
POST /refunds
`

Example Request:  
`bash
curl -X POST https://api.mycompany.com/v1/refunds \
-H "Authorization: Bearer YOURAPIKEY" \
-H "Content-Type: application/json" \
-d '{
 "paymentid": "pay987654",
 "amount": 1500,
 "reason": "product_return"
}'
`

Example Response:  
`json
{
 "refundid": "ref123456",
 "paymentid": "pay987654",
 "status": "processed",
 "amount": 1500
}
`

---

📖 API Reference

🔄 Create Refund
`
POST /refunds
`

📌 Retrieve Refund
`
GET /refunds/{refund_id}
`

Example:  
`bash
curl -X GET https://api.mycompany.com/v1/refunds/ref_123456 \
-H "Authorization: Bearer YOURAPIKEY"
`

📋 List Refunds
`
GET /refunds
`

Supports pagination with limit and offset.  

---

⚠️ Error Handling

| Code | Meaning |
|------|---------|
| ✅ 200 | Successful request |
| 🆕 201 | Resource created |
| ❌ 400 | Invalid request |
| 🔒 401 | Unauthorized |
| 🔍 404 | Resource not found |
| 💥 500 | Internal server error |

Example Error Response:  
`json
{
 "error": {
  "code": "refundnotallowed",
  "message": "Refund exceeds payment amount"
 }
}
`

---

📡 Webhooks Guide

Supported events:  
- refund.created  
- refund.processed  
- refund.failed  

Example Payload:  
`json
{
 "event": "refund.processed",
 "data": {
  "refundid": "ref123456",
  "paymentid": "pay987654",
  "amount": 1500
 }
}
`

---

📊 Rate Limits

- ⏱️ 100 requests per minute  
- 📈 5000 requests per hour  

Exceeded limits return:  
`
429 Too Many Requests
`

---

💻 SDK Examples

🐍 Python
`python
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
`

⚡ JavaScript
`javascript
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
`

---

🛠️ Troubleshooting

- 401 Unauthorized → Verify API key & header format  
- refundnotallowed → Ensure refund ≤ payment amount  
- Webhook not received → Check URL, firewall, server logs  

---

📝 Changelog

- v1.2 (2026-03-15) → Added webhook support  
- v1.1 (2026-02-10) → Added partial refunds  
- v1.0 (2026-01-01) → Initial release  

---

📢 Release Notes (v1.2)

- 📡 Webhook notifications for refund events  
- ⚡ Improved API performance  
- 🛡️ Enhanced error messages  

---

🔄 Migration Guide

From v1.0 → v1.1  
- Added partial refund support  
- Updated refund response format  

Old:  
`json
{
 "refundid": "ref123456",
 "status": "processed"
}
`

New:  
`json
{
 "refundid": "ref123456",
 "paymentid": "pay987654",
 "status": "processed",
 "amount": 1500
}
`

---

✅ Best Practices

- ✔️ Validate payment before issuing refunds  
- 🔁 Implement retry logic for API calls  
- 📝 Log refund events for auditing  
- 📡 Monitor webhook notifications  

---

🔮 Next Steps

Extend refund workflows with:  
- 📦 Bulk refunds  
- 🤖 Automated refund workflows  
- 📊 Refund analytics dashboards  
- 📢 Customer notification systems  

---<html>
<body>
<!--StartFragment--><div class="gE iv gt" style="font-size: 0.875rem; padding: 20px 0px 0px; cursor: auto; color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><br class="Apple-interchange-newline">
Anwesha Paul <apaul0102@gmail.com> | Anwesha Paul <apaul0102@gmail.com> | 6:47 PM (2 minutes ago) |   |  
-- | -- | -- | -- | --
Anwesha Paul <apaul0102@gmail.com>
to me | to me
to me

</div><div id=":oe" style="color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div id=":of"><div class="KKSLrd"></div><div class="qQVYZb"></div></div><div class="utdU2e" id="avWBGd-13"></div><div class="wl4W9b" jsaction="LNSvUb:.CLIENT;xSdBYb:.CLIENT;CDWmBe:.CLIENT;EtHLdc:.CLIENT;pQnh7:.CLIENT;pKHw7e:.CLIENT;Z03mxd:.CLIENT;NZLNxf:.CLIENT;bXglpe:.CLIENT;mzh2Bc:.CLIENT" style="display: flex;"></div></div><div class="" style="color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="aHl" id="avWBGd-14" style="margin-left: -38px;"></div><div id=":op" tabindex="-1"></div><div class="ii gt" jslog="20277; u014N:xr6bB; 1:WyIjdGhyZWFkLWE6ci03MjUyNjgzNTUwMzQ5Mjg4NzgxIl0.; 4:WyIjbXNnLWE6ci00MTQ3MjI5NTMxMjYzMDQwMDEwIixudWxsLG51bGwsbnVsbCwxLDAsWzEsMCwwXSw2NjYsNDUyNCxudWxsLG51bGwsbnVsbCxudWxsLG51bGwsMSxudWxsLG51bGwsbnVsbCxudWxsLG51bGwsbnVsbCxudWxsLG51bGwsbnVsbCwwLDAsbnVsbCxudWxsLG51bGwsbnVsbCxbMSwwXV0." id=":oh" style="direction: ltr; margin: 8px 0px 0px; padding: 0px; position: relative; font-size: 0.875rem; overflow-x: hidden;"><div class="a3s aiL" id=":og" style="direction: ltr; font: small / 1.5 Arial, Helvetica, sans-serif; overflow: auto hidden; position: relative;"><div id="avWBGd-17"><div dir="auto">---<div dir="auto"><br></div><div dir="auto"><img data-emoji="💳" class="an1" alt="💳" aria-label="💳" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4b3/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Refund API Documentation</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📘" class="an1" alt="📘" aria-label="📘" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4d8/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Overview</div><div dir="auto">The Refund API enables developers to:  </div><div dir="auto">-<span> </span><img data-emoji="🔄" class="an1" alt="🔄" aria-label="🔄" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f504/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Initiate refunds for completed payments  </div><div dir="auto">-<span> </span><img data-emoji="📊" class="an1" alt="📊" aria-label="📊" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4ca/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Retrieve refund details  </div><div dir="auto">-<span> </span><img data-emoji="📡" class="an1" alt="📡" aria-label="📡" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e1/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Track refund processing status  </div><div dir="auto"><br></div><div dir="auto">Use cases:  </div><div dir="auto"><img data-emoji="🛒" class="an1" alt="🛒" aria-label="🛒" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f6d2/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>E-commerce •<span> </span><img data-emoji="💼" class="an1" alt="💼" aria-label="💼" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4bc/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Payment platforms •<span> </span><img data-emoji="🔄" class="an1" alt="🔄" aria-label="🔄" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f504/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Subscription services  </div><div dir="auto"><br></div><div dir="auto"><img data-emoji="✨" class="an1" alt="✨" aria-label="✨" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/2728/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Built on RESTful principles with JSON request/response bodies.  </div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="✨" class="an1" alt="✨" aria-label="✨" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/2728/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Key Features</div><div dir="auto">-<span> </span><img data-emoji="🔄" class="an1" alt="🔄" aria-label="🔄" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f504/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Create refunds for completed payments  </div><div dir="auto">-<span> </span><img data-emoji="📊" class="an1" alt="📊" aria-label="📊" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4ca/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Retrieve refund status  </div><div dir="auto">-<span> </span><img data-emoji="📋" class="an1" alt="📋" aria-label="📋" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4cb/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>List refund transactions  </div><div dir="auto">-<span> </span><img data-emoji="📡" class="an1" alt="📡" aria-label="📡" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e1/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Webhook notifications  </div><div dir="auto">-<span> </span><img data-emoji="🧩" class="an1" alt="🧩" aria-label="🧩" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f9e9/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>SDK integrations  </div><div dir="auto">-<span> </span><img data-emoji="⚖️" class="an1" alt="⚖️" aria-label="⚖️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/2696_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Rate limiting &amp; pagination support  </div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🏗️" class="an1" alt="🏗️" aria-label="🏗️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f3d7_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Architecture Overview</div><div dir="auto"><br></div><div dir="auto">`text</div><div dir="auto">+-------------------+</div><div dir="auto">| Client App |</div><div dir="auto">| (Web / Mobile) |</div><div dir="auto">+---------+---------+</div><div dir="auto">          |</div><div dir="auto">          | API Request</div><div dir="auto">          |</div><div dir="auto">+---------v---------+</div><div dir="auto">| API Gateway |</div><div dir="auto">| Authentication |</div><div dir="auto">| Rate Limiting |</div><div dir="auto">+---------+---------+</div><div dir="auto">          |</div><div dir="auto">          |</div><div dir="auto">+---------v---------+</div><div dir="auto">| Refund Service |</div><div dir="auto">| Business Logic |</div><div dir="auto">| Validation |</div><div dir="auto">+---------+---------+</div><div dir="auto">          |</div><div dir="auto">          |</div><div dir="auto">+---------v---------+</div><div dir="auto">| Payment Database |</div><div dir="auto">| Transaction Data |</div><div dir="auto">+---------+---------+</div><div dir="auto">          |</div><div dir="auto">          |</div><div dir="auto">+---------v---------+</div><div dir="auto">| Webhook Service |</div><div dir="auto">| Event Notification|</div><div dir="auto">+---------+---------+</div><div dir="auto">          |</div><div dir="auto">          |</div><div dir="auto">+---------v---------+</div><div dir="auto">| Merchant System |</div><div dir="auto">| Refund Updates |</div><div dir="auto">+-------------------+</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🔑" class="an1" alt="🔑" aria-label="🔑" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f511/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Authentication Guide</div><div dir="auto">Uses Bearer Token Authentication.  </div><div dir="auto">Include your API key in the request header:  </div><div dir="auto"><br></div><div dir="auto">`</div><div dir="auto">Authorization: Bearer YOURAPIKEY</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🚀" class="an1" alt="🚀" aria-label="🚀" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f680/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Getting Started</div><div dir="auto"><br></div><div dir="auto">Step 1 — Identify Payment</div><div dir="auto">Refunds must reference an existing payment.  </div><div dir="auto">Example payment ID:  </div><div dir="auto">`</div><div dir="auto">pay_987654</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Step 2 — Send Refund Request</div><div dir="auto">Endpoint:  </div><div dir="auto">`</div><div dir="auto">POST /refunds</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Example Request:  </div><div dir="auto">`bash</div><div dir="auto">curl -X POST<span> </span><a href="https://api.mycompany.com/v1/refunds" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/refunds&amp;source=gmail&amp;ust=1773840015270000&amp;usg=AOvVaw2sx2WFUQ3qb0x_J2uCVfDh" style="color: rgb(17, 85, 204);">https://api.mycompany.com/v1/<wbr>refunds</a><span> </span>\</div><div dir="auto">-H "Authorization: Bearer YOURAPIKEY" \</div><div dir="auto">-H "Content-Type: application/json" \</div><div dir="auto">-d '{</div><div dir="auto"> "paymentid": "pay987654",</div><div dir="auto"> "amount": 1500,</div><div dir="auto"> "reason": "product_return"</div><div dir="auto">}'</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Example Response:  </div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto"> "refundid": "ref123456",</div><div dir="auto"> "paymentid": "pay987654",</div><div dir="auto"> "status": "processed",</div><div dir="auto"> "amount": 1500</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📖" class="an1" alt="📖" aria-label="📖" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4d6/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>API Reference</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🔄" class="an1" alt="🔄" aria-label="🔄" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f504/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Create Refund</div><div dir="auto">`</div><div dir="auto">POST /refunds</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📌" class="an1" alt="📌" aria-label="📌" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4cc/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Retrieve Refund</div><div dir="auto">`</div><div dir="auto">GET /refunds/{refund_id}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Example:  </div><div dir="auto">`bash</div><div dir="auto">curl -X GET<span> </span><a href="https://api.mycompany.com/v1/refunds/ref_123456" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/refunds/ref_123456&amp;source=gmail&amp;ust=1773840015270000&amp;usg=AOvVaw0_dD6hl404GvV72CmhTk8U" style="color: rgb(17, 85, 204);">https://api.mycompany.com/v1/<wbr>refunds/ref_123456</a><span> </span>\</div><div dir="auto">-H "Authorization: Bearer YOURAPIKEY"</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📋" class="an1" alt="📋" aria-label="📋" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4cb/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>List Refunds</div><div dir="auto">`</div><div dir="auto">GET /refunds</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">Supports pagination with limit and offset.  </div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="⚠️" class="an1" alt="⚠️" aria-label="⚠️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/26a0_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Error Handling</div><div dir="auto"><br></div><div dir="auto">| Code | Meaning |</div><div dir="auto">|------|---------|</div><div dir="auto">|<span> </span><img data-emoji="✅" class="an1" alt="✅" aria-label="✅" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/2705/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>200 | Successful request |</div><div dir="auto">|<span> </span><img data-emoji="🆕" class="an1" alt="🆕" aria-label="🆕" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f195/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>201 | Resource created |</div><div dir="auto">|<span> </span><img data-emoji="❌" class="an1" alt="❌" aria-label="❌" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/274c/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>400 | Invalid request |</div><div dir="auto">|<span> </span><img data-emoji="🔒" class="an1" alt="🔒" aria-label="🔒" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f512/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>401 | Unauthorized |</div><div dir="auto">|<span> </span><img data-emoji="🔍" class="an1" alt="🔍" aria-label="🔍" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f50d/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>404 | Resource not found |</div><div dir="auto">|<span> </span><img data-emoji="💥" class="an1" alt="💥" aria-label="💥" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4a5/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>500 | Internal server error |</div><div dir="auto"><br></div><div dir="auto">Example Error Response:  </div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto"> "error": {</div><div dir="auto">  "code": "refundnotallowed",</div><div dir="auto">  "message": "Refund exceeds payment amount"</div><div dir="auto"> }</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📡" class="an1" alt="📡" aria-label="📡" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e1/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Webhooks Guide</div><div dir="auto"><br></div><div dir="auto">Supported events:  </div><div dir="auto">- refund.created  </div><div dir="auto">- refund.processed  </div><div dir="auto">- refund.failed  </div><div dir="auto"><br></div><div dir="auto">Example Payload:  </div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto"> "event": "refund.processed",</div><div dir="auto"> "data": {</div><div dir="auto">  "refundid": "ref123456",</div><div dir="auto">  "paymentid": "pay987654",</div><div dir="auto">  "amount": 1500</div><div dir="auto"> }</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📊" class="an1" alt="📊" aria-label="📊" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4ca/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Rate Limits</div><div dir="auto"><br></div><div dir="auto">-<span> </span><img data-emoji="⏱️" class="an1" alt="⏱️" aria-label="⏱️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/23f1_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>100 requests per minute  </div><div dir="auto">-<span> </span><img data-emoji="📈" class="an1" alt="📈" aria-label="📈" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4c8/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>5000 requests per hour  </div><div dir="auto"><br></div><div dir="auto">Exceeded limits return:  </div><div dir="auto">`</div><div dir="auto">429 Too Many Requests</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="💻" class="an1" alt="💻" aria-label="💻" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4bb/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>SDK Examples</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🐍" class="an1" alt="🐍" aria-label="🐍" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f40d/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Python</div><div dir="auto">`python</div><div dir="auto">import requests</div><div dir="auto"><br></div><div dir="auto">url="<a href="https://api.mycompany.com/v1/refunds" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/refunds&amp;source=gmail&amp;ust=1773840015270000&amp;usg=AOvVaw2sx2WFUQ3qb0x_J2uCVfDh" style="color: rgb(17, 85, 204);">https://api.mycompany.<wbr>com/v1/refunds</a>"</div><div dir="auto">headers={</div><div dir="auto"> "Authorization":"Bearer YOURAPIKEY",</div><div dir="auto"> "Content-Type":"application/<wbr>json"</div><div dir="auto">}</div><div dir="auto">data={</div><div dir="auto"> "paymentid":"pay987654",</div><div dir="auto"> "amount":1500,</div><div dir="auto"> "reason":"product_return"</div><div dir="auto">}</div><div dir="auto">response=<a href="http://requests.post/" target="_blank" data-saferedirecturl="https://www.google.com/url?q=http://requests.post&amp;source=gmail&amp;ust=1773840015270000&amp;usg=AOvVaw1cjnyVeZsrFw60XH3KXpS7" style="color: rgb(17, 85, 204);">requests.post</a>(url,<wbr>json=data,headers=headers)</div><div dir="auto">print(response.json())</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="⚡" class="an1" alt="⚡" aria-label="⚡" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/26a1/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>JavaScript</div><div dir="auto">`javascript</div><div dir="auto">const axios=require("axios")</div><div dir="auto"><br></div><div dir="auto"><a href="http://axios.post/" target="_blank" data-saferedirecturl="https://www.google.com/url?q=http://axios.post&amp;source=gmail&amp;ust=1773840015270000&amp;usg=AOvVaw1DpN6SFL3dydZFW3sZwI6l" style="color: rgb(17, 85, 204);">axios.post</a>(</div><div dir="auto"> "<a href="https://api.mycompany.com/v1/refunds" target="_blank" data-saferedirecturl="https://www.google.com/url?q=https://api.mycompany.com/v1/refunds&amp;source=gmail&amp;ust=1773840015270000&amp;usg=AOvVaw2sx2WFUQ3qb0x_J2uCVfDh" style="color: rgb(17, 85, 204);">https://api.mycompany.com/<wbr>v1/refunds</a>",</div><div dir="auto"> {</div><div dir="auto">   paymentid:"pay987654",</div><div dir="auto">   amount:1500,</div><div dir="auto">   reason:"product_return"</div><div dir="auto"> },</div><div dir="auto"> {</div><div dir="auto">   headers:{Authorization:"<wbr>Bearer YOURAPIKEY"}</div><div dir="auto"> }</div><div dir="auto">).then(res=&gt;console.log(res.<wbr>data))</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🛠️" class="an1" alt="🛠️" aria-label="🛠️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f6e0_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Troubleshooting</div><div dir="auto"><br></div><div dir="auto">- 401 Unauthorized → Verify API key &amp; header format  </div><div dir="auto">- refundnotallowed → Ensure refund ≤ payment amount  </div><div dir="auto">- Webhook not received → Check URL, firewall, server logs  </div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📝" class="an1" alt="📝" aria-label="📝" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4dd/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Changelog</div><div dir="auto"><br></div><div dir="auto">- v1.2 (2026-03-15) → Added webhook support  </div><div dir="auto">- v1.1 (2026-02-10) → Added partial refunds  </div><div dir="auto">- v1.0 (2026-01-01) → Initial release  </div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="📢" class="an1" alt="📢" aria-label="📢" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e2/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Release Notes (v1.2)</div><div dir="auto"><br></div><div dir="auto">-<span> </span><img data-emoji="📡" class="an1" alt="📡" aria-label="📡" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e1/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Webhook notifications for refund events  </div><div dir="auto">-<span> </span><img data-emoji="⚡" class="an1" alt="⚡" aria-label="⚡" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/26a1/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Improved API performance  </div><div dir="auto">-<span> </span><img data-emoji="🛡️" class="an1" alt="🛡️" aria-label="🛡️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f6e1_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Enhanced error messages  </div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🔄" class="an1" alt="🔄" aria-label="🔄" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f504/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Migration Guide</div><div dir="auto"><br></div><div dir="auto">From v1.0 → v1.1  </div><div dir="auto">- Added partial refund support  </div><div dir="auto">- Updated refund response format  </div><div dir="auto"><br></div><div dir="auto">Old:  </div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto"> "refundid": "ref123456",</div><div dir="auto"> "status": "processed"</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">New:  </div><div dir="auto">`json</div><div dir="auto">{</div><div dir="auto"> "refundid": "ref123456",</div><div dir="auto"> "paymentid": "pay987654",</div><div dir="auto"> "status": "processed",</div><div dir="auto"> "amount": 1500</div><div dir="auto">}</div><div dir="auto">`</div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="✅" class="an1" alt="✅" aria-label="✅" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/2705/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Best Practices</div><div dir="auto"><br></div><div dir="auto">-<span> </span><img data-emoji="✔️" class="an1" alt="✔️" aria-label="✔️" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/2714_fe0f/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Validate payment before issuing refunds  </div><div dir="auto">-<span> </span><img data-emoji="🔁" class="an1" alt="🔁" aria-label="🔁" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f501/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Implement retry logic for API calls  </div><div dir="auto">-<span> </span><img data-emoji="📝" class="an1" alt="📝" aria-label="📝" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4dd/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Log refund events for auditing  </div><div dir="auto">-<span> </span><img data-emoji="📡" class="an1" alt="📡" aria-label="📡" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e1/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Monitor webhook notifications  </div><div dir="auto"><br></div><div dir="auto">---</div><div dir="auto"><br></div><div dir="auto"><img data-emoji="🔮" class="an1" alt="🔮" aria-label="🔮" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f52e/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Next Steps</div><div dir="auto"><br></div><div dir="auto">Extend refund workflows with:  </div><div dir="auto">-<span> </span><img data-emoji="📦" class="an1" alt="📦" aria-label="📦" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e6/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Bulk refunds  </div><div dir="auto">-<span> </span><img data-emoji="🤖" class="an1" alt="🤖" aria-label="🤖" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f916/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Automated refund workflows  </div><div dir="auto">-<span> </span><img data-emoji="📊" class="an1" alt="📊" aria-label="📊" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4ca/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Refund analytics dashboards  </div><div dir="auto">-<span> </span><img data-emoji="📢" class="an1" alt="📢" aria-label="📢" draggable="false" src="https://fonts.gstatic.com/s/e/notoemoji/17.0/1f4e2/72.png" loading="lazy" style="height: 1.2em; width: 1.2em; vertical-align: middle;"><span> </span>Customer notification systems  </div><div dir="auto"><br></div><div dir="auto">---</div></div></div></div></div></div><!--EndFragment-->
</body>
</html>Anwesha Paul <apaul0102@gmail.com>
6:47 PM (2 minutes ago)
to me

---

💳 Refund API Documentation

---

📘 Overview
The Refund API enables developers to:  
- 🔄 Initiate refunds for completed payments  
- 📊 Retrieve refund details  
- 📡 Track refund processing status  

Use cases:  
🛒 E-commerce • 💼 Payment platforms • 🔄 Subscription services  

✨ Built on RESTful principles with JSON request/response bodies.  

---

✨ Key Features
- 🔄 Create refunds for completed payments  
- 📊 Retrieve refund status  
- 📋 List refund transactions  
- 📡 Webhook notifications  
- 🧩 SDK integrations  
- ⚖️ Rate limiting & pagination support  

---

🏗️ Architecture Overview

`text
+-------------------+
| Client App |
| (Web / Mobile) |
+---------+---------+
          |
          | API Request
          |
+---------v---------+
| API Gateway |
| Authentication |
| Rate Limiting |
+---------+---------+
          |
          |
+---------v---------+
| Refund Service |
| Business Logic |
| Validation |
+---------+---------+
          |
          |
+---------v---------+
| Payment Database |
| Transaction Data |
+---------+---------+
          |
          |
+---------v---------+
| Webhook Service |
| Event Notification|
+---------+---------+
          |
          |
+---------v---------+
| Merchant System |
| Refund Updates |
+-------------------+
`

---

🔑 Authentication Guide
Uses Bearer Token Authentication.  
Include your API key in the request header:  

`
Authorization: Bearer YOURAPIKEY
`

---

🚀 Getting Started

Step 1 — Identify Payment
Refunds must reference an existing payment.  
Example payment ID:  
`
pay_987654
`

Step 2 — Send Refund Request
Endpoint:  
`
POST /refunds
`

Example Request:  
`bash
curl -X POST https://api.mycompany.com/v1/refunds \
-H "Authorization: Bearer YOURAPIKEY" \
-H "Content-Type: application/json" \
-d '{
 "paymentid": "pay987654",
 "amount": 1500,
 "reason": "product_return"
}'
`

Example Response:  
`json
{
 "refundid": "ref123456",
 "paymentid": "pay987654",
 "status": "processed",
 "amount": 1500
}
`

---

📖 API Reference

🔄 Create Refund
`
POST /refunds
`

📌 Retrieve Refund
`
GET /refunds/{refund_id}
`

Example:  
`bash
curl -X GET https://api.mycompany.com/v1/refunds/ref_123456 \
-H "Authorization: Bearer YOURAPIKEY"
`

📋 List Refunds
`
GET /refunds
`

Supports pagination with limit and offset.  

---

⚠️ Error Handling

| Code | Meaning |
|------|---------|
| ✅ 200 | Successful request |
| 🆕 201 | Resource created |
| ❌ 400 | Invalid request |
| 🔒 401 | Unauthorized |
| 🔍 404 | Resource not found |
| 💥 500 | Internal server error |

Example Error Response:  
`json
{
 "error": {
  "code": "refundnotallowed",
  "message": "Refund exceeds payment amount"
 }
}
`

---

📡 Webhooks Guide

Supported events:  
- refund.created  
- refund.processed  
- refund.failed  

Example Payload:  
`json
{
 "event": "refund.processed",
 "data": {
  "refundid": "ref123456",
  "paymentid": "pay987654",
  "amount": 1500
 }
}
`

---

📊 Rate Limits

- ⏱️ 100 requests per minute  
- 📈 5000 requests per hour  

Exceeded limits return:  
`
429 Too Many Requests
`

---

💻 SDK Examples

🐍 Python
`python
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
`

⚡ JavaScript
`javascript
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
`

---

🛠️ Troubleshooting

- 401 Unauthorized → Verify API key & header format  
- refundnotallowed → Ensure refund ≤ payment amount  
- Webhook not received → Check URL, firewall, server logs  

---

📝 Changelog

- v1.2 (2026-03-15) → Added webhook support  
- v1.1 (2026-02-10) → Added partial refunds  
- v1.0 (2026-01-01) → Initial release  

---

📢 Release Notes (v1.2)

- 📡 Webhook notifications for refund events  
- ⚡ Improved API performance  
- 🛡️ Enhanced error messages  

---

🔄 Migration Guide

From v1.0 → v1.1  
- Added partial refund support  
- Updated refund response format  

Old:  
`json
{
 "refundid": "ref123456",
 "status": "processed"
}
`

New:  
`json
{
 "refundid": "ref123456",
 "paymentid": "pay987654",
 "status": "processed",
 "amount": 1500
}
`

---

✅ Best Practices

- ✔️ Validate payment before issuing refunds  
- 🔁 Implement retry logic for API calls  
- 📝 Log refund events for auditing  
- 📡 Monitor webhook notifications  

---

🔮 Next Steps

Extend refund workflows with:  
- 📦 Bulk refunds  
- 🤖 Automated refund workflows  
- 📊 Refund analytics dashboards  
- 📢 Customer notification systems  

---