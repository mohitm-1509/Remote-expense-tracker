# Expense Tracker MCP Server

A remote **Model Context Protocol (MCP)** server that gives any MCP-compatible AI client (Claude, Cursor, Windsurf, etc.) the ability to track personal expenses through natural language.

Built with [FastMCP](https://github.com/jlowin/fastmcp) and deployed as an HTTP transport server — no local install required by the client.

---

## Why This Exists

MCP is the emerging open standard for connecting AI models to external tools and data sources. This project demonstrates:

- **End-to-end MCP server development** — tool registration, resource exposure, async database operations
- **Remote deployment** — HTTP transport so any MCP client connects over the network, not just locally via stdio
- **Production patterns** — async SQLite with WAL mode, structured error handling, graceful fallbacks

> This is a portfolio project. The server is live and publicly accessible — try it out.

---

## Architecture

```
MCP Client (Claude, Cursor, etc.)
        │
        │  HTTP (Streamable HTTP / SSE)
        ▼
┌─────────────────────────┐
│   FastMCP Server        │
│   (expense_tracker)     │
│                         │
│  ┌───────────────────┐  │
│  │  Tools            │  │
│  │  • add_expense    │  │
│  │  • list_expenses  │  │
│  │  • summarize      │  │
│  └───────────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │  Resources        │  │
│  │  • categories     │  │
│  └───────────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │  SQLite (async)   │  │
│  │  WAL mode         │  │
│  └───────────────────┘  │
└─────────────────────────┘
```

---

## Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `add_expense` | Log a new expense | `date`, `amount`, `category`, `subcategory?`, `note?` |
| `list_expenses` | Query expenses in a date range | `start_date`, `end_date` |
| `summarize` | Aggregate totals by category | `start_date`, `end_date`, `category?` |

## Resources

| URI | Type | Description |
|-----|------|-------------|
| `expense:///categories` | `application/json` | Hierarchical category taxonomy (20 categories, 100+ subcategories) |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| MCP Framework | [FastMCP](https://github.com/jlowin/fastmcp) v4.2+ |
| Transport | HTTP (Streamable HTTP / SSE) |
| Language | Python 3.12+ |
| Database | SQLite via `aiosqlite` (async, WAL mode) |
| Package Manager | [uv](https://docs.astral.sh/uv/) |

---

## Quickstart

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager

### Run Locally

```bash
# Clone
git clone https://github.com/mohitm-1509/Remote-expense-tracker.git
cd Remote-expense-tracker

# Install dependencies
uv sync

# Start the server (HTTP on port 8000)
uv run python src/expense_tracker_mcp_server/main.py
```

The server starts at `http://0.0.0.0:8000`.

### Use the Hosted Server

The server is publicly deployed — no setup needed:

```
https://expense-tracker-stellium.fastmcp.app/mcp
```

### Connect from Claude Desktop

Add this to your Claude Desktop MCP config (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "expense-tracker": {
      "url": "https://expense-tracker-stellium.fastmcp.app/mcp"
    }
  }
}
```

### Connect from Cursor / Windsurf

Point your MCP client config to `https://expense-tracker-stellium.fastmcp.app/mcp` with HTTP transport.

---

## Usage Examples

Once connected, the AI client can handle requests like:

```
"Add an expense of £30 for a cab to London on 11th December"
"List all my expenses from last week"
"Summarise my spending by category for December"
```

The server handles structured extraction, validation, and storage — the client just talks naturally.

---

## Project Structure

```
Remote-expense-tracker/
├── src/
│   └── expense_tracker_mcp_server/
│       ├── main.py              # Server: tools, resources, DB init
│       ├── categories.json      # 20-category taxonomy
│       └── __init__.py
├── pyproject.toml               # Project metadata & dependencies
├── uv.lock                      # Lockfile
└── README.md
```

---

## Key Design Decisions

1. **Async database access** — `aiosqlite` keeps the event loop unblocked during DB operations, critical for a server handling concurrent MCP requests.
2. **WAL journal mode** — Enables concurrent reads while a write is in progress; better throughput than the default rollback journal.
3. **HTTP transport** — Makes the server network-accessible. Any MCP client can connect remotely without installing anything locally.
4. **Fallback categories** — If `categories.json` is missing at runtime, the resource returns a sensible default set rather than failing.
5. **Temp directory for DB** — Ensures write access in containerised / read-only deployment environments.

---

## License

MIT
