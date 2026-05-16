# Canadian EI Law Bot

> AI-powered legal assistant that answers questions about Canadian Employment Insurance law using retrieval-augmented generation with government source documents.

## Overview

An intelligent chatbot that makes Canadian Employment Insurance law accessible to everyone. Users can ask questions in plain English about EI eligibility, benefit types, waiting periods, and payment calculations — and receive accurate answers grounded in official Government of Canada legislation, complete with section-specific citations.

The system ingests three authoritative sources — the Employment Insurance Act, EI Regulations, and the current EI Benefit Rates Supplement — into a custom RAG pipeline that performs section-aware chunking, embeddings-based semantic retrieval, and LLM-powered synthesis.

## Key Features

- **Section-Aware Legal Chunking** — Custom parser that respects legal document structure (parts, sections, subsections) instead of naive token splitting, preserving citation metadata at every level
- **Semantically Grounded Retrieval** — Pre-computed embeddings with cosine similarity scoring ensure answers are pulled from the most legally relevant passages, not keyword matches
- **Tool-Using Agent Architecture** — The LLM iteratively calls `listDocuments`, `searchDocuments`, `readDocument`, and `documentOverview` tools to find and refine answers across the full knowledge base
- **Multi-Jurisdiction Awareness** — Correctly navigates between the EI Act (statute), EI Regulations (regulatory), and the Benefit Rates Supplement (current dollar amounts), always preferring the Supplement for rates
- **Streaming Responses** — Real-time token streaming delivers answers as they're generated, with expandable tool-call transparency so users can see exactly which sources the agent consulted
- **Legal Disclaimer Enforcement** — Every response ends with a mandated disclaimer, and the system prompt explicitly instructs the model to say "I don't know" rather than hallucinate outside its knowledge base

## Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | Next.js 16 (App Router) |
| AI Runtime | Vercel AI SDK 6 |
| LLM | OpenAI GPT-4o-mini |
| Embeddings | Pre-computed binary vectors (in-memory) |
| Retrieval | Cosine similarity over Float32Array |
| Frontend | React 19, Tailwind CSS 4 |
| Markdown | react-markdown |
| Deployment | Vercel |
| Auth | Cookie-based |

## Highlights

- **Zero-dependency vector store** — Embeddings stored as a binary file (`vectors.bin`) loaded into a `Float32Array` at request time, with chunks in a companion JSON file. No external database needed; retrieval runs entirely in-memory on the edge with sub-millisecond similarity searches.
- **Legal text chunking intelligence** — The chunker understands document-specific section patterns (e.g., `### Section 15` for the EI Act vs. numbered regulation paragraphs like `1. (1)`), filters French bilingual text, strips amendment histories, and merges undersized chunks while splitting oversized ones at paragraph boundaries.
- **Iterative agent reasoning** — Uses Vercel AI SDK's `stopWhen: stepCountIs(10)` to let the LLM make up to 10 tool calls per response, enabling multi-hop reasoning (e.g., searching for a concept, reading the full section, then cross-referencing the rates supplement).
- **Section citations preserved end-to-end** — Every chunk carries `document`, `jurisdiction`, `part`, `section`, `title`, `citation`, and `url` metadata from ingestion through retrieval to the final formatted response.

## Live Demo

👉 [canadian-ei-law-bot.vercel.app](https://canadian-ei-law-bot.vercel.app)

---

*Part of the [NabCom](https://github.com/agentic-nabcom) portfolio*
