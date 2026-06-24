# MCP Client

A Python project that connects an OpenAI chat model to multiple [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers using [LangChain MCP Adapters](https://github.com/langchain-ai/langchain-mcp-adapters). The model can discover and call tools exposed by those servers.

This repo includes two entry points:

| File | Description |
|------|-------------|
| `client1.py` | Command-line script — runs a single prompt, executes any tool calls, and prints the final answer |
| `client2.py` | Streamlit web UI — interactive chat that keeps conversation history and hides intermediate tool-call messages |

Both clients share the same MCP server configuration and dependencies.

---

## Prerequisites

- **Python 3.11+** (recommended; the original config targets 3.11)
- **OpenAI API key** with access to the model you configure (default: `gpt-5`)
- **MCP servers** you want to connect to (see [Configuring MCP servers](#configuring-mcp-servers))

Optional, depending on which servers you use:

- **[uv](https://docs.astral.sh/uv/)** — for running local FastMCP servers via `stdio`
- **[Manim](https://www.manim.community/)** — if you use the `manim-server` MCP server
- A local clone of any `stdio` MCP server repos (e.g. a math server)

---

## Quick start

### 1. Clone and enter the project

```bash
git clone <your-repo-url>
cd mcp-client
```

### 2. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=sk-your-key-here
```

Both clients call `load_dotenv()`, so variables in `.env` are loaded automatically. You can also export `OPENAI_API_KEY` in your shell instead.

> **Security:** Never commit `.env` or API keys to git.

### 5. Configure MCP servers

Edit the `SERVERS` dictionary near the top of `client1.py` and `client2.py` (they should match). See [Configuring MCP servers](#configuring-mcp-servers) below.

### 6. Run a client

**CLI (single prompt):**

```bash
python client1.py
```

**Streamlit chat UI:**

```bash
streamlit run client2.py
```

The Streamlit app opens in your browser (default: `http://localhost:8501`).

---

## Configuring MCP servers

MCP servers are defined in the `SERVERS` dict. Each entry needs a unique key (used as a namespace) and a transport-specific config.

### Transport types

#### `stdio` — local process

Spawns a subprocess that speaks MCP over stdin/stdout. Use this for servers you run locally.

```python
"math": {
    "transport": "stdio",
    "command": "uv",           # or full path to uv / python
    "args": [
        "run",
        "fastmcp",
        "run",
        "/path/to/mcp-math-server/main.py"
    ],
}
```

**Windows example:**

```python
"math": {
    "transport": "stdio",
    "command": "uv",
    "args": [
        "run",
        "fastmcp",
        "run",
        r"C:\Users\You\mcp-math-server\main.py"
    ],
}
```

With optional environment variables:

```python
"manim-server": {
    "transport": "stdio",
    "command": "python",
    "args": [r"C:\path\to\manim-mcp-server\src\manim_server.py"],
    "env": {
        "MANIM_EXECUTABLE": r"C:\path\to\manim.exe"
    },
}
```

#### `streamable_http` — remote HTTP server

Connects to a hosted MCP endpoint over HTTP.

```python
"expense": {
    "transport": "streamable_http",
    "url": "https://your-mcp-server.example.com/mcp"
}
```

If `streamable_http` fails, try `"transport": "sse"` with the same URL (some hosts use Server-Sent Events).

### Default servers in this repo

The checked-in config references **example paths from another machine** (macOS). You must update them before running locally:

| Server key | Transport | Purpose |
|------------|-----------|---------|
| `math` | `stdio` | Local math tools via FastMCP |
| `expense` | `streamable_http` | Remote expense-tracking MCP (public demo URL) |
| `manim-server` | `stdio` | Manim animation generation |

Remove any server you do not need, or comment it out, to avoid startup errors from missing binaries or paths.

### Verifying tools

When a client starts, it calls `await client.get_tools()` and builds a map of tool names. `client1.py` prints:

```
Available tools: dict_keys([...])
```

If this list is empty or a server fails to start, check paths, `uv`/Python availability, and network access for HTTP servers.

---

## How it works

### `client1.py` — CLI flow

1. Load environment variables from `.env`
2. Create `MultiServerMCPClient(SERVERS)` and fetch all tools from connected servers
3. Bind tools to `ChatOpenAI` (`gpt-5` by default)
4. Send a hardcoded prompt (edit the `prompt` variable in `main()` to change it)
5. If the model returns `tool_calls`, execute each tool and collect `ToolMessage` results
6. Send prompt + assistant message + tool results back to the model for a final answer
7. Print the final response

To use your own prompt, change this line in `client1.py`:

```python
prompt = "Draw a triangle rotating in place using the manim tool."
```

### `client2.py` — Streamlit chat flow

1. On first load, initialize the LLM, MCP client, tools, and an empty history with a system prompt
2. Render prior `HumanMessage` and final `AIMessage` bubbles (tool messages and intermediate assistant tool-call messages are hidden)
3. On user input:
   - Append `HumanMessage` to history
   - First LLM pass — model may request tools
   - If no tool calls → show reply and store it
   - If tool calls → append assistant message with `tool_calls`, run tools, append `ToolMessage`s, then a **second** LLM pass for the user-visible answer

Message ordering follows OpenAI’s tool-calling contract: assistant message with `tool_calls` must come immediately before the corresponding `ToolMessage`s.

### Architecture (high level)

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  client1/2  │────▶│ MultiServerMCP   │────▶│  MCP Server A   │
│  (LangChain)│     │ Client           │     │  (stdio/http)   │
└──────┬──────┘     └────────┬─────────┘     └─────────────────┘
       │                     │
       │                     └──────────────▶  MCP Server B, C, ...
       ▼
┌─────────────┐
│ ChatOpenAI  │  ← OPENAI_API_KEY from .env
│ (gpt-5)     │
└─────────────┘
```

---

## Customization

### Change the OpenAI model

In `client1.py` and `client2.py`:

```python
llm = ChatOpenAI(model="gpt-4o")  # or another supported model
```

### Change the system prompt (Streamlit only)

Edit `SYSTEM_PROMPT` in `client2.py`.

### Add or remove MCP servers

1. Add a new key to `SERVERS` in **both** `client1.py` and `client2.py`
2. Restart the app / re-run the script
3. Confirm the new tools appear in the `Available tools` output (`client1.py`) or work in chat (`client2.py`)

### Share server config between clients

The `SERVERS` dict is duplicated in both files today. For a single source of truth, you could move it to e.g. `mcp_config.py` and import it in both clients — that refactor is optional and not required to run the project.

---

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| `OPENAI_API_KEY` / auth errors | Ensure `.env` exists in the project root and the key is valid |
| Empty tool list | One or more servers failed to start; fix `command`/`args`/`url` paths |
| `stdio` server won’t start on Windows | Use `python` or `uv` from PATH, or set full paths; use raw strings `r"C:\..."` for paths |
| `streamable_http` connection errors | Check URL, firewall, and try `"transport": "sse"` |
| Manim server errors | Set `MANIM_EXECUTABLE` in the server’s `env` block to your `manim` binary |
| Streamlit reload issues | Stop and restart `streamlit run client2.py` after changing `SERVERS` |
| Tool call / message ordering errors | Do not reorder history in `client2.py`; assistant + `tool_calls` must precede `ToolMessage`s |

### Enable more logging

For MCP connection debugging, run with verbose HTTP logging:

```bash
# PowerShell
$env:HTTPX_LOG_LEVEL="debug"
python client1.py
```

---

## Project layout

```
mcp-client/
├── README.md           # This file
├── requirements.txt    # Pinned Python dependencies
├── client1.py          # CLI MCP + LLM demo
├── client2.py          # Streamlit MCP chat UI
└── .env                # Your secrets (create locally; do not commit)
```

---

## Key dependencies

- **langchain-mcp-adapters** — `MultiServerMCPClient`, tool binding
- **langchain-openai** — `ChatOpenAI`
- **mcp** — Model Context Protocol SDK
- **streamlit** — Web UI (`client2.py` only)
- **python-dotenv** — Load `.env`

See `requirements.txt` for full pinned versions.

---

## License

Add your license here if applicable.
