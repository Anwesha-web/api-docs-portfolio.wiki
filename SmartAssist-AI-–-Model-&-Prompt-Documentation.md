# SmartAssist AI Chatbot  
**Model & Prompt Documentation (GenAI System Design)**

---

## 🔹 Overview

**SmartAssist AI** is a GenAI-powered chatbot built on **Google Vertex AI (Gemini models)**. It combines **Large Language Models (LLMs)** with **Retrieval-Augmented Generation (RAG)** to deliver accurate, context-aware, and enterprise-ready responses.

This document outlines:
- Model configuration  
- Prompt design strategy  
- Prompt best practices  
- API interaction patterns  

---

## 🔹 Model Configuration

SmartAssist AI uses a controlled LLM setup to ensure **accuracy, consistency, and low hallucination**.

### Model Details
- **Model**: Gemini 1.5 Pro (Vertex AI)  
- **Temperature**: 0.3 (low randomness)  
- **Max Tokens**: 1024  
- **Top-K**: 40  
- **Top-P**: 0.8  

### Why This Configuration
- Low temperature ensures predictable responses  
- Token limits control cost and latency  
- Sampling parameters balance creativity and accuracy  

---

## 🔹 Prompt Design Strategy

SmartAssist AI follows a **structured prompt engineering approach** to maintain consistency and reliability.

### Core Techniques
- Instruction-based prompting  
- Context injection using RAG  
- Role-based system prompts  
- Output formatting constraints  
- Guardrails for safety and accuracy  

### Prompt Structure

```
System Role
Instructions
Context (RAG)
User Query
Output Format
```

---

## 🔹 Prompt Templates

### System Prompt

```
You are SmartAssist AI, an enterprise chatbot.

Rules:
- Answer only using provided context
- If unsure, say "I don't have enough information"
- Be concise and professional
- Do not hallucinate
```

---

### Dynamic Prompt (RAG-Based)

```
System:
You are SmartAssist AI.

Context:
{retrieved_documents}

User Question:
{user_query}

Instructions:
- Use only the context above
- Keep response concise

Answer:
```

---

## 🔹 Prompt Design Guidance

To ensure high-quality responses, prompts should follow structured patterns.

### Best Practices for Prompts

- **Be specific**  
  Example: "Explain refund policy in 2 lines"

- **Provide context**