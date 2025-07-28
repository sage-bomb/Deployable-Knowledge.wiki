**Local LLM**
The program uses Mistral7b as its LLM, which can be downloaded and hence, run locally.
**Document Parser**
The documents are parsed through pdfplumber (if the text is a pdf) or manually parses the text to a string (if the text is a txt file). Additionally, irrelevant sentences that do not provide any useful context to the LLM (such as table of contents, footers, etc.) are omitted using RegEx patterns.

**Document Chunker**
The chunking method is a graph-based method, where it separates all the sentences of the parsed pdf, inputs the sentences as nodes in the graph and each undirected edge to a node corresponds to their semantic similarity. The algorithm uses a PageRank method, where it finds the nodes that are most relevant to surrounding nodes, and chunks nodes together based on the node with the highest PageRank. To preserve structure of the document, the nodes only connect to other sentences that are close to each other within the document itself.

**Embedding Model**
The sentence transformer is the all-MiniLM-L12-v2 from HuggingFace, which embeds the sentences into 384 length vectors.

**Vector Database**
It uses a ChromaDB vector database to store the chunks of texts, the length of the chunk and its page number with respect to the pdf.

**Retriever**
The user enters a prompt, in which the prompt is then compared to the chunks, in which semantic search is performed in order to obtain the 5 most relevant chunks, where using the chunks, the model edits the prompt to provide the information of the chunks as context, as well as previous chat history, in order to answer the prompt.