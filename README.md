# BCT AI Agent

Ask a question about the rules of the Central Bank of Tunisia (BCT) in French or Arabic, and get an answer with the document and the page it comes from.

![A question and its answer, with the source document and page](docs/screenshots/answer.png)

*The interface is the real one. The answer in this picture is an example written from circular 2025-08.*

**Made with** FastAPI, Vue 3, Haystack, Elasticsearch, Llama 3 with Ollama, multilingual E5-Large, Tesseract OCR and Google sign-in.

## How it works

```mermaid
flowchart LR
    A[BCT website] --> B[PDF files]
    B --> C[Text, or OCR for scans]
    C --> D[Passages grouped by meaning]
    D --> E[(Elasticsearch)]
    Q[Question] --> F[10 closest passages]
    E --> F
    F --> G[Reranked, best 5 kept]
    G --> H[Llama 3 writes the answer]
    H --> I[Answer with document and page]
```

- **Scanned documents:** when a page has almost no text, Tesseract reads the picture, first in French, then in Arabic.
- **Two languages:** E5-Large places French and Arabic in the same space, so both can be searched together.
- **Passages:** sentences with a close meaning are grouped, so a passage keeps one idea.
- **Local model:** Llama 3 runs on your own machine. Questions do not go to an outside AI service.

## Run it

You need Python 3.10 or 3.11, Node.js 16 or later, Docker, [Ollama](https://ollama.com), Tesseract with French and Arabic, and Poppler.

1. Start Elasticsearch and get the model.
   ```bash
   docker run -d -p 9200:9200 -e "discovery.type=single-node" elasticsearch:7.17.0
   ollama pull llama3
   ```
2. Install the backend.
   ```bash
   cd backend
   pip install -r requirements.txt
   ```
3. In `backend/app/indexing.py`, set the paths of Tesseract and Poppler for your machine.
4. Create `backend/.env` with your own Google keys.
   ```env
   GOOGLE_CLIENT_ID=...
   GOOGLE_CLIENT_SECRET=...
   ```
5. Index the documents, then start the API.
   ```bash
   python -m app.indexing
   uvicorn app.main:app --port 8000
   ```
6. Start the interface, then open http://localhost:8081.
   ```bash
   cd frontend
   npm install
   npm run serve
   ```

## Where things are

| Path | What it does |
|---|---|
| `backend/app/indexing.py` | Collects the PDFs, reads them and fills the index |
| `backend/app/search.py` | Search, reranking and the prompt for Llama 3 |
| `backend/app/main.py` | The `/ask` route |
| `backend/auth.py` | Google sign-in |
| `backend/data/` | Sample BCT documents in French and Arabic |
| `frontend/src/App.vue` | The interface |

## Limits

- The reranker was trained on English, so it is weaker on Arabic.
- There is no measured accuracy yet.
- The answers help to find a rule. The official text is what counts.
