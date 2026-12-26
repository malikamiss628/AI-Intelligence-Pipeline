# AI Intelligence Pipeline

A Python pipeline that turns web pages into searchable knowledge. It answers questions with cited sources (RAG), extracts entities and flags possible duplicates for review.

**Stack:** Python · Groq API · ChromaDB · SQLite · Pandas

## How It Works

```mermaid
flowchart LR
    A[Web scraping] --> B[Cleaning and chunking] --> C[Embeddings] --> D[(ChromaDB)]
    D --> E[Semantic search] --> F[RAG answers with sources]
    B --> G[Entity extraction] --> H[(SQLite)] --> I[Entity resolution] --> J[Analysis report]
```

## Features

- **Ingestion:** scrapes a web page, cleans the text and splits it into overlapping chunks
- **Search and Q&A:** retrieves relevant chunks and answers with source references
- **Entities:** extracts concepts, technologies, people and organizations
- **Resolution:** finds duplicate candidates by similarity, with merging kept as a separate step
- **Reporting:** writes a Markdown report to [`reports/intelligence_analysis.md`](reports/intelligence_analysis.md)

## Quick Start

You need Python 3.10+, pip and a Groq API key.

```bash
git clone https://github.com/malikamiss628/AI-Intelligence-Pipeline.git
cd AI-Intelligence-Pipeline
python -m venv .venv
```

Activate the environment:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```text
GROQ_API_KEY=your_key_here
```

Never commit your `.env` file or API keys.

## Usage

| Task | Command |
|---|---|
| Ingestion test | `python -m src.pipeline.test_ingestion` |
| RAG test | `python -m src.pipeline.test_rag` |
| Entity extraction test | `python -m src.pipeline.test_entity_pipeline` |
| Entity resolution test | `python -m src.entity_resolution.test_resolver` |
| Duplicate audit (read-only) | `python -m src.entity_resolution.duplicate_audit` |
| Analysis report | `python -m src.intelligence.analysis` |

## Project Structure

```text
src/
├── crawler/            # web scraping
├── database/           # vector store
├── entity_resolution/  # extraction, storage, matching, merging
├── pipeline/           # ingestion and RAG
├── search/             # semantic search
├── utils/              # chunking and embeddings
└── intelligence/       # analysis report
```

## Test Results

From a test run on the Wikipedia page for Artificial Intelligence:

- About 227,863 characters scraped, split into 91 chunks and stored in ChromaDB
- Relevant context retrieved and an answer generated with source references

Latest entity database snapshot:

| Metric | Count |
|---|---:|
| Entity records | 53 |
| Unique normalized names | 50 |
| Duplicate candidate pairs | 3 |
| Technology / Concept / Person / Organization | 26 / 25 / 1 / 1 |

## Limitations

- Extraction quality depends on the source content and LLM output.
- Duplicate candidates need human review before merging.
- Entity extraction was tested on a limited run, not benchmarked at full scale.
- There is no continuous web monitoring, production API or dashboard yet.

## Roadmap

- [ ] API and interactive dashboard
- [ ] Multi-source and large-scale extraction
- [ ] Entity relationship graphs
- [ ] Human-in-the-loop merging
- [ ] Scheduled ingestion and temporal analysis

## Author

**Malika Bhartiya** · [GitHub](https://github.com/malikamiss628) · [LinkedIn](https://www.linkedin.com/in/malika-bhartiya-81498329b)
