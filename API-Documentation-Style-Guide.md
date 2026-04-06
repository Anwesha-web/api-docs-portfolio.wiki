# 📘 API Documentation Style Guide

## 🎯 Purpose
This style guide ensures consistency, clarity, and readability across all API documentation.

---

## 🗣 Voice and Tone
- Use second person ("you")
- Keep tone clear, concise, and professional
- Avoid unnecessary jargon

**Examples:**
- ✅ You can use this endpoint to create a user  
- ❌ This endpoint facilitates user creation functionality  

---

## ✍️ Writing Rules
- Use active voice  
- Use present tense  
- Keep sentences short (15–20 words max)

**Examples:**
- ✅ The API returns a JSON response  
- ❌ A JSON response is returned by the API  

---

## 📚 Terminology

| Preferred Term | Avoid        |
|----------------|-------------|
| Endpoint       | API URL     |
| Request body   | Input data  |
| Response       | Output      |
| Resource       | Object      |

---

## 🔗 Endpoint Format

Use this structure:

GET /users/{id}  
POST /orders  

**Rules:**
- Use uppercase HTTP methods (GET, POST, PUT, DELETE)  
- Use plural resource names  

---

## 📥 Request Format
- Use JSON  
- Use snake_case for keys  

Example:
{
  "user_id": 101,
  "email": "user@example.com"
}

---

## 📤 Response Format

Example:
{
  "status": "success",
  "data": {
    "user_id": 101
  }
}

---

## ⚠️ Error Format

Example:
{
  "error": "Invalid request",
  "status_code": 400
}

---

## 📊 Parameters Table

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id   | int  | Yes      | User ID     |

---

## 🧱 Endpoint Structure

Each endpoint should include:
1. Description  
2. HTTP Request  
3. Parameters  
4. Request Example  
5. Response Example  
6. Error Codes  

---

## 🧩 Code Examples
- Always include curl examples when possible  
- Provide realistic values  

Example:
curl -X GET "https://api.example.com/users/101"

---

## 🧾 Headings Structure

# API Title  
## Endpoint Name  
### Description  
### Request  
### Response  

---

## ✅ Consistency Rules
- Follow the same structure across all endpoints  
- Use consistent naming conventions  
- Do not mix formats (snake_case vs camelCase)  
- Keep formatting uniform across documentation  

---

## 🚀 Usage in Projects

Place this file in your repository:

/docs/STYLE_GUIDE.md

Use this guide when:
- Writing new API documentation  
- Reviewing documentation  
- Collaborating with teams  

---

## 💬 Interview Tip

If asked about style guides, you can say:

"I follow standard documentation style guides and also create project-specific style guides to ensure consistency in tone, terminology, and API structure across all endpoints."