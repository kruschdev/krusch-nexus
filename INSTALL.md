# Install `krusch-nexus`

These are instructions for a coding agent (Claude Code, Codex, Cursor, Windsurf, or Antigravity) that a person asked to install and configure `krusch-nexus` on their machine.

`krusch-nexus` (`v0.2.6`) is an air-gapped Python `>= 3.11` universal document ingestion engine and citation spine. It supports **Zero-Config Library Mode** (`parse_file`, `parse_and_chunk_file`, `chunk_document_pages`, `format_citation`) with zero database or Docker containers required, as well as a full service pipeline providing Poppler TSV layout-true bounding boxes, selective Tesseract OCR fallback, Authority Pack YAML export (`nexus export-pack`), deterministic Table of Contents trees (`nexus tree`), FastMCP tools (`nexus-mcp`), and hybrid PostgreSQL + `pgvector` retrieval.

## 1. Check Prerequisites First (All at Once)

Run a single read-only check before making any changes:

```bash
id -u
python3 --version 2>/dev/null || echo "MISSING: python3"
python3 -m venv --help >/dev/null 2>&1 || echo "MISSING: python3-venv"
git --version 2>/dev/null || echo "MISSING: git"
pdftotext -v 2>/dev/null | head -n 1 || echo "OPTIONAL_MISSING: poppler-utils"
tesseract --version 2>/dev/null | head -n 1 || echo "OPTIONAL_MISSING: tesseract-ocr"
docker compose version 2>/dev/null || echo "OPTIONAL_MISSING: docker-compose"
ollama --version 2>/dev/null || echo "OPTIONAL_MISSING: ollama"
```

Evaluate the results:
1. **User check**: If `id -u` prints `0` (`root`), stop and ask the person to run you under a standard non-root user account.
2. **Python `>= 3.11` with `venv` (Required)**: `pyproject.toml` requires Python `3.11` or newer. If `python3` is missing, older than `3.11`, or lacks `venv`, ask the person before installing Python `3.11+` (`uv python install 3.12`, `pyenv`, `brew`, or OS packages).
3. **Poppler & Tesseract (Optional Host Binaries for PDF Layout & Scanned OCR)**: Plain text, Markdown, CSV, HTML, DOCX, and EML parsing work with zero system binaries. Digital PDF layout extraction uses `pdftotext`, `pdftoppm`, and `pdfinfo` (`poppler-utils` on Debian/Ubuntu or `brew install poppler` on macOS), and scanned image PDF fallback uses `tesseract` (`tesseract-ocr` + `tesseract-ocr-eng` or `brew install tesseract`). Ask the person before running any system package manager command.
4. **Docker & Ollama (Optional)**: Neither is required for Mode A (Zero-Config Library Mode, local SQLite CLI/MCP, and offline `pytest` verification). Only use Docker or PostgreSQL + Ollama (`snowflake-arctic-embed2`, `1024d`) when setting up Mode B.

## 2. Choose the Right Setup Mode

- **Mode A: Zero-Docker Python `.venv` Library Mode + `pytest` Verification (Recommended Default)**: Installs `krusch-nexus` into an isolated `.venv`, verifies `parse_file`, `chunk_document_pages`, and `format_citation` with zero database or daemon dependencies, and runs the `206`-test `pytest` suite.
- **Mode B: Full Service Stack (Docker Compose or Local FastAPI + Streamlit UI + PostgreSQL/`pgvector` + Ollama)**: Runs the persistent hybrid ingestion API (`:8000` in Docker Compose or `:8001` standalone), optional Streamlit workspace UI (`:8502`), background watch worker (`krusch_nexus.daemon`), and SSE/stdio FastMCP server (`:8002`).

## 3. Install & Verify

### Mode A: Zero-Docker Python `.venv` Library Mode & Offline Verification (Default)

Check `pwd` first so you clone into an appropriate directory (for example, `$HOME/src/krusch-nexus` if `pwd` is `$HOME`):

```bash
git clone https://github.com/kruschdev/krusch-nexus.git
cd krusch-nexus
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -e ".[dev]"
```

*(Note on `pyproject.toml` extras: `.[dev]` installs all parser, FastAPI, SQLAlchemy/`pgvector`, `mcp`, `pytest`, `ruff`, and `mypy` packages. If the person strictly wants minimal zero-DB document parsing only, install `-e ".[parse-only]"` instead; if they want local neural cross-encoder reranking via `mixedbread-ai/mxbai-rerank-large-v2`, add `-e ".[reranker]"`.)*

Verify **Zero-Config Library Mode** (`parse_file`, `chunk_document_pages`, and `format_citation` with zero database or network calls):

```bash
.venv/bin/python -c '
from krusch_nexus import parse_file, chunk_document_pages, format_citation, Citation
res = parse_file("tests/fixtures/municipal_code.txt")
chunks = chunk_document_pages(res.pages, "municipal_code.txt", "demo_hash")
cit = format_citation(Citation(document="municipal_code.txt", page=1, section=chunks[0].header))
print(f"OK: pages={len(res.pages)} chunks={len(chunks)} sample_citation={cit}")
'
```

Run the automated test suite (`206` tests):

```bash
.venv/bin/pytest tests/ -q
```

### Mode B: Full Service Stack (Docker Compose or Local PostgreSQL + `pgvector` + Ollama)

Only run Mode B if the person requested the full persistent hybrid search server, Docker stack, or Streamlit workspace UI.

#### Option B1: Docker Compose Stack (PostgreSQL + `pgvector` + FastAPI `:8000` + SSE MCP `:8002`)

Check free ports first (`ss -ltnp 2>/dev/null | grep -E ':(8000|8002|5432)\b' || true`):

```bash
cd krusch-nexus
[ -f .env ] || cp .env.example .env
```

Before starting containers, ensure `POSTGRES_USER`, `POSTGRES_PASSWORD` (replace `replace_with_secure_password` with a fresh random secret), and `POSTGRES_DB` (default `krusch_nexus_db` or `postgres`) are set in `.env`. If local Ollama is running on the host, pull the embedding model and align `OLLAMA_EMBED_MODEL`:

```bash
ollama pull snowflake-arctic-embed2
```

Launch the stack and verify health:

```bash
docker compose up --build -d
curl -fsS http://127.0.0.1:8000/health
```

*(For a self-contained zero-Postgres container smoke test, run `docker compose --profile demo up --build`.)*

#### Option B2: Standalone `.venv` Service Stack (`:8001` FastAPI + `:8502` Streamlit UI)

When running directly from `.venv` alongside other local services (or when `:8000` is already bound), run FastAPI on `127.0.0.1:8001` and the optional Streamlit workspace UI (`src/frontend/app.py`) on `127.0.0.1:8502`:

```bash
# Optional: install Streamlit UI dependencies inside .venv
.venv/bin/pip install streamlit pandas

# Check Poppler, Tesseract, database, and Ollama readiness
.venv/bin/nexus doctor

# Terminal 1: FastAPI ingestion & hybrid search API on :8001
.venv/bin/uvicorn krusch_nexus.api:app --host 127.0.0.1 --port 8001

# Terminal 2: Optional Streamlit workspace UI on :8502
BACKEND_URL=http://127.0.0.1:8001 .venv/bin/streamlit run src/frontend/app.py --server.address 127.0.0.1 --server.port 8502
```

## 4. Connect to the Person's Coding Agent / IDE

`krusch-nexus` includes a native FastMCP server (`nexus-mcp` or `python -m krusch_nexus.mcp`) exposing canonical workspace, ingestion, hybrid search, document tree (`nexus_get_document_tree`), and operator-gated maintenance tools over stdio (or SSE on `http://127.0.0.1:8002/sse`).

For zero-Postgres local workstation usage, point `DATABASE_URL` at a local SQLite file under `$HOME/.krusch-nexus/nexus.db` (and set `NEXUS_EMBED_BACKEND=dummy` if Ollama is not installed, or `OLLAMA_BASE_URL=http://127.0.0.1:11434` when using local Ollama). For PostgreSQL + `pgvector`, pass the person's `postgresql://...` `DATABASE_URL` instead.

```bash
mkdir -p "$HOME/.krusch-nexus"
```

Merge the `krusch-nexus` server entry into the person's active IDE config without removing existing MCP servers:

- **Claude Code CLI**:
  ```bash
  claude mcp add krusch-nexus \
    -e DATABASE_URL="sqlite:///$HOME/.krusch-nexus/nexus.db" \
    -- "$(pwd)/.venv/bin/nexus-mcp"
  ```

- **Cursor (`~/.cursor/mcp.json`), Windsurf (`~/.codeium/windsurf/mcp_config.json`), or Antigravity (`~/.gemini/antigravity/mcp_config.json`)**:
  *(Substitute `/Users/you` and `/absolute/path/to/krusch-nexus` with the expanded paths from `echo "$HOME"` and `pwd`.)*
  ```json
  {
    "mcpServers": {
      "krusch-nexus": {
        "command": "/absolute/path/to/krusch-nexus/.venv/bin/nexus-mcp",
        "env": {
          "DATABASE_URL": "sqlite:////Users/you/.krusch-nexus/nexus.db",
          "OLLAMA_BASE_URL": "http://127.0.0.1:11434"
        }
      }
    }
  }
  ```

- **Codex (`~/.codex/config.toml`)**:
  ```toml
  [mcp_servers.krusch-nexus]
  command = "/absolute/path/to/krusch-nexus/.venv/bin/nexus-mcp"

  [mcp_servers.krusch-nexus.env]
  DATABASE_URL = "sqlite:////Users/you/.krusch-nexus/nexus.db"
  OLLAMA_BASE_URL = "http://127.0.0.1:11434"
  ```

## Never

- **Never run global `pip install` or `sudo pip`**: always install inside `.venv` (`python3 -m venv .venv && .venv/bin/pip install ...`).
- **Never run `nexus`, `uvicorn`, or `pytest` as `root` or with `sudo`**.
- **Never set `ALLOW_CLOUD=1` or configure external cloud backends** unless the person explicitly asks for cloud retrieval and supplies their own credentials (`ALLOW_CLOUD` defaults to `0` so documents stay 100% air-gapped).
- **Never overwrite an existing `.env` file or wipe existing entries in an IDE MCP config file**; read, parse, and merge only the `krusch-nexus` key.
- **Never leave placeholder passwords** (`replace_with_secure_password`) in `.env` when starting PostgreSQL containers.

## Tell the Person After

Share a concise status report:
1. **Setup mode & `.venv` location**: Confirm whether `krusch-nexus` is configured in Mode A (Zero-Docker Library / local SQLite mode) or Mode B (Docker Compose `:8000`/`:8002` or standalone `:8001`/`:8502`).
2. **System binary status**: Note whether optional `poppler-utils` (`pdftotext`) and `tesseract-ocr` were detected on `PATH` for PDF layout and scanned OCR extraction.
3. **Verification results**: Report the Zero-Config Library Mode smoke test and `.venv/bin/pytest tests/ -q` pass count (`206` tests).
4. **Configured IDEs & next prompt**: List any MCP config files updated and suggest testing with: `"Call nexus_list_workspaces or parse a local document with krusch_nexus to verify the citation spine."`
