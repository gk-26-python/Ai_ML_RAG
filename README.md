# Ai_ML_RAG

## Configuration

Copy `.env.example` to `.env`, set `CHROMA_PERSIST_DIRECTORY` to the folder
where ChromaDB should store its database, and set `GROQ_API_KEY` to your Groq
API key. The default ChromaDB path is `data/vector_store` under the project
root. Keep `.env` local; it is ignored by Git.

The application configuration is available as `rag.config.CHROMA_PERSIST_DIRECTORY`:

```python
from rag.config import CHROMA_PERSIST_DIRECTORY

client = chromadb.PersistentClient(path=str(CHROMA_PERSIST_DIRECTORY))
```
