# PDF Question Answering Tool

A RAG (Retrieval Augmented Generation) system that lets you ask questions 
about any PDF document and get accurate answers based only on its content.

## How it works
- Extracts text from PDF using pypdf
- Chunks the text and converts chunks into embeddings using sentence-transformers
- Stores embeddings in ChromaDB
- On each question, retrieves the most relevant chunks and sends them to 
  Llama 3.3 70B (via Groq) to generate an answer

## Stack
Python, pypdf, sentence-transformers, ChromaDB, Groq API
