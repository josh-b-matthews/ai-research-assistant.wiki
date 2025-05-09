# 🧠 AI Research Assistant: RAG Chatbot for Academic Discovery

Welcome to the Wiki for the **AI Research Assistant**, a Retrieval-Augmented Generation (RAG) chatbot designed to help users explore cutting-edge machine learning research. This assistant uses content from [Papers with Code](https://paperswithcode.com/sota) to answer research questions, provide paper summaries, and guide academic exploration.

---

## 🔍 What is This Project?

The AI Research Assistant is an interactive chatbot powered by:
- **Retrieval-Augmented Generation (RAG):** Combines LLM capabilities with real-time access to curated research data.
- **Streamlit UI:** A clean, interactive web interface.
- **LangChain + Llama (via Groq):** Orchestrates question processing, retrieval, and response generation.
- **PapersWithCode Scraper + FAISS Vector Store:** Gathers and indexes state-of-the-art ML tasks and papers.

---

## 🚀 Core Features

- Ask research-related questions (e.g., *“What is the SOTA on semantic segmentation?”*)
- Retrieve papers with SOTA performance for various ML tasks
- Generate concise, helpful academic responses
- Maintain a lightweight and fast interface using containerized deployment

---

## 🧱 Project Structure

| Component         | Description                                      |
|------------------|--------------------------------------------------|
| `app.py`          | Main Streamlit application                      |
| `go-paper-spider.py` | Scrapy spider for collecting data from PapersWithCode |
| `vector_store/`   | FAISS index and embedding-related code          |
| `docs/`           | Setup instructions and usage guides             |
| `Dockerfile`      | Dockerized environment for reproducibility      |

---

## 🛠 Setup Instructions

Get started by visiting the [Setup Guide](./Setup) to install dependencies, build the Docker container, and launch the assistant locally.

---

## 📚 How It Works

Learn more about the system’s architecture and workflow in the [System Overview](./System-Architecture) section, including:
- How the scraper collects data
- How the FAISS index is built
- How LangChain connects the retriever and LLM
- Example conversation flows

---

## ✍️ Contributing

Want to improve the assistant? Great! Check out the [Contributing Guide](./Contributing) for instructions on:
- Suggesting new features
- Submitting pull requests
- Reporting bugs

---

## 📄 Related Resources

- [PapersWithCode - SOTA](https://paperswithcode.com/sota)
- [LangChain Documentation](https://docs.langchain.com/)
- [LLaMA/Groq Integration](https://groq.com/)
- [FAISS Library](https://github.com/facebookresearch/faiss)

---

## 👨‍👩‍👧‍👦 Maintainers

This project is maintained by Joshua Matthews, a student from **CSUSB** (California State University, San Bernardino). For questions, open an [Issue](../issues) or post in [Discussions](../discussions).
