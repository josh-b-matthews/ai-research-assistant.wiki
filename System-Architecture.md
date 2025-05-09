# 🧰 System Architecture

This page provides an overview of the system design powering the AI Research Assistant. The architecture is designed for modularity, scalability, and clarity, using modern components for scraping, retrieval, and interaction.

---

## 🖼️ Architecture Diagram

Architecture diagram here

---

## 🔄 Component Overview

### 1. **User Interface (Streamlit)**
- Provides a simple web-based chat UI.
- Collects user queries and displays AI-generated responses.
- Routes user input into the LangChain pipeline.

### 2. **LangChain Orchestrator (via Groq)**
- Acts as the core reasoning engine.
- Handles prompt construction, context augmentation, and LLM interaction.
- Sends user queries and context to the LLM hosted via Groq API.

### 3. **Retriever + Vector Store (FAISS)**
- FAISS is used to build an efficient vector index of scraped paper metadata.
- Given a query, it retrieves the most relevant documents from the index.
- These documents are passed to LangChain to ground the LLM's answer.

### 4. **Scraper (PapersWithCode Crawler)**
- A Scrapy-based spider periodically scrapes data from [paperswithcode.com/sota](https://paperswithcode.com/sota).
- Extracts task names, paper titles, URLs, and performance metrics.
- Outputs data into structured JSON for indexing.

---

## 🔁 Query Lifecycle

1. **Input:** User enters a research question (e.g., "What is the best model for text classification?")
2. **Retrieval:** FAISS retrieves the most relevant paper/task entries.
3. **Augmentation:** LangChain incorporates the retrieved context into the prompt.
4. **Generation:** The Groq-hosted LLM produces a focused, concise answer.
5. **Output:** Streamlit displays the answer back to the user.

---

## 🧩 Integration Highlights

- **Groq API** enables fast and scalable LLM access without local GPU use.
- **LangChain** modularizes the pipeline and supports future plug-ins (e.g., citations, PDF reading).
- **Dockerized Deployment** ensures consistent environments across machines.
- **Multithreaded Startup** launches Apache, Scrapy, and the UI in parallel.

---

For implementation details, see the [Code Overview](./Code-Structure) and [Setup Guide](./Setup).
