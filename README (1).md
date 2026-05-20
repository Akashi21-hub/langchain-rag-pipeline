# 🔍 LangChain RAG Pipeline

A modular **Retrieval-Augmented Generation (RAG)** system built with LangChain, ChromaDB, and OpenAI. This project supports multiple chunking strategies, a document ingestion pipeline, and a history-aware conversational Q&A interface.

---

## 📁 Project Structure

```
├── Ingestion_pipeline.py             # Load, chunk, embed, and store documents
├── retrieval_pipeline.py             # Query ChromaDB and generate answers
├── histroy_aware_generation.py       # Multi-turn chat with conversation memory
├── RecursiveCharacter_textsplitter.py # Demo: recursive vs character text splitting
├── Semantic_chunking.py              # Semantic chunking using embedding similarity
├── agentic_chunking.py               # Agentic chunking strategy
├── answer_generation.py              # Answer generation module
└── docs/                             # Place your .txt documents here
```

---

## 🚀 Features

- **Multiple Chunking Strategies** — Choose between recursive character splitting, semantic chunking, or agentic chunking depending on your use case
- **Document Ingestion Pipeline** — Loads `.txt` files, splits them into chunks, generates embeddings, and stores them in ChromaDB
- **Semantic Search** — Uses cosine similarity with a configurable score threshold for precise retrieval
- **History-Aware Q&A** — Maintains multi-turn conversation memory and rewrites follow-up questions into standalone queries
- **GPT-4o Powered** — Uses OpenAI's GPT-4o for answer generation with context grounding

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [LangChain](https://www.langchain.com/) | RAG framework & orchestration |
| [ChromaDB](https://www.trychroma.com/) | Vector database for document storage |
| [OpenAI GPT-4o](https://openai.com/) | Language model for answer generation |
| [OpenAI Embeddings](https://openai.com/) | `text-embedding-3-small` for vectorization |

---

## ⚙️ Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/langchain-rag-pipeline.git
cd langchain-rag-pipeline
```

### 2. Install dependencies

```bash
pip install langchain langchain-community langchain-chroma langchain-openai langchain-experimental chromadb python-dotenv
```

### 3. Set up environment variables

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

### 4. Add your documents

Place your `.txt` files inside the `docs/` folder:

```
docs/
├── company_info.txt
├── product_manual.txt
└── faq.txt
```

---

## 📖 Usage

### Step 1 — Ingest Documents

Run the ingestion pipeline to load, chunk, embed, and store your documents:

```bash
python Ingestion_pipeline.py
```

This will:
- Load all `.txt` files from the `docs/` folder
- Split them into 800-character chunks
- Generate embeddings using `text-embedding-3-small`
- Save to a local ChromaDB at `db/chroma_db/`

---

### Step 2 — Query Documents

Run the retrieval pipeline to ask a question:

```bash
python retrieval_pipeline.py
```

Modify the `query` variable inside the script to ask your own question. Example queries:

```python
query = "How much did Microsoft pay to acquire GitHub?"
query = "What was NVIDIA's first graphics accelerator called?"
query = "In what year did Tesla begin production of the Roadster?"
```

---

### Step 3 — Start a Conversation

For multi-turn, history-aware Q&A:

```bash
python histroy_aware_generation.py
```

The system will:
- Remember previous questions and answers
- Rewrite follow-up questions into standalone queries before searching
- Ground answers strictly in your documents

Type `quit` to exit the chat.

---

## 🧩 Chunking Strategies

### Recursive Character Text Splitting
```bash
python RecursiveCharacter_textsplitter.py
```
Uses a hierarchy of separators (`\n\n`, `\n`, `. `, ` `, `""`) to split text more intelligently than simple character splitting.

### Semantic Chunking
```bash
python Semantic_chunking.py
```
Groups sentences by **meaning** using embedding similarity. Splits happen where semantic similarity drops below a percentile threshold.

---

## 📂 ChromaDB Storage

The vector store is saved locally at:

```
db/chroma_db/
```

It persists across runs — you only need to re-run `Ingestion_pipeline.py` when your documents change.

---

## 🔒 Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | Your OpenAI API key |

---

## 📝 License

MIT License — feel free to use and modify.

---

## 🙌 Acknowledgements

Built with [LangChain](https://www.langchain.com/), [ChromaDB](https://www.trychroma.com/), and [OpenAI](https://openai.com/).
