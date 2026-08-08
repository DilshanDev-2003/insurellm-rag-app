# 🏢 Insurellm Expert Assistant

A production-grade **Retrieval-Augmented Generation (RAG)** chatbot that answers questions about a fictional insurance company, *Insurellm*, using its internal knowledge base (employee docs, contracts, products, etc)(Generated using synthetic dataset generator).

Built as a hands-on exploration of advanced RAG techniques — going beyond naive "embed and retrieve" into a pipeline with LLM-based chunking, dual retrieval, query rewriting, and LLM reranking.

---

## ✨ Features

- **LLM-based semantic chunking** — instead of fixed-size text splitting, an LLM reads each document and creates meaningful, overlapping chunks with a headline + summary + original text for each chunk.
- **Local embeddings** — uses `sentence-transformers` (`all-MiniLM-L6-v2`) to embed chunks, so embedding is free and runs entirely on your machine.
- **ChromaDB vector store** — persistent local vector database for fast similarity search.
- **Query rewriting** — the user's raw question is rewritten by an LLM into a best search query before accessing the vector store.
- **Dual retrieval** — retrieves using *both* the original question and the rewritten query, then merges the results for better recall from the LLM.
- **LLM reranking** — a second LLM pass re-orders retrieved chunks by true relevance to the question before they're sent to the final answer-generation step.
- **Gemini via OpenAI-compatible endpoint** — all LLM calls go through Google's Gemini models, called using the standard OpenAI SDK interface.
- **Gradio chat UI** — a simple two-panel interface: conversation on the left, retrieved context shown live on the right (great for debugging retrieval quality).

---

## 🏗️ Architecture

```
knowledge-base/ (markdown docs)
        │
        ▼
   ingest.py  ──►  LLM splits each doc into overlapping chunks
        │             (headline + summary + original text)
        ▼
   sentence-transformers embeds each chunk
        │
        ▼
   ChromaDB (persisted to disk)


        User question
              │
              ▼
        answer.py
   ┌──────────────────────────────┐
   │ 1. rewrite_query()            │  LLM rewrites question → sharper query
   │ 2. fetch_context_unranked() x2│  vector search on original + rewritten
   │ 3. merge_chunks()              │  dedupe + combine both result sets
   │ 4. rerank()                    │  LLM re-orders chunks by relevance
   │ 5. answer_question()           │  final LLM call with top-K context
   └──────────────────────────────┘
              │
              ▼
        app.py (Gradio UI)
```

---

## 📂 Project Structure

```
.
├── knowledge-base/          # Source markdown documents, organized by type
├── preprocessed_db/         # Persistent ChromaDB vector store (generated)
├── src/
│   ├── ingest.py            # Chunking + embedding pipeline
│   ├── answer.py            # RAG query pipeline (rewrite → retrieve → rerank → answer)
│   └── app.py                # Gradio chat interface
├── .env                      # GOOGLE_API_KEY goes here
└── README.md
```

---

## 🔧 Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/DilshanDev-2003/<repo-name>.git
   cd <repo-name>
   ```

2. **Install dependencies**
   ```bash
   pip install openai python-dotenv pydantic chromadb tqdm litellm tenacity sentence-transformers gradio
   ```

3. **Set up your API key**

   Create a `.env` file in the project root:
   ```
   GOOGLE_API_KEY=your_gemini_api_key_here
   ```

4. **Ingest the knowledge base**

   Place your markdown documents inside `knowledge-base/<type>/*.md`, then run:
   ```bash
   python src/ingest.py
   ```
   This builds the vector store at `preprocessed_db/`.

5. **Launch the assistant**
   ```bash
   python src/app.py
   ```

---

## 🧠 Tech Stack

| Component            | Tool                                   |
|-----------------------|-----------------------------------------|
| LLM                   | Gemini (`gemini-2.0-flash-lite`) via OpenAI SDK |
| Embeddings             | `sentence-transformers` (`all-MiniLM-L6-v2`) |
| Vector store           | ChromaDB (persistent, local)            |
| UI                     | Gradio                                  |
| Validation / schemas   | Pydantic                                |
| Retry handling         | Tenacity                                |

---

## 📌 Notes

- This is a portfolio/learning project — "Insurellm" is a fictional company and those informations are generated for the RAG pipelines implementations.
- `WORKERS` in `ingest.py` controls parallel chunking; drop it to `1` if you hit Gemini rate limits.
- `RETRIEVAL_K` and `FINAL_K` in `answer.py` control how many chunks are retrieved vs. how many make it into the final prompt after reranking.