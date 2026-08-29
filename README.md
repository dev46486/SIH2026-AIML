# SIH2026-AIML

AI/ML services developed for the **SIH2026 Document Intelligence and RAG System**.

This module provides backend AI services for analyzing documents, comparing document information with application data, and answering questions using Retrieval-Augmented Generation (RAG).

---

## 🚀 Features

### 1. PDF Document Analysis
Extracts useful information from uploaded PDF documents, including:

- Number of pages
- Character count
- Document type
- Important fields
- Extracted text

### 2. Document Comparison
Compares information provided by an application with information extracted from a PDF document.

The system checks fields such as:

- Company name
- Approval
- Issue date
- Expiry date

Each field is classified as:

- `MATCH`
- `MISMATCH`

The system also provides an overall verification status.

### 3. RAG-based Question Answering
The system uses Retrieval-Augmented Generation to answer questions based on the available documents.

The RAG pipeline:

1. Receives a user question
2. Converts the question into an embedding
3. Finds relevant documents
4. Calculates similarity between the question and documents
5. Retrieves relevant information
6. Uses an LLM to generate a grounded answer
7. Returns the answer along with its sources

---

## 🧠 AI/ML Technologies

- **Python** – Main programming language
- **FastAPI** – Backend API framework
- **Ollama** – Local LLM and embedding model interface
- **Llama 3.1** – Language model used for generating answers
- **Nomic Embed Text** – Embedding model used for document/question embeddings
- **RAG (Retrieval-Augmented Generation)** – Document-based question answering
- **Cosine Similarity** – Used to measure similarity between embeddings
- **JSON** – Used for storing vector data and structured information

---

## 📂 Project Structure

```text
SIH2026-AIML/
│
├── ai_services/
│   ├── main.py
│   ├── main_backup.py
│   └── requirements.txt
│
├── rag/
│   ├── chatbot.py
│   ├── document_compare.py
│   ├── documents_ai.py
│   ├── documents_ai_backup.py
│   ├── ingest.py
│   ├── vectors.json
│   │
│   └── documents/
│       ├── approval_test.pdf
│       ├── sih_test.pdf
│       ├── machine_learning.txt
│       ├── deep_learning.txt
│       └── sample.txt
│
└── .gitignore
