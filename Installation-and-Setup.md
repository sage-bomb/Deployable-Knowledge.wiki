**System Requirements**
* sentence-transformers==4.1.0
* chromadb==1.0.12
* pdfplumber==0.11.6
* nltk==3.9.1
* spacy==3.8.7
* pytextrank==3.3.0
* scikit-learn==1.7.0
* numpy==2.3.0
* fastapi==0.115.9
* uvicorn==0.34.3
* Jinja2==3.1.6
* python-multipart
* httpx
* markdown2==2.5.3
The requirements can also be found in the requirements.txt file, which is used to preinstall the requirements into the system.

**Install Instructions**
1. Install Python dependencies:
> pip install -r requirements.txt
2. Start the FastAPI server:
> make run
> > Ensure ollama is running and accessible.<br>
(Optional) Set the OLLAMA_MODEL environment variable if you want to use a different chat model than the default mistral:7b.
3. Navigate to http://localhost:8000 in your browser.

**Configuration Files**
There is a config.py file, which contains the configurations for the model, which include the model directory, chroma_db directory, embedding model, chunking method and LLM model. The configurations can be edited, depending on the user's preferences and circumstances.