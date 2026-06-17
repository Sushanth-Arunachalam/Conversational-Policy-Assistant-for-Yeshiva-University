# Conversational-Policy-Assistant-for-Yeshiva-University

# Conversational Policy Assistant for Yeshiva University

An AI-powered chatbot assistant designed to help students and administrative staff query university policies using natural language. Built with Retrieval-Augmented Generation (RAG), this system integrates GPT-4, LangChain, FAISS vector search, and automation tools to make policy access seamless and conversational.

> Final Capstone Project for AIM5008: AI Independent Study  
> Developed at Katz School of Science and Health, Yeshiva University  
> Author: Sushanth Arunachalam  
> Jan 2026 – May 2026

---

## Motivation

While working as a Graduate Assistant with the Yeshiva University Admissions Team, I observed that staff frequently relied on large PDF documents and emails to find policy-related information. This was slow, manual, and inefficient.

To address this, I built an intelligent assistant that:
- Accepts plain-language questions
- Retrieves accurate, source-backed answers from official university documents
- Automates reminders and email follow-ups using Zapier or n8n

---

## Key Features

-  **RAG Architecture**: Combines GPT-4 with FAISS-powered vector retrieval from embedded university policy PDFs.
-  **Gradio Chat UI**: Easy-to-use interface for staff and students to interact with the assistant.
-  **Dynamic Document Updater**: Keeps knowledge base current with updated policies.
-  **Automation Tools**: Integrated with Zapier for sending emails, setting reminders, and collecting feedback.
-  **No Hallucinations**: Answers are grounded in real, indexed university documents with citations.

---

## Tech Stack

- **Python 3.12**
- **LangChain** · **OpenAI GPT-4** · **FAISS** · **Gradio**
- **PyMuPDF / PDFLoader** for document parsing
- **Zapier / n8n** for automation
- **Hugging Face Embeddings** (text-embedding-ada-002)

---

## Demo

You can interact with the assistant via Gradio:

 [Live Demo (when running)](https://your-gradio-link.gradio.live)

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/YU-Policy-Assistant.git
cd YU-Policy-Assistant

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the notebook
jupyter notebook YU_RAG_Assistant_Final.ipynb
