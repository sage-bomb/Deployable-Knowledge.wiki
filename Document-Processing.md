# Supported Files Types
* PDF
* TXT

# Chunking Algorithms
## Graph-Pagerank
**Overview**<br>
The algorithm uses the PageRank algorithm on a sentence similarity graph to identify key "seed" sentences, which are then expanded left and right to form contextually meaningful chunks.

**Step-by-Step Description**
1. Sentence Segmentation
The input text is first split into individual sentences using a regex-based tokenizer. This ensures compatibility with arbitrary formatting and punctuation.
2. Embedding Sentences
Each sentence is embedded into a high-dimensional semantic space using a pretrained transformer model
3. Similarity Graph Construction
A fully connected undirected graph is constructed:
* Nodes represent individual sentences.
* Edges are weighted by cosine similarity between sentence embeddings.
* Only sentence pairs with similarity above a specified threshold (e.g., 0.5) are connected.
4. PageRank Scoring
The PageRank algorithm is applied to the graph to estimate the relative importance of each sentence in the overall text structure, emphasizing central and well-connected sentences.
5. Seeded Chunk Expansion
Sentences are sorted by PageRank scores. Starting with the highest-ranked sentences:
* Each seed sentence becomes the center of a new chunk.
* The algorithm expands left and right, adding adjacent sentences that are semantically similar (cosine similarity above an expansion threshold, e.g., 0.5).
* Each sentence is assigned to only one chunk to avoid duplication.
6. Chunk Assembly and Metadata Extraction
Each chunk is reconstructed by concatenating the selected sentences. Metadata such as:
* chunk_idx (the chunk index)
* num_sentences (number of sentences in the chunk)
* are stored for later use (e.g., UI display, retrieval traceability).

**Parameters**
* model_name: Sentence transformer model used for embeddings
* sim_threshold: Similarity threshold for connecting sentences in the graph
* expansion_threshold: Minimum similarity required to expand a chunk in either direction

## Chunk by Sentences
**Overview**<br>
This algorithm segments input text into contiguous chunks of sentences, ensuring that each chunk does not exceed a specified character limit. It preserves sentence boundaries and maintains simple metadata for each chunk.

**Step-by-Step Description**
1. Sentence Tokenization
The input text is split into sentences using a regular expression that identifies boundaries after periods, exclamation marks, or question marks.
2. Chunk Assembly
Iterate through each sentence and accumulate them into a running current chunk:
* If adding the sentence keeps the total length under max_chars, it is appended to the current chunk.
* Otherwise, the chunk is finalized, and a new chunk is started with the current sentence.

**Parameters**
* max_chars: Maximum number of characters allowed per chunk

## Chunk By Paragraph
**Overview**<br>
This algorithm segments text into multi-paragraph chunks based on semantic similarity between adjacent paragraphs. It aims to preserve topical coherence by detecting semantic gaps in the flow of ideas, ensuring that each chunk forms a conceptually unified block of text.

**Step-by-Step Description**
1. Paragraph Splitting
The input text is split using double newlines (\n\n) as paragraph delimiters. Empty paragraphs are discarded after stripping whitespace.
2. Embedding Generation
Each paragraph is embedded using a sentence transformer model (default: all-MiniLM-L6-v2) to obtain a dense vector representation in semantic space.
3. Semantic Gap Detection
The algorithm iterates through the paragraphs pairwise:
* Calculates cosine similarity between the current and next paragraph.
* If the similarity is below the threshold (default: 0.7), a semantic gap is assumed.
* The current set of accumulated paragraphs is grouped into a single chunk.

**Parameters**
* model_name: Sentence transformer model used for paragraph embedding
* threshold: Cosine similarity threshold to trigger chunk boundary

## Dynamic Bottom-to-Top Chunking
**Overview**<br>
This chunking algorithm begins with each sentence as its own chunk and recursively merges adjacent chunks when their semantic similarity exceeds a specified threshold. The process continues until no further merges are possible, yielding coherent, context-rich chunks.

**Step-by-Step Description**
1. Sentence Segmentation
The input text is split into sentences using a custom regex-based sentence tokenizer.
2. Initialization
Each sentence is treated as an individual chunk.
3. Embedding Generation
Each chunk is encoded into a dense vector representation using a specified sentence transformer model
4. Bottom-Up Merging Loop
The algorithm performs repeated passes over the chunk list:
* Adjacent chunks are compared using cosine similarity
* If their similarity exceeds the threshold, they are merged into a single chunk.
* Merged chunks are re-embedded to reflect their new semantics.
* The loop continues until no further merges are possible.
This results in an adaptive number of chunks, with lengths determined by semantic cohesion rather than fixed rules.

**Parameters**
* similarity_threshold: Minimum cosine similarity required to merge adjacent chunks
* model: Sentence transformer model used for embedding chunks

## Semantic-Recursive Chunking
**Overview**<br>
This chunking method combines semantic cohesion and recursive splitting to produce well-balanced and topically consistent chunks of text. It starts by merging semantically similar sentences and recursively splits those that are either too large or too thematically diverse.

**Step-by-Step Description**
1. Sentence Tokenization
The input text is first split into sentences using a lightweight regex tokenizer that identifies sentence boundaries after punctuation.
2. Sentence Embedding
Each sentence is embedded into a vector space using a pretrained transformer model
3. Merge Based on Similarity
Adjacent sentence embeddings are compared using cosine similarity:
* If similarity exceeds a configurable initial threshold (e.g., 0.75), the sentence is merged into the current chunk.
* If not, a new chunk is started.
This results in a list of sentence groups where local semantic similarity is maximized.
4. Token Count Estimation
Each chunk is checked for length using an estimated token count
5. Split Based on Cohesion or Size
If a chunk exceeds the max_tokens limit or shows low similarity between its two halves:
* It is recursively divided into two halves.
* The process is repeated on each half until all chunks are semantically cohesive and within size constraints.
6. Similarity Between Halves
To assess cohesion, the mean embedding of each half is computed and compared using cosine similarity.
* If similarity is below a recursive threshold, the chunk is split further.

**Parameters**
* model_name: Name of the sentence transformer model to use
* initial_similarity_threshold: Threshold for merging adjacent sentences in the first pass
* recursive_similarity_threshold: Threshold for determining if a chunk should be split in recursion
* max_token: Approximate token limit for each chunk

**Metadata Tracked**<br>
Each chunk is stored as a 3-tuple, which consists of the following information:
* Text chunk
* Page number
* Source documents

# Embedding and Storing Method
The embedding and storing component prepares raw text files (PDF or TXT) for retrieval-augmented generation (RAG) by parsing, chunking, embedding, and storing them into a vector database (ChromaDB). The processed chunks are indexed with metadata (e.g., page number, source file, tags) for fast similarity search during query time.

**Algorithm to Embed a File**
1. Input
* file_path (Path): Path to a PDF or plain-text file.
* chunking_method (str): One of several supported chunking strategies.
* source_name (str): Optional label for identifying the source in metadata.
* tags (List[str]): Optional list of tags for retrieval filtering.
* filter_chunks (bool): Whether to apply cleaning filters to remove noisy or irrelevant chunks.

2. Parsing
* PDF: Parsed using parse_pdf() which returns a list of page-level dictionaries: {"page": n, "text": ...}.
* TXT: Wrapped into a single dictionary: {"page 1": 1, "text": ...}.

3. Chunking
Each page is processed independently. The chunk_text() dispatcher selects a chunking algorithm based on chunking_method.

4. Chunk-Level Metadata Augmentation
Each chunk is annotated with:
* page: page number it was extracted from.
* char_range: (optional) tuple of character indices, if available from chunker.

5. Optional Chunk Filtering
Applied only if filter_chunks=True. The following heuristics remove low-quality or noisy chunks:
* All-Caps Detection: Headers or footers are filtered out if ≥80% of characters are uppercase.
* Repeated Pattern Check: Chunks with repeated substrings (e.g., ..., ---, ___) are removed.
* Minimum Length: Chunks with fewer than 5 words are discarded.

6. Embedding and Storage
Cleaned chunks are passed to the DBManager.add_segments() method with:
* segments: list of raw chunk texts.
* strategy_name: the chunking method used (for auditing).
* source: document name or user-defined label.
* tags: list of custom tags for filtering/grouping in Chroma.
* positions: character index ranges (if available).
* page: page numbers for hyperlinking or display.

**Batch Embedding**<br>
Embeds all supported documents in a directory. Optional arguments include:
* clear_collection: wipes ChromaDB before re-embedding.
* filter_chunks: applies the same filtering as in embed_file.
Unsupported file types are skipped with warnings.

**Output**<br>
The resulting ChromaDB collection contains embedded chunk vectors enriched with:
* Chunk text
* Page numbers
* Character ranges (if supported)
* Chunking method metadata
* Document source and user tags
This structured data allows precise and efficient retrieval of document content relevant to user queries in the downstream RAG system.




