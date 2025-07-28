This system implements a retrieval-augmented generation (RAG) pipeline that enriches language model responses by injecting retrieved document chunks into the prompt. The end-to-end interaction is orchestrated through the /chat, /chat-stream, and /search endpoints. Below is a detailed breakdown of the components and flow involved in the RAG query pipeline.

# Pipeline Overview
1. User Query Ingestion
* Input is received via an HTTP POST request to /chat or /chat-stream.
* Each request includes the user message, optional persona instructions, and a unique user_id for memory tracking.

2. User Memory Management
* Memory is tracked per user in the in-memory dictionary user_memories.
* Each user has:
* * A summary: a condensed recap of the conversation so far.
* * A history: the latest 20 exchanges of user and assistant messages.

3. Embedding & Retrieval
* The query is embedded using the db.embed() method.
* The vector is used to query a ChromaDB collection for the top n most similar text chunks.
* Metadata (such as source and page) and cosine similarity scores are returned alongside the text.

4. Chunk Filtering
* Retrieved chunks are scored and filtered using a z-score threshold to discard weakly relevant results.
* The filter_out_chunks function standardizes scores and excludes those with z-score ≥ 1.0.

5. Context Construction
* Remaining chunks are formatted as an enumerated list to form the retrieval-augmented context block.

6. Prompt Assembly
* The final prompt provided to the language model includes:
* Current memory summary
* Last 3 dialogue turns from history
* Filtered context chunks
* Optional user-provided persona instructions
* The new user message

7. LLM Query
* The prompt is sent to a local LLM via HTTP POST (configured by OLLAMA_URL and OLLAMA_MODEL).
* Responses can be streamed incrementally (/chat-stream) or returned as a single complete message (/chat).

8. Post-Processing
* Output text is converted to HTML using markdown2 for frontend display.
* The memory is updated:
* * A new exchange is added to history.
* * The conversation summary is regenerated using an LLM summarizer.

9. Response Delivery
* The server returns:
* * The HTML-formatted assistant reply
* * The filtered context used
* * The updated chat summary