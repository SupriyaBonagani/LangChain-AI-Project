AI Chatbot using LangChain & RAG

An intelligent document-based chatbot built using LangChain and Large Language Models (LLMs).
The system uses Retrieval Augmented Generation (RAG) to provide accurate, context-aware responses.

Key Features

Document-based Question Answering

Retrieval Augmented Generation (RAG) pipeline

Semantic search using vector embeddings

FAISS vector database integration

LangChain + OpenAI/HuggingFace models

Tech Stack

Python • LangChain • OpenAI • FAISS • HuggingFace

How it Works

Documents are split into smaller chunks.

Text is converted into embeddings.

Embeddings stored in FAISS vector database.

User query retrieves relevant context.

LLM generates accurate response.

Run the Project
pip install -r requirements.txt
python app.py
