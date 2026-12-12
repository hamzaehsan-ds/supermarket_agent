# Campus Mart Assistant

Campus Mart Assistant is a small supermarket question-answering agent built
with LangChain. It uses retrieval-augmented generation (RAG) to answer store
policy questions and an MCP tool to check product stock and prices. For
questions outside the policy and stock information, it replies:

> I don't know. Please ask at the customer counter.

## Features

- Searches `data/store_policy.txt` using 300-character chunks with 50-character
  overlap and an in-memory vector store.
- Checks product availability, quantity, size, and price through the
  `check_stock` MCP tool.
- Answers policy and stock questions with the relevant tool, including
  two-part questions that need both.

## Requirements

- Python 3.13
- [Ollama](https://ollama.com/) installed and running
- The `qwen3.5:4b` chat model and `nomic-embed-text` embedding model

Download the Ollama models:

```bash
ollama pull qwen3.5:4b
ollama pull nomic-embed-text
```

## Setup

From the project directory, create a Python environment and install
dependencies:

```bash
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python \
  'langchain[mcp]' langchain-text-splitters fastmcp \
  langchain-ollama langchain-google-genai python-dotenv numpy
```

Create your local environment file from the example:

```bash
cp .env.example .env
```

The default `.env.example` selects Ollama and the models above. The `.env`
file is local-only and ignored by Git. Do not upload it or put API keys in
the repository. If using Gemini for chat instead, set `CHAT_PROVIDER` to
`google_genai`, choose a Gemini `CHAT_MODEL`, and set `GOOGLE_API_KEY` in your
local `.env` file.

## Run

Make sure Ollama is running, then run the assistant from this directory:

```bash
uv run --python .venv/bin/python python agent.py
```

The program starts the FastMCP stock server and asks five sample questions,
printing each answer and which tools were used.

To run the stock server by itself:

```bash
uv run --python .venv/bin/python python stock_server.py
```

## Project files

- `agent.py` — policy RAG search, agent instructions, MCP connection, and
  sample questions.
- `stock_server.py` — MCP stock and price lookup tool.
- `data/store_policy.txt` — source content used for policy answers.
- `.env.example` — safe template for local model configuration.

## Submission checklist

- Public repository: <https://github.com/hamzaehsan-ds/supermarket_agent>
- Submit the contents of `agent.py` and `stock_server.py` in the course form.
- Attach screenshots showing the answers to all five sample questions.
- Do not upload `.env` or include API keys in submitted code.
