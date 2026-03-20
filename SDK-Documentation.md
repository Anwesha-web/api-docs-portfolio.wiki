# Using the PayFlow SDK

The PayFlow SDK simplifies API integration by handling authentication, request formatting, and error handling automatically.  
Instead of manually constructing HTTP requests, developers can call simple functions provided by the SDK.

---

## Install the SDK

Install the SDK using your package manager.

### Node.js

```
npm install payflow-sdk
```

### Python

```
pip install payflow-sdk
```

---

## Initialize the Client

Before sending API requests, you must create a client instance.  
The client stores your API key and manages communication with the PayFlow API.

### JavaScript

```javascript
// Import the PayFlow SDK library so the application can use its functions
const Payflow = require("payflow-sdk");

// Create a new client instance that will communicate with the PayFlow API
// The API key is used to authenticate every request sent by this client
const client = new Payflow({
  apiKey: "your_api_token"
});
```

**Explanation**

- `require("payflow-sdk")` loads the PayFlow SDK library into the application.
- `Payflow` represents the SDK library that provides API interaction methods.
- `new Payflow()` creates a client object that will send requests to the PayFlow API.
- The `apiKey` authenticates all requests made by the client.

---

### Python

```python
# Import the PayFlow SDK package
from payflow import Payflow

# Create a client object that will send authenticated requests to the API
client = Payflow(api_key="your_api_token")
```

**Explanation**

- `from payflow import Payflow` loads the PayFlow SDK module.
- `Payflow(api_key="...")` creates a client configured with your API key.
- This client object is used to interact with the PayFlow API.

---

## Create a Payment

After initializing the client, you can call SDK methods to perform API operations.

Use the `payments.create()` method to create a new payment transaction for a user.

### JavaScript

```javascript
// Create a new payment for user 101
const payment = await client.payments.create({
  userId: 101,
  amount: 5000,
  currency: "INR",
  paymentMethod: "UPI",
  description: "Subscription renewal"
});

// Print the payment response returned by the API
console.log(payment);
```

**Explanation**

- `client.payments.create()` sends a request to the API to create a payment.
- The object inside the function contains payment details such as amount and currency.
- The API processes the request and returns the payment information.

---

### Python

```python
# Create a payment for user 101
payment = client.payments.create(
    user_id=101,
    amount=5000,
    currency="INR",
    payment_method="UPI",
    description="Subscription renewal"
)

# Display the payment response returned by the API
print(payment)
```

**Explanation**

- `client.payments.create()` calls the API to create a payment transaction.
- The parameters define payment details such as user ID, amount, and payment method.
- The API returns the created payment object.

---

## Example Response

If the request is successful, the API returns a payment object containing transaction details.

```json
{
  "paymentId": "pay_789456123",
  "userId": 101,
  "amount": 5000,
  "currency": "INR",
  "status": "PROCESSING",
  "createdAt": "2026-03-03T12:10:00Z"
}
```