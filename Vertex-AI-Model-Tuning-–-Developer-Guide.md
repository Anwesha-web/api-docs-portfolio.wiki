# 📘 Vertex AI Model Tuning – Developer Guide

## Overview
Model tuning in Vertex AI allows you to customize foundation models using your own dataset to improve performance for specific tasks such as text generation, classification, or summarization.

This guide explains how to fine-tune a text generation model using Vertex AI.

---

## When to Use Model Tuning
Use model tuning when:
- Default model responses are too generic  
- You need domain-specific outputs (finance, healthcare, support, etc.)  
- You want consistent tone, format, or structure  
- Prompt engineering alone is not sufficient  

---

## Prerequisites
- GCP project with billing enabled  
- Vertex AI API enabled  
- Training dataset (JSONL format)  
- IAM roles: Vertex AI Admin / User  

---

## 📂 Training Data Format

Prepare data in JSONL format:

```json
{"input_text": "What is DevOps?", "output_text": "DevOps is a practice that combines development and operations."}
{"input_text": "Explain CI/CD", "output_text": "CI/CD automates the process of building, testing, and deploying applications."}
```

---

## 🚀 Start Model Tuning

### Using gcloud CLI

```bash
gcloud ai models tune \
  --region=us-central1 \
  --base-model=text-bison \
  --training-data=gs://YOUR_BUCKET/training-data.jsonl \
  --display-name="custom-text-model"
```

---

## 🧪 Python Example

```python
from google.cloud import aiplatform

aiplatform.init(project="your-project-id", location="us-central1")

job = aiplatform.CustomJob.from_local_script(
    display_name="model-tuning-job",
    script_path="train.py",
    container_uri="gcr.io/cloud-aiplatform/training/tf-cpu.2-11",
)

job.run()
```

---

## ⚙️ Key Tuning Parameters

| Parameter        | Description                          |
|-----------------|--------------------------------------|
| learning_rate   | Controls how fast model learns       |
| batch_size      | Number of samples per iteration      |
| epochs          | Number of training cycles            |

---

## 📊 Evaluate Tuned Model

After training:
- Compare outputs with base model  
- Validate accuracy and relevance  
- Test with real-world prompts  

Example evaluation prompt:
```
Input: "Explain Kubernetes"
Expected: "Kubernetes is a container orchestration platform..."
```

---

## 🚀 Deploy Tuned Model

```bash
gcloud ai endpoints create --region=us-central1 --display-name="tuned-endpoint"

gcloud ai endpoints deploy-model ENDPOINT_ID \
  --model=MODEL_ID \
  --region=us-central1 \
  --machine-type=n1-standard-2
```

---

## 💡 Best Practices
- Use high-quality, clean training data  
- Avoid overfitting (don’t over-train)  
- Start with small datasets and iterate  
- Monitor model performance post-deployment  

---

## ⚠️ Limitations
- Tuning can increase cost  
- Requires experimentation  
- Not all models support fine-tuning  

---

## 🔗 Related Documentation
- Prompt Engineering Guide  
- Vertex AI API Reference  
- Model Evaluation Techniques