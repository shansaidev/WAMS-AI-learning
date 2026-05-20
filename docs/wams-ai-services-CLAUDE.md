# WAMS AI Services — Python
## wams-rag-service · wams-agent-service · wams-graphrag-service · wams-mcp-server

### Project
Monorepo of Python FastAPI microservices providing AI capabilities to the Java WAMS platform.
Each service is independently deployable. All services are called by Java via REST.
Python services have **read-only** access to WAMS PostgreSQL (via views only).

### Service map
```
wams-ai-services/
├── wams-rag-service/       port 8001  — warranty clause RAG + eligibility reasoning
├── wams-agent-service/     port 8002  — LangGraph claim processing workflow
├── wams-graphrag-service/  port 8003  — Neo4j GraphRAG + hybrid retrieval
├── wams-mcp-server/        port 8004  — 4 read-only MCP tools for WAMS data
└── shared/                            — test data, synthetic warranty docs
```

### Build & run (always use uv — never pip directly)
```bash
# Install dependencies
cd wams-rag-service && uv sync

# Run service locally
uv run uvicorn main:app --reload --port 8001

# Run all services
docker-compose up -d

# Tests
uv run pytest tests/ -v
uv run pytest tests/test_api.py::test_query_returns_valid_schema -v  # single test

# Type check
uv run mypy main.py --ignore-missing-imports

# Format
uv run ruff format .
uv run ruff check .
```

### Architecture rules — always follow these
- **One service = one directory.** No shared Python packages between services (shared/ is data only).
- **Package structure per service:** `api/` → `{capability}/` (rag/, agent/, graph/) → `models/` → `config/`
- `models/schemas.py` contains only Pydantic `BaseModel` classes — no LangChain imports here
- `config/settings.py` uses `pydantic-settings` with `SettingsConfigDict(env_file=".env")`
- All LLM and vector store initialisation happens in `lifespan()` — never at module import time
- FastAPI `lifespan` context manager for startup/shutdown — never `@app.on_event` (deprecated)
- Every service must expose `GET /health` returning `{"status":"ok","service":"wams-*-service"}`

### Technology decisions — never change without discussion
- **Python 3.12** minimum — use `match` statements, `type` aliases, `TypedDict` freely
- **uv** for package management — `uv add`, `uv sync`, `uv run`. Never `pip install` in this project.
- **FastAPI** for all HTTP APIs. No Flask, no Django.
- **Pydantic v2** for all models. Use `model_validate_json()` not `parse_raw()`. Use `Field(...)` everywhere.
- **LangChain 0.3+** — use `langchain_anthropic.ChatAnthropic`, not `langchain.chat_models`
- **LangGraph** for stateful multi-step agent workflows (wams-agent-service only)
- **ChromaDB** as vector store (embedded, persisted to `data/chroma_db/`)
- **sentence-transformers/all-MiniLM-L6-v2** as embedding model — local, no API cost
- **Anthropic model:** `claude-sonnet-4-20250514` primary, `claude-haiku-4-5-20251001` fallback
- **Temperature 0.0** for all warranty eligibility and claim decision LLM calls — deterministic required
- **Neo4j Aura** (cloud free tier) for knowledge graph. Driver: `neo4j` Python package.

### AI safety rules — enforce in every agent
- All LLM outputs must be validated against a Pydantic schema before returning to Java
- If JSON parse fails → retry once with stricter prompt → if still fails → return `requires_human_review=True`
- `requires_human_review=True` when `confidence < 0.6` or when `eligible` is `None`
- Agents may only query PostgreSQL via pre-approved views: `claims_summary_v`, `active_warranties_v`, `provider_performance_v`
- MCP tools: all 4 tools are read-only. Any tool that would mutate data must raise `PermissionError`.
- Every MCP tool call is logged to audit table: `{tool_name, params, result_summary, timestamp, caller_id}`
- Never pass raw customer PII (Aadhaar, PAN, full phone) to LLM API calls — mask before sending

### Pydantic model conventions
```python
# Always use Field() with description — Claude reads these as documentation
class WarrantyQueryResponse(BaseModel):
    eligible: bool | None = Field(
        default=None,
        description="True=covered, False=not covered, None=cannot determine from documents"
    )
    confidence: float = Field(ge=0.0, le=1.0, description="RAG + LLM confidence 0–1")
    clause_ref: str = Field(description="Warranty clause e.g. 'Clause 2.1'")

# Use model_validate_json() to parse LLM output — handles validation errors cleanly
try:
    result = WarrantyQueryResponse.model_validate_json(llm_raw_output)
except ValidationError:
    # retry with stricter prompt, then fallback
```

### LangChain LCEL conventions
```python
# Standard WAMS RAG chain pattern — always this shape
chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)
# format_docs must include source_file and page in every chunk header
# prompt must specify JSON-only output with exact schema in system message
```

### LangGraph conventions (wams-agent-service)
```python
# State always uses TypedDict — never dict
class ClaimState(TypedDict):
    claim_id: str
    status: str        # matches Java ClaimStatus enum exactly
    fraud_score: float | None
    eligible: bool | None
    evidence: list[str]
    requires_human: bool

# Node functions always take state and return partial state dict
def validate_claim(state: ClaimState) -> dict:
    # return only the keys you're updating
    return {"status": "VALIDATED"}

# Conditional edges use explicit route functions — no lambdas
def route_by_fraud_score(state: ClaimState) -> str:
    if state["fraud_score"] is None: return "check_eligibility"
    if state["fraud_score"] < 0.4:   return "auto_approve"
    if state["fraud_score"] < 0.7:   return "human_review"
    return "auto_reject"
```

### Coding conventions
- **Type hints everywhere** — all function signatures, all class fields
- **snake_case** for everything: files, functions, variables, modules
- **Async** route handlers in FastAPI. Use `async def` for all routes.
- **Logging:** `import logging; logger = logging.getLogger(__name__)` — never `print()`
- **No hardcoded API keys** — always from `settings` (pydantic-settings reads `.env`)
- **Docstrings** on all public functions and classes — one-line summary minimum
- **Ruff** for linting and formatting. Line length 100. Double quotes.

### Test conventions
- **pytest** + `pytest-asyncio` for async tests
- **10 standard WAMS test queries** in `shared/wams_test_data.py` — use these in every RAG test
- Target: 8/10 warranty accuracy queries correct per service
- Use `httpx.TestClient` for FastAPI endpoint tests — not requests
- Test file naming: `tests/test_{module}.py` e.g. `tests/test_rag_chain.py`

### WAMS domain language — match Java service exactly
| Use | Never use |
|-----|-----------|
| `claim_id` | ticket_id, request_id |
| `device_serial` | product_id, serial |
| `fraud_score` | risk, anomaly |
| `eligible` | approved, valid, covered |
| `clause_ref` | rule, section, article |
| `requires_human_review` | escalate, flag |
| `service_provider` | vendor, partner |

### Environment variables required
```bash
ANTHROPIC_API_KEY=sk-ant-...          # required for all services
NEO4J_URI=neo4j+s://xxx.databases.neo4j.io  # required for wams-graphrag-service
NEO4J_USER=neo4j
NEO4J_PASSWORD=...
WAMS_DB_URL=postgresql://wams:wams_secret@postgres:5432/wams_db  # read-only views
```

### Current week focus (Week 1 — 19 May 2026)
Active service: `wams-rag-service` — implement fully this week.
Skeleton only: `wams-agent-service`, `wams-graphrag-service`, `wams-mcp-server` (health endpoint only).
ChromaDB seeded with synthetic warranty data (3 brands: Samsung, LG, Voltas).
Target: 8/10 WAMS test queries return correct eligible/clause_ref.

### Docs to reference
- `@docs/WAMS_Week1_Implementation_Spec.md` — full spec including all Python code
- `@docs/WAMS_Week1_Learning_Plan.md` — theory and lab context
