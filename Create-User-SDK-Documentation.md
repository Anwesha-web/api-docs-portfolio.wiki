# Using the User SDK

The User SDK allows applications to interact with the User API without manually constructing HTTP requests.  
Instead of sending raw HTTP calls, developers can use simple functions provided by the SDK to create and manage users.

---

## Install the SDK

Install the SDK using a package manager.

### Node.js

```
npm install user-sdk
```

### Python

```
pip install user-sdk
```

---

# Initialize the Client

Before sending API requests, the application must initialize a client.  
The client stores your API key and handles communication with the User API.

---

## JavaScript Example

```javascript
// Import the User SDK library into the application
const UserSDK = require("user-sdk");

// Create a client instance that will communicate with the API
// The API key authenticates all requests made by this client
const client = new UserSDK({
  apiKey: "your_api_token"
});
```

### Explanation

**Import the SDK**

```
const UserSDK = require("user-sdk");
```

- `require("user-sdk")` loads the SDK library into the application.
- This makes the SDK's functions available to the program.

**Create a client**

```
const client = new UserSDK({
  apiKey: "your_api_token"
});
```

- `new UserSDK()` creates a client object.
- The client manages API communication.
- The API key identifies and authenticates the application.

Simple meaning:

> Create a client that connects to the API using your API key.

---

# Create a User

After the client is initialized, you can use SDK methods to interact with the API.

The `users.create()` method creates a new user in the system.

---

## JavaScript Example

```javascript
// Send a request to create a new user
const user = await client.users.create({
  name: "Anwesha Paul",
  email: "anwesha@email.com"
});

// Display the user object returned by the API
console.log(user);
```

### Explanation

**Create user request**

```
client.users.create(...)
```

- Calls the SDK method to create a new user.
- The SDK internally sends a request to the API endpoint:

```
POST /users
```

**Request parameters**

```
{
  name: "Anwesha Paul",
  email: "anwesha@email.com"
}
```

| Field | Description |
|------|-------------|
| name | Full name of the user |
| email | Email address of the user |

These values are sent to the API as the request body.

**Display response**

```
console.log(user);
```

- Prints the response returned by the API.

---

# Python Example

```python
# Create a user using the SDK
user = client.users.create(
    name="Anwesha Paul",
    email="anwesha@email.com"
)

# Display the user returned by the API
print(user)
```

### Explanation

**Create user request**

```
client.users.create(...)
```

- Calls the SDK function to create a new user.
- The SDK internally sends the following request to the API:

```
POST /users
```

**Request parameters**

| Field | Description |
|------|-------------|
| name | Full name of the user |
| email | Email address of the user |

**Display response**

```
print(user)
```

- Prints the user object returned by the API.

---

# Example Response

If the request is successful, the API returns the created user.

```json
{
  "id": 101,
  "name": "Anwesha Paul",
  "email": "anwesha@email.com"
}
```

This response contains the unique ID assigned to the user along with the user details.