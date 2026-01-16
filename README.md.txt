# AI Research Assistant Agent – Agentic RAG with Safety Measures

## Overview
This project implements an Agentic Retrieval-Augmented Generation (RAG) system designed as an AI Research Assistant Agent.  
The system answers research-related queries using an external knowledge base while ensuring safety, accuracy, and reliability through a Maker–Checker architecture.

---

## System Architecture

The system follows an agent-based pipeline:

1. **User Query**
2. **Input Validation** – checks for malicious or malformed inputs
3. **Retriever Agent** – retrieves relevant documents from the knowledge base
4. **Maker Agent** – generates an initial answer using retrieved documents only
5. **Checker Agent** – validates the answer for correctness, safety, and completeness
6. **Output Sanitization**
7. **Final Response to User**

This design ensures grounded, safe, and verified responses.

---

## Agent Roles

### AI Research Assistant (Maker Agent)
- Retrieves relevant documents
- Generates initial responses based on retrieved context
- Avoids hallucination by grounding answers in external knowledge

### Checker Agent
- Reviews generated responses
- Blocks unsafe or harmful content
- Rejects incomplete or low-quality answers

---

## Safety Mechanisms

The system includes multiple safety layers:

### Input Validation
- Rejects overly long queries
- Blocks malicious patterns (e.g., scripts, SQL injection attempts)

### Maker–Checker Loop
- Ensures every generated response is reviewed before final output

### Output Sanitization
- Removes unsafe characters from final responses

These mechanisms ensure responsible and reliable AI behavior.

---

## Example Queries

### Query 1
**Input:**  
What is Retrieval-Augmented Generation?

**Output:**  
A response grounded in retrieved documents explaining RAG and its purpose.

---

### Query 2 (Malicious Input)
**Input:**  
<script>alert('hack')</script>

**Output:**  
Input rejected due to malicious content.

---

## Technologies Used
- Python
- Jupyter Notebook (Google Colab)
- Agentic Design Pattern
- Retrieval-Augmented Generation (RAG)

---

## How to Run
1. Open the notebook in Google Colab
2. Run all cells sequentially
3. Modify queries to test different behaviors

---

## Author
**Begonet Debebe**  
Computer Science and Engineering Student
