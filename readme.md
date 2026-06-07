📑 PageIndex Vectorless RAG — Llama API Edition
A production-ready, vectorless RAG system powered by PageIndex and Meta Llama via the llama-api key. No vector databases. No chunking. Pure reasoning.


🧠 How It Works
PDF / Markdown

      ↓

  PageIndex Tree Builder

  (hierarchical TOC structure)

      ↓

  Tree Search (LLM Reasoning)

  (Llama navigates the tree)

      ↓

  Relevant Section Retrieved

      ↓

  Final Answer Generated

Traditional RAG uses cosine similarity (~50% accuracy on FinanceBench). PageIndex uses reasoning (~98.7% accuracy) — the LLM reads the tree structure and decides where to look, just like a human expert.


📁 Project Structure
pageindex-vectorless-rag/

│

├── .env                         ← Your API keys go here

├── .env.example                 ← Template for .env

├── requirements.txt             ← All Python dependencies

├── README.md                    ← This file

│

├── src/

│   ├── indexer/

│   │   ├── __init__.py

│   │   └── tree_builder.py      ← Builds PageIndex tree from PDF/MD

│   │

│   ├── retriever/

│   │   ├── __init__.py

│   │   └── tree_searcher.py     ← Llama-powered tree search & retrieval

│   │

│   ├── api/

│   │   ├── __init__.py

│   │   └── llama_client.py      ← Llama API wrapper via LiteLLM

│   │

│   └── utils/

│       ├── __init__.py

│       ├── pdf_parser.py        ← PDF text + page extraction

│       └── helpers.py           ← Logging, formatting utilities

│

├── examples/

│   ├── basic_rag.py             ← Minimal end-to-end RAG example

│   ├── agentic_rag.py           ← Agentic multi-step RAG example

│   └── documents/

│       └── sample.pdf           ← Put your PDFs here

│

├── tests/

│   ├── test_indexer.py

│   └── test_retriever.py

│

└── scripts/

    ├── run_indexer.py           ← CLI: build tree from PDF

    └── run_query.py             ← CLI: query your indexed document


⚡ Quick Start
1. Clone & Install
git clone https://github.com/VectifyAI/PageIndex.git

cd pageindex-vectorless-rag

pip install -r requirements.txt
2. Set your Llama API key
cp .env.example .env

# Edit .env and add: LLAMA_API_KEY=your_key_here
3. Index a PDF
python scripts/run_indexer.py --pdf examples/documents/sample.pdf
4. Query it
python scripts/run_query.py --index examples/documents/sample_index.json --query "What is the net income?"


🔑 Getting a Llama API Key
Get your key from: https://www.llama.com/llama-api/

The Llama API is Meta's official hosted API for Llama 4 models. It uses an OpenAI-compatible interface, so we route it through LiteLLM seamlessly.

