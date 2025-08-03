# 🧠 Local RAG Pipeline: Chat with Your Documents

A fully local Retrieval-Augmented Generation (RAG) pipeline to enable chat-based interaction with your own documents—PDFs, articles, reports, support docs, and more.

This project builds a minimal and customizable RAG system that performs the following:

- 📄 Load and parse any PDF document.
- ✂️ Split the text into manageable chunks.
- 🔢 Generate vector embeddings for each chunk.
- 🔍 Store and retrieve embeddings using vector similarity.
- 🧾 Construct prompts using retrieved context.
- 🤖 Generate responses using a local LLM.

> **Works completely offline** after initial model downloads.

---

## 📁 Project Structure

```bash
rag-pipeline/
│
├── data/
│   └── your-document.pdf         # Source document
│
├── embeddings/
│   └── chunks_embeddings.pkl     # Saved vector representations
│
├── models/                       # Pre-downloaded models (optional)
│
├── src/
│   ├── pdf_loader.py             # PDF reading & text preprocessing
│   ├── splitter.py               # Sentence or paragraph chunking
│   ├── embedder.py               # Embedding generator using sentence-transformers
│   ├── retriever.py              # Vector search & retrieval
│   └── generator.py              # Prompt construction & LLM answer generation
│
└── app.py                        # Main entry point
