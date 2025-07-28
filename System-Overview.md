# Backend System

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
The user enters a prompt, in which the prompt is then compared to the chunks, in which semantic search is performed in order to obtain the 5 most relevant chunks through cosine similarity, where using the chunks, the model edits the prompt to provide the information of the chunks as context, as well as previous chat history, in order to answer the prompt. It filters out certain "anomaly" prompts by normalizing the match scores and removing the responses that fall outside of one standard deviation of the distribution.

# Frontend System

**Upload Documents**
The button allows you to choose which pdf or txt files to upload, which then parses and chunks the file, and stores it in the ChromaDB database. There include features where the user can activate or deactivate the document, which essentially controls whether the chunks are used when finding the context for a prompt. Additionally, there is a remove button, in which the user can remove documents from the database, which removes all the chunks that associate with the given document. There is also a filter text input, where the user can filter which files contain a certain key phrase, which helps with users identifying which documents are in the database.

**Chatbox**
There is a user input where a user inputs its prompt for the LLM, in which when the user enters the prompt, it searches for the most relevant chunks and uses the context in order to give a response. The responses are also used as context, in which the LLM uses it to use its potential relevancy to answer follow-up prompts. 

**Persona**
There is an Edit Persona button, in which the user can give the LLM a persona, which gives the LLM a context of how to respond to prompts.

**Clear Log**
There is a Clear Log button, in which the user can clear the chat displayed for organization purposes, but still keeps the history of the chat.

**Reset LLM**
There is a Reset LLM button, in which the user can restart the whole chat, including the history.

**Download Chat/Upload Chat**
There is a Download Chat button, in which the user can download the current chat in an HTML format, that can be reuploaded in order to continue from a certain chat, to maintain history, with the Upload Chat button.

**RAG Context Used**
When the LLM outputs a response, it also gives the chunks it used to provide context for the response, in which it contains a link that the user can click on and redirects the user to the pdf at the relevant page where the context is found.

**Search Documents**
The Search Documents feature allows for users to also insert certain prompt or text, which similarly finds the most relevant chunks and outputs them. The user can filter by the size of the output, depending on how many chunks it wants to search for.