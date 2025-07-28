# API Reference

This document provides detailed information about all available API endpoints for the application. Each endpoint includes its HTTP method and path, a brief summary of its purpose, required parameters, request and response formats, status codes, and example payloads.

Use this reference to understand how to interact programmatically with the service for tasks such as user chat interactions, document ingestion, searching, debugging, and administrative functions.

Endpoints are grouped logically by their functionality (e.g., Chat, Debug, Admin) to help you quickly locate the API calls relevant to your use case.

For authentication, error handling, and additional usage notes, please refer to the corresponding sections or contact the API maintainer.

---

### `GET /`

**Summary**: List Documents

---

#### Parameters

This endpoint does **not** require any query, path, or form parameters.

---

#### Responses

| Status                   | Description         | Schema              |
|--------------------------|---------------------|---------------------|
| 200 OK                   | Successful Response | string              |
| 422 Unprocessable Entity | Validation Error    | HTTPValidationError |

---

### `GET /documents`

**Summary**: List Documents JSON

---

#### Parameters

| Name | Type   | Required | Description |
|------|--------|----------|-------------|
|q     | string | No       | query       |

---

#### Responses

| Status | Description         | Schema |
|--------|---------------------|--------|
| 200 OK | Successful Response | any    |

#### Example 200 Response
```json
[
   {
      "title": "Red_Hat_Document",
      "id": "red_hat_doc",
      "segments": 450
   }
]
```

---

### `POST /chat`

**Summary**: Process a user message and return a chat assistant response with contextual retrieval.

---

#### Parameters

| Name        | Type     | Required | Description                                 |
|-------------|----------|----------|---------------------------------------------|
| `message`   | string   | Yes      | The user's message to the assistant         |
| `inactive`  | string[] | No       | JSON-encoded list of source IDs to exclude  |
| `persona`   | string   | No       | Optional persona modifier for the assistant |
| `user_id`   | string   | Yes      | Unique identifier for the user              |


> All parameters are passed as `application/x-www-form-urlencoded` form fields.

---

#### Responses

| Status | Description            | Schema                   |
|--------|------------------------|--------------------------|
| 200 OK | Successful chat response | JSON with `response`, `context`, and `chat_summary` |
| 422    | Validation error         | JSON error message       |

#### Example 200 Response
```json
{
  "response": "<p>To set up VPN configuration...</p>",
  "context": [
    {
      "text": "The VPN can be configured through...",
      "source": "VPN_documentation.pdf",
      "score": 0.91
    }
  ],
  "chat_summary": "User asked about VPN configurations. Assistant responded with ..."
}
```

---

### `POST /chat-stream`

**Summary**: Sends a user message to the assistant and streams the response incrementally over an HTTP stream.  

---

#### Parameters

| Name        | Type     | Required | Description                                 |
|-------------|----------|----------|---------------------------------------------|
| `message`   | string   | Yes      | The user's message to the assistant         |
| `inactive`  | string[] | No       | JSON-encoded list of source IDs to exclude  |
| `persona`   | string   | No       | Optional persona modifier for the assistant |
| `user_id`   | string   | Yes      | Unique identifier for the user              |

> All parameters are passed as `application/x-www-form-urlencoded` form fields.

---

#### Responses

| Status | Description            | Type            |
|--------|------------------------|-----------------|
| 200 OK | Streams chat response  | `text/html` stream |
| 422    | Validation error       | JSON error message |

---

#### Example 200 Output

Content streamed as `text/html`, for example:

```html
<strong>Assistant:</strong><br>The day after Monday is Tuesday.
```

---

### `POST /clear_db`

**Summary**: Clears the entire ChromaDB collection used for document embedding and retrieval.  

---

#### Parameters

This endpoint does **not** require any query, path, or form parameters.

---

#### Responses

| Status | Description                  | Content-Type        | Example                                           |
|--------|------------------------------|---------------------|---------------------------------------------------|
| 200 OK | Collection cleared successfully | `application/json` | `{ "status": "success", "message": "ChromaDB collection cleared." }` |

---

#### Usage Notes

- **Dangerous operation**: This action is irreversible and should be protected behind authentication in production.
- This endpoint resets all embedded document content stored in the vector database.
- It is typically used during testing, admin maintenance, or reset workflows.

---

### `DELETE /debug/memory`

**Summary**: Deletes the in-memory chat history and summary associated with a specific user.  

---

#### Parameters

| Name     | In   | Type   | Required | Description                  |
|----------|------|--------|----------|------------------------------|
| user_id  | query| string | Yes      | The ID of the user whose memory should be deleted. |

---

#### Responses

| Status   | Description                        | Content-Type        | Example                                                              |
|----------|------------------------------------|---------------------|----------------------------------------------------------------------|
| 200 OK   | Memory cleared for the user        | `application/json`  | `{ "status": "success", "message": "Memory for user abc123 cleared." }` |
| 200 OK   | No memory found for that user      | `application/json`  | `{ "status": "not_found", "message": "No memory found for user abc123." }` |
| 422      | Validation Error                   | `application/json`  | `{ "detail": [{ "loc" : ["string", 0], "msg": "string", "type": "string"}]}`|

---

#### Usage Notes

- Used for debugging, testing, or force-resetting a specific user's conversation context.

---

### `GET /debug/memory`

**Summary**: Retrieves in-memory chat history and summary for a specific user or for all users (if no `user_id` is provided).  

---

#### Parameters

| Name     | In   | Type    | Required | Description                                                  |
|----------|------|---------|----------|--------------------------------------------------------------|
| user_id  | query| string  | No       | Optional. If provided, returns memory only for that user.   |

---

#### Responses

| Status   | Description                        | Content-Type        | Example                                                              |
|----------|------------------------------------|---------------------|----------------------------------------------------------------------|
| 200 OK   | Memory for a specific user         | `application/json`  | `{ "abc123": { "summary": "...", "history": [ ["Hi", "Hello!"] ] } }` |
| 200 OK   | Memory for all users               | `application/json`  | `{ "abc123": {...}, "def456": {...} }`                                |
| 200 OK   | User not found                     | `application/json`  | `{ "error": "User not found" }`                                       |
| 422      | Validation Error                   | `application/json`  | `{ "detail": [{ "loc" : ["string", 0], "msg": "string", "type": "string"}]}`|

---

#### Usage Notes

- This endpoint is intended for **debugging or administrative use** only.

---

### `POST /debug/memory`

**Summary**: Uploads a conversation history for a specific user into in-memory storage.  

---

#### Parameters

| Field     | Type   | Required | Description                                               |
|-----------|--------|----------|-----------------------------------------------------------|
| user_id   | string | No       | ID of the user. Defaults to `"default"` if not provided. |
| history   | list   | No       | List of `[user_message, assistant_response]` pairs.      |

---

#### Responses

| Status   | Description                        | Content-Type        | Example                                                              |
|----------|------------------------------------|---------------------|----------------------------------------------------------------------|
| 200 OK   | Memory for user uploaded           | `application/json`  | `{"status": "success", "message": "string", "history_length": 2}`    |

---

### `POST /ingest`

**Summary**: Parses all PDF files in a predefined directory and schedules them for background embedding and ingestion.  

---

#### Parameters

| Name              | In     | Type               | Required | Description                                                                 |
|-------------------|--------|--------------------|----------|-----------------------------------------------------------------------------|
| background_tasks  | server | `BackgroundTasks`  | Yes      | Automatically injected by FastAPI. Used to schedule the embedding task.    |

---

#### Responses

| Status   | Description                             | Content-Type        | Example                                                                 |
|----------|-----------------------------------------|---------------------|-------------------------------------------------------------------------|
| 200 OK   | Parsing and background ingestion started| `application/json`  | `{ "status": "started", "message": "string" }`                          |
| 500      | Internal error during parsing           | `application/json`  | N/A – errors are printed to server logs but do not break the response   |

---

#### Usage Notes

- This endpoint scans all `.pdf` files in a configured directory (`PDF_DIR`), extracts their text, and saves `.txt` versions into another directory (`UPLOAD_DIR`).
- Once text extraction is complete, embedding is scheduled in the background using `embed_directory()`.
- The background embedding:
  - Uses the default chunking method.
  - Does **not** clear the ChromaDB collection.
  - Adds a default tag: `"auto_ingested"` to each chunk.
- This is typically used for **automated or batch ingestion** in dev or ops workflows.

---

### `POST /remove`

**Summary**: Removes a document and its associated data from the database and deletes the corresponding file from storage.

---

#### Parameters

| Name   | In    | Type   | Required | Description                             |
|--------|-------|--------|----------|-----------------------------------------|
| source | form  | string | Yes      | The filename or source identifier to remove |

---

#### Responses

| Status   | Description                      | Content-Type        | Example                                        |
|----------|---------------------------------|---------------------|------------------------------------------------|
| 200 OK   | Document successfully removed    | `application/json`  | `{ "status": "success", "message": "example.pdf removed." }` |
| 500      | Internal server error            | `application/json`  | `{ "detail": "Error message here" }`          |

---

#### Usage Notes

- The endpoint deletes the document from the vector database by its source ID.
- If a file with the matching name exists in the upload directory, it is also deleted from disk.
- Errors during deletion result in a 500 HTTP error with details returned.
- Ensure proper authorization to avoid unauthorized deletion.

---

### `GET /search`

**Summary**: Searches documents based on a query string and returns the top matching results ranked by similarity score.

---

#### Parameters

| Name  | In    | Type   | Required | Description                            |
|-------|-------|--------|----------|----------------------------------------|
| q     | query | string | Yes      | The search query string to embed and match against documents. |
| top_k | query | int    | No       | Number of top results to return. Defaults to 5.             |

---

#### Responses

| Status   | Description             | Content-Type        | Example                                                                                 |
|----------|-------------------------|---------------------|-----------------------------------------------------------------------------------------|
| 200 OK   | Search results returned | `application/json`  | `{ "results": [{ "text": "doc, "source": "file.pdf", "score": 0.1, "page": 3 }, ... ]}` |
| 200 OK   | Search error            | `application/json`  | `{ "results": [], "error": "Error message here" }`                                      |

---

#### Usage Notes

- The query string is embedded using the database's embedding method.
- Returns up to `top_k` results, each with extracted text, source filename, similarity score, and optional page number.
- On failure, returns empty results with an error message.

---

### `POST /upload`

**Summary**: Uploads one or more files, saves them to the upload directory, and schedules embedding for each uploaded file.

---

#### Parameters

| Name  | In    | Type            | Required | Description                          |
|-------|-------|-----------------|----------|--------------------------------------|
| files | form  | `list[UploadFile]` | Yes      | List of files to be uploaded.     |

---

#### Responses

| Status   | Description                | Content-Type        | Example                                                                                 |
|----------|----------------------------|---------------------|-----------------------------------------------------------------------------------------|
| 200 OK   | Upload results for each file| `application/json`  | `{ "uploads": [ { "filename": "doc1.pdf", "status": "success" }, { "filename": "doc2.pdf", "status": "error", "message": "File too large" } ] }` |

---

#### Usage Notes

- Files are saved to the configured `UPLOAD_DIR`.
- After saving, each file is embedded using the `"graph"` chunking method and tagged as `"uploaded"`.
- Errors during upload or embedding for individual files are reported per file in the response.
- Suitable for batch uploading and indexing of documents.

---