# Beginner-Friendly HR RAG Chatbot with Amazon Bedrock

## Overview

This project demonstrates a beginner-friendly Retrieval-Augmented Generation (RAG) chatbot workflow built on AWS using Amazon Bedrock.

The architecture uses:

- Amazon S3
- Amazon Bedrock
- Bedrock Knowledge Bases
- embeddings
- vector search

The project is based on a realistic HR business scenario where employees can ask questions about internal company policies and documents.

---

## Real-World Business Scenario

Northstar Health Services is a fictional healthcare staffing company with over 2,000 employees.

The HR department receives repetitive questions such as:

- How many PTO days do I receive?
- What is the remote work policy?
- Where can I find onboarding documents?
- How do I update my healthcare benefits?

To reduce operational overhead, the company builds a Retrieval-Augmented Generation (RAG) chatbot using AWS managed AI services.

---

## AWS Services Used

### Amazon S3

Stores company documents such as:

- employee handbooks
- PDFs
- onboarding documents
- HR policies
- FAQ files

### Amazon Bedrock

Provides access to foundation models without managing infrastructure.

### Bedrock Knowledge Bases

Simplifies retrieval workflows by automatically handling:

- document chunking
- embeddings
- semantic search indexing

---

## Beginner-Friendly RAG Workflow

```text
Company Documents
        ↓
Amazon S3
        ↓
Bedrock Knowledge Base
        ↓
Embeddings + Vector Search
        ↓
Foundation Model (LLM)
        ↓
Generated Response
```

---

## Why RAG Matters

RAG architectures help businesses:

- reduce hallucinations
- improve answer accuracy
- avoid expensive model retraining
- retrieve company-specific information
- scale AI systems more efficiently

---

## Future Improvements

Future architecture improvements could include:

- AWS Lambda
- Amazon API Gateway
- Amazon OpenSearch Service
- Amazon Cognito
- monitoring with CloudWatch

---

## DEV Article

Full article:  
https://dev.to/brittany_37606c0775530a57/-how-to-build-a-beginner-friendly-hr-rag-chatbot-with-amazon-bedrock-3m1c
