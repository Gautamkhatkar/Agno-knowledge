# Agno Basics – Agentic RAG Fundamentals 🧠📚

This repository is a **learning-focused implementation** to understand the **basics of Retrieval-Augmented Generation (RAG)** and **Agentic RAG** using **Agno**.

It is **not a production-ready project**, but a hands-on practice repository created to explore how Agno works with knowledge bases, vector search, and agent-driven retrieval.

---

## 📌 Purpose of This Repository

The main goal of this repository is to learn:

- How a **knowledge base** is created in Agno  
- How **traditional RAG** retrieves information from stored knowledge  
- How **Agentic RAG** allows an agent to autonomously search the knowledge base  
- How semantic chunking and embeddings work  
- How grounded responses help reduce hallucinations  

---

## 📄 Knowledge Source

- Research paper used: **“Attention Is All You Need”**
- The paper is used **only as a sample document** to understand:
  - PDF ingestion
  - Semantic chunking
  - Vector embedding
  - Similarity-based retrieval

---

## 🧩 What Is Implemented

- PDF loading and processing
- Semantic chunking of text
- Embedding generation using OpenAI
- Vector storage using LanceDB
- Knowledge base creation in Agno
- Agent configuration with:
  - Knowledge search enabled
  - Hallucination-avoidance instructions
  - Streaming responses

---

## 🛠️ Tech Stack

- **Python**
- **Agno**
- **OpenAI Chat & Embeddings**
- **LanceDB**
- **dotenv**
