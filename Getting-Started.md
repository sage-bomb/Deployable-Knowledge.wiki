**Description**
Deployable-Knowledge is an offline-capable Retrieval-Augmented Generation (RAG) system that integrates a local LLM with document search and chat-based interaction. It’s designed to support field use where network connectivity is unavailable or restricted.

**Intended Use**
tbd

**Features**
* Document Ingestion: Supports PDF, plain text, and OCR-enabled ingestion.
* Advanced Chunking: Multiple algorithms including sentence-based, PageRank, and semantic recursive chunking.
* Vector Store: Efficient local embedding storage via ChromaDB.
* Local LLM Inference: Compatible with mistral:7b and similar models running on ollama.
* Live Chat + Search: Web-based UI for contextual question answering and multi-doc search.
* Persona Editor: Customize assistant behavior during the session.