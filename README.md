# MCP Multi-Server Agent with Tavily Search

A multi-server **Model Context Protocol (MCP)** agent built with LangChain and Google Gemini 2.5 Flash. This project demonstrates how to orchestrate multiple MCP tool servers using different transport protocols (stdio and streamable HTTP), including **Tavily AI Search** for real-time web search capabilities.

## Architecture

```
┌──────────────────────────────────────────────────────┐
│                main.py (Agent)                       │
│           Gemini 2.5 Flash + LangChain               │
├─────────────┬──────────────────┬─────────────────────┤
│   stdio     │  streamable_http │   streamable_http   │
├─────────────┼──────────────────┼─────────────────────┤
│ random_num  │  roll_dice       │  tavily_search      │
│ server      │  (localhost:8000)│  (mcp.tavily.com)   │
└─────────────┴──────────────────┴─────────────────────┘
```

## MCP Servers

| Server | Transport | Tool | Description |
|--------|-----------|------|-------------|
| `random_number` | stdio | `get_number` | Generates a random number (1-100) |
| `roll_dice` | streamable HTTP | `roll_dice_random` | Rolls N 6-sided dice |
| `tavily_search` | streamable HTTP | `tavily_search` | Real-time web search via Tavily AI |

## Project Structure

```
mcp/
├── backend/
│   ├── main.py                      # Main agent pipeline
│   ├── requirements.txt             # Python dependencies
│   ├── .env                         # API keys (not committed)
│   └── server/
│       ├── http/
│       │   └── roll_dice.py         # HTTP MCP server (dice roller)
│       └── stdio/
│           └── random_number.py     # Stdio MCP server (random number)
├── .gitignore
└── README.md
```

## Prerequisites

- Python 3.12+
- Google Gemini API Key ([Get one here](https://aistudio.google.com/apikey))
- Tavily API Key ([Get one here](https://tavily.com))

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/SafirahTajul7/mcp-multi-agent-tavily.git
   cd mcp-multi-agent-tavily
   ```

2. **Create virtual environment**
   ```bash
   cd backend
   python -m venv myenv
   myenv\Scripts\activate     # Windows
   # source myenv/bin/activate  # macOS/Linux
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create `.env` file** in the `backend/` folder
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

## Running

You need **2 terminals**:

**Terminal 1** — Start the Roll Dice HTTP server:
```bash
cd backend
python server/http/roll_dice.py
```
Wait until you see: `Uvicorn running on http://127.0.0.1:8000`

**Terminal 2** — Run the agent:
```bash
cd backend
python main.py
```

## Sample Output

```
Connecting to MCP servers...
Fetching tool schemas in parallel...
Connected! Loaded 5 tools.
 - Ready: get_number
 - Ready: roll_dice_random
 - Ready: tavily_search
 - Ready: tavily_extract
 - Ready: tavily_crawl

User: Who is the Prime Minister of Malaysia and then roll a dice for luck?
 Thinking...

==================================================
Final Response:
==================================================
The current Prime Minister of Malaysia is Anwar Ibrahim.
I rolled a dice for luck and got a 4! 🎲
==================================================
```

## Features

- **Multi-Server MCP Orchestration** — Connects to 3 MCP servers simultaneously (stdio + HTTP + cloud)
- **Tavily AI Web Search** — Real-time web search for up-to-date information
- **Parallel Tool Loading** — Fetches all tool schemas concurrently using `asyncio.gather`
- **Resilient Execution** — Exponential backoff retry with Tenacity (3 attempts)
- **Multimodal Response Parsing** — Handles both string and list-based content blocks

## Tech Stack

- **LLM**: Google Gemini 2.5 Flash
- **Framework**: LangChain + LangGraph
- **Protocol**: Model Context Protocol (MCP)
- **MCP Adapters**: langchain-mcp-adapters
- **Search**: Tavily AI (via MCP)
- **Transports**: stdio, streamable HTTP (FastMCP + Uvicorn)
- **Resilience**: Tenacity (exponential backoff retry)
