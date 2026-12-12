# Campus Mart Customer Assistant (HCCDA-AI Lab 2)

| | |
|---|---|
| **Name** | Khurram Shahzad |
| **Roll number** | YOUR ROLL NUMBER |
| **Class** | HCCDA-AI, Batch 02 |

## What it does
A customer assistant for the Campus Mart supermarket, built with LangChain.

- **`search_policy`** (RAG tool): splits `data/store_policy.txt` into 300-character chunks with 50-character overlap, embeds them in an in-memory vector store, and returns the 3 most similar chunks.
- **`check_stock`** (MCP tool): served by `stock_server.py` (FastMCP). Returns a product's size, stock status, quantity and price in Rs.
- **Agent** (`agent.py`): picks `search_policy`, `check_stock`, both, or no tool. If the tools have no answer it replies exactly: *I don't know. Please ask at the customer counter.*

## Files
```
data/store_policy.txt   RAG source
stock_server.py         MCP server with check_stock
agent.py                RAG tool + agent + 5 test questions
screenshots/            output of the 5 test questions
```

## How to run
Models: Gemini (`gemini-3.1-flash-lite` for chat, `gemini-embedding-001` for embeddings).

```powershell
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-google-genai python-dotenv numpy
# Put GOOGLE_API_KEY=your-key in a .env file (ignored by git), or set it in the terminal:
$env:GOOGLE_API_KEY = "your-key-here"
python agent.py
```

## Expected behaviour
| # | Question | Tools used |
|---|---|---|
| 1 | Can I return an opened packet of biscuits? | `search_policy` |
| 2 | Is rice in stock, and what is its price? | `check_stock` |
| 3 | My order is Rs. 2,500. Is home delivery free? | `search_policy` |
| 4 | Is milk available, and can I pay with JazzCash? | `check_stock` + `search_policy` |
| 5 | Who is the owner of Campus Mart? | none: "I don't know. Please ask at the customer counter." |
