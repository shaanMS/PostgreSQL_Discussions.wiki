# 🏠 Property Consulting AI

**An intelligent real-estate assistant powered by RAG + Groq LLM**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Groq](https://img.shields.io/badge/Groq-Fast%20LLM-informational?logo=lightning&logoColor=white)](https://groq.com/)
[![RAG](https://img.shields.io/badge/RAG-Retrieval%20Augmented%20Generation-orange)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/property-consulting-ai?style=social)](https://github.com/YOUR_USERNAME/property-consulting-ai)

A smart AI agent that helps users with property buying/selling/renting queries by retrieving relevant information from documents (PDFs, text files, scraped real-estate data) and generating accurate, context-aware answers using **Groq's ultra-fast LLM inference**.

### ✨ Key Features

- **Retrieval-Augmented Generation (RAG)**: No hallucinations — answers are grounded in your uploaded/ingested property documents, legal PDFs, locality reports, market data, etc.
- **Groq LLM Integration**: Blazing-fast responses (Llama3, Mixtral, Gemma etc. models via Groq API)
- **Multi-source Knowledge Base**: Supports PDFs, TXT, DOCX, web-scraped real-estate listings, CSV of property data
- **Conversational Memory**: Remembers chat history for follow-up questions (e.g., "Is this flat better than the previous one?")
- **Property-Specific Tools**: Locality score calculation, price prediction hints, legal checklist generation
- **Streamlit / Gradio UI** (optional): Simple web interface to chat with the AI
- **Modular & Extensible**: Easy to add new data sources, embeddings (OpenAI/HuggingFace/Groq), vector stores (Chroma, FAISS, Pinecone)

### 🚀 Quick Start

1. Clone the repo
   ```bash
   git clone https://github.com/YOUR_USERNAME/property-consulting-ai.git
   cd property-consulting-ai