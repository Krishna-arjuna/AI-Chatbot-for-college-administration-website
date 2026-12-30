# College Q&A · Local AI chatbot

A FastAPI service that answers questions about a college using a local text file. Common questions take a short path through a lookup table. Other questions use retrieval-augmented generation (RAG) with Chroma and Ollama.

**Python · FastAPI · LangChain · Chroma · Ollama**

## How a question becomes an answer

1. [app.py](app.py) accepts a JSON message at `POST /chat` and passes it to [get_answer](rag_engine.py).
2. The engine checks greetings and predefined answers first. A match skips model inference.
3. For a new question, it uses `llama3` embeddings to retrieve the closest document from Chroma.
4. It sends up to 500 characters of context and the question to `llama3.2:3b` on the local Ollama server. The API returns the answer in `reply`.

## Run locally

Install Python and [Ollama](https://ollama.com/). Start Ollama, then run these commands from a terminal.

```bash
git clone https://github.com/Krishna-arjuna/AI-Chatbot-for-college-administration-website.git
cd AI-Chatbot-for-college-administration-website
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell.

```bash
python -m pip install fastapi uvicorn langchain-ollama langchain-chroma langchain-community openai
ollama pull llama3
ollama pull llama3.2:3b
```

Check that `data/college_info.txt` exists under the repository root. For a reproducible test, use a fresh local copy with a single line of sample data such as “The robotics club meets in Room 204 on Friday.”

```bash
python -m uvicorn app:app --reload
```

On startup, the service loads the text into a persistent Chroma store in `vector_store/`. Check the startup logs for indexing errors before testing retrieval.

## Try the API

Open [Swagger UI](http://127.0.0.1:8000/docs) or run the following in Bash.

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"message":"Where does the robotics club meet?"}'
```

With the sample data, look for **Room 204** in the reply. Compare the logs with a second request containing `{"message":"hello"}` to see the greeting shortcut.

## Retrieval limits

The loader indexes a single text file and the prompt uses only the first 500 characters of the top result. Details later in a long document can be missed. Splitting the file by topic and testing questions against each section would make retrieval easier to evaluate.
