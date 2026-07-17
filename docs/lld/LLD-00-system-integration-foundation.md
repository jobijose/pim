# LLD-00 — System Integration Foundation (Phase 0)

| Field | Value |
|---|---|
| Document ID | LLD-00 |
| Parent | HLD-00 System Overview |
| Version | 1.1 (adds chat-history corpus support: `rag.documents.source_type`/`meta`, chat `source_type` in contracts) |
| Status | Draft for implementation |
| Date | 2026-07-14 |
| Scope | Phase-0 binding contracts + scaffolding for all 12 components |

Verified-current stack (July 2026): pgvector Docker image `pgvector/pgvector:0.8.5-pg16` (extension floor 0.8.2 — CVE-2026-3172), SQLAlchemy 2.x async + asyncpg, Pydantic v2.13, APScheduler 3.11.x (4.0 is pre-release — do NOT use), Alembic async, structlog 25.x, MCP SDK v1.x (`mcp>=1.27,<2`), Python 3.14 native `uuid.uuid7()`, python-telegram-bot 22.8, discord.py 2.7.1, Ollama 0.12.9.

## 1. Canonical Contracts (Pydantic v2)

**DR 1.1 — Pydantic & schema versioning.** `pydantic>=2.13,<3`. Every contract carries `schema_version: int`; evolution is **additive-only** (new fields Optional with defaults; never remove/retype/rename); breaking change ⇒ new model class + `SCHEMA_MAJOR` bump. Rejected: chained V1→V2 models; external schema registry.

```python
# assistant/contracts/base.py
import uuid
from datetime import datetime, timezone
from pydantic import BaseModel, ConfigDict, Field

SCHEMA_MAJOR = 1

def _utcnow() -> datetime: return datetime.now(timezone.utc)
def new_request_id() -> uuid.UUID: return uuid.uuid7()   # Py3.14 stdlib

class Contract(BaseModel):
    model_config = ConfigDict(extra="ignore")
    schema_version: int = Field(default=SCHEMA_MAJOR, ge=1)
```

```python
# assistant/contracts/enums.py
from enum import Enum

class Channel(str, Enum):
    telegram = "telegram"; discord = "discord"; internal = "internal"

class Role(str, Enum):
    user = "user"; assistant = "assistant"; system = "system"; tool = "tool"

class Intent(str, Enum):
    search_personal = "search_personal"; task_reminder = "task_reminder"
    task_calendar = "task_calendar"; journal_log = "journal_log"
    summarize = "summarize"; mail_action = "mail_action"
    session_control = "session_control"; chitchat = "chitchat"; unknown = "unknown"

class Route(str, Enum):
    local = "local"; cloud = "cloud"

class ModelTier(str, Enum):
    slm_local = "slm_local"; cloud_fast = "cloud_fast"; cloud_deep = "cloud_deep"

class SourceType(str, Enum):          # v1.1 — RAG corpus types
    note = "note"; journal = "journal"; mail = "mail"; chat = "chat"; web = "web"
```

```python
# assistant/contracts/events.py
import uuid
from datetime import datetime
from pydantic import Field
from .base import Contract, _utcnow, new_request_id
from .enums import Channel

class Attachment(Contract):
    kind: str; ref: str
    mime: str | None = None; bytes_len: int | None = None

class Citation(Contract):
    doc_id: uuid.UUID | None = None; chunk_id: uuid.UUID | None = None
    title: str | None = None; source: str | None = None
    quote: str | None = None; start: int | None = None; end: int | None = None

class CanonicalEvent(Contract):
    msg_id: uuid.UUID = Field(default_factory=new_request_id)
    channel: Channel; user_id: str; chat_id: str
    session_hint: uuid.UUID | None = None
    text: str | None = None; voice_ref: str | None = None
    attachments: list[Attachment] = Field(default_factory=list)
    reply_to: uuid.UUID | None = None
    timestamp: datetime = Field(default_factory=_utcnow)

class OutboundMessage(Contract):
    request_id: uuid.UUID; channel: Channel; chat_id: str; text: str
    reply_to: uuid.UUID | None = None; markdown: bool = True
    citations: list[Citation] = Field(default_factory=list)
    timestamp: datetime = Field(default_factory=_utcnow)

class Transcript(Contract):
    request_id: uuid.UUID; voice_ref: str; text: str
    language: str | None = None; confidence: float | None = None
    duration_s: float | None = None
```

```python
# assistant/contracts/routing.py
import uuid
from pydantic import Field
from .base import Contract
from .enums import Intent, Route, ModelTier

class RouteRequest(Contract):
    request_id: uuid.UUID; text: str
    session_id: uuid.UUID | None = None; recent_turns: int = 0

class RouteDecision(Contract):
    request_id: uuid.UUID; intent: Intent
    entities: dict[str, object] = Field(default_factory=dict)
    route: Route; model_hint: ModelTier
    confidence: float = Field(ge=0.0, le=1.0)
    rationale: str | None = None
```

```python
# assistant/contracts/llm.py
import uuid
from pydantic import Field
from .base import Contract
from .enums import ModelTier
from .events import Citation

class LlmMessage(Contract):
    role: str; content: str

class LlmRequest(Contract):
    request_id: uuid.UUID; model_tier: ModelTier
    messages: list[LlmMessage]; system: str | None = None
    max_tokens: int = 1024; temperature: float = 0.2
    tools: list[dict] = Field(default_factory=list)
    documents: list[dict] = Field(default_factory=list)   # Citations API blocks
    cache_breakpoints: bool = True

class Usage(Contract):
    input_tokens: int = 0; output_tokens: int = 0
    cache_creation_input_tokens: int = 0    # cache write (1.25x, 5m TTL)
    cache_read_input_tokens: int = 0        # cache read (0.1x)

class LlmResponse(Contract):
    request_id: uuid.UUID; model: str; model_tier: ModelTier; text: str
    citations: list[Citation] = Field(default_factory=list)
    usage: Usage = Field(default_factory=Usage)
    stop_reason: str | None = None
    cost_estimate_usd: float | None = None
```

```python
# assistant/contracts/rag.py  (v1.1: source_type on chunks; filter vocabulary)
import uuid
from pydantic import Field
from .base import Contract
from .enums import SourceType

class RetrieveRequest(Contract):
    request_id: uuid.UUID; query: str; top_k: int = 8
    language: str | None = None
    # filter vocabulary: source_type (SourceType), participant, channel,
    # date_from, date_to, tags
    filters: dict[str, object] = Field(default_factory=dict)

class RetrievedChunk(Contract):
    chunk_id: uuid.UUID; doc_id: uuid.UUID; text: str; score: float
    source_type: SourceType | None = None            # v1.1 (additive)
    title: str | None = None; source: str | None = None
    ordinal: int | None = None
```

```python
# assistant/contracts/actions.py
import uuid
from datetime import datetime
from pydantic import Field
from .base import Contract

class CreateNote(Contract):
    request_id: uuid.UUID; vault_path: str
    title: str | None = None; body: str
    tags: list[str] = Field(default_factory=list); append: bool = False

class JournalEntry(Contract):
    request_id: uuid.UUID; entry_dt: datetime; body: str
    mood: str | None = None; tags: list[str] = Field(default_factory=list)

class CreateReminder(Contract):
    request_id: uuid.UUID; text: str; due_at: datetime
    repeat_rule: str | None = None; channel_echo: bool = True

class SummarizeRequest(Contract):
    request_id: uuid.UUID; source_kind: str           # "url"|"text"|"note"
    ref: str | None = None; text: str | None = None
    max_tokens: int = 512; language: str | None = None
```

Deferred to per-component LLDs: MCP tool argument schemas; Discord attachment coercion; voice codec negotiation; per-intent entity sub-schemas.

## 2. Shared Postgres Design

**DR 2.1 — image.** `pgvector/pgvector:0.8.5-pg16` pinned; verify `SELECT extversion FROM pg_extension WHERE extname='vector';` ≥ **0.8.2** (CVE-2026-3172 fix floor).
**DR 2.2 — driver/pool.** SQLAlchemy 2.x async + **asyncpg**; `pool_size=5, max_overflow=2, pool_pre_ping=True, pool_recycle=1800` (2-core host, no external pooler). Rejected: psycopg3 (only preferred behind PgBouncer), raw asyncpg (loses Alembic).
**DR 2.3 — UUIDv7.** App-side `uuid.uuid7()` into native `uuid` columns (pg16 has no `uuidv7()`; that's pg18).

```sql
-- migration 0001_initial (excerpt)
CREATE EXTENSION IF NOT EXISTS vector;
CREATE SCHEMA IF NOT EXISTS core; CREATE SCHEMA IF NOT EXISTS rag;
CREATE SCHEMA IF NOT EXISTS jobs; CREATE SCHEMA IF NOT EXISTS memory;

CREATE TABLE core.sessions (
    id uuid PRIMARY KEY, user_id text NOT NULL, channel text NOT NULL,
    status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','archived')),
    summary text, created_at timestamptz NOT NULL DEFAULT now(),
    archived_at timestamptz
);
CREATE INDEX ix_sessions_user_active ON core.sessions (user_id, status);

CREATE TABLE core.messages (
    id uuid PRIMARY KEY,
    session_id uuid NOT NULL REFERENCES core.sessions(id) ON DELETE CASCADE,
    request_id uuid,
    role text NOT NULL CHECK (role IN ('user','assistant','system','tool')),
    content text NOT NULL,
    tokens_in integer NOT NULL DEFAULT 0, tokens_out integer NOT NULL DEFAULT 0,
    created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ix_messages_session_time ON core.messages (session_id, created_at);

CREATE TABLE core.session_state (
    request_id uuid PRIMARY KEY,
    session_id uuid NOT NULL REFERENCES core.sessions(id) ON DELETE CASCADE,
    state text NOT NULL CHECK (state IN ('RECEIVED','ROUTED','CONTEXT_ASSEMBLED',
        'EXECUTING','AWAITING_CONFIRMATION','RESPONDED','FAILED')),
    state_data jsonb NOT NULL DEFAULT '{}'::jsonb,
    idempotency_key text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    UNIQUE (idempotency_key)
);
CREATE INDEX ix_session_state_nonterminal ON core.session_state (state)
    WHERE state NOT IN ('RESPONDED','FAILED');
CREATE INDEX ix_session_state_session ON core.session_state (session_id);

CREATE TABLE core.llm_usage (
    id uuid PRIMARY KEY, request_id uuid NOT NULL,
    session_id uuid REFERENCES core.sessions(id) ON DELETE SET NULL,
    model text NOT NULL, intent text,
    tokens_in integer NOT NULL DEFAULT 0, tokens_out integer NOT NULL DEFAULT 0,
    cache_read_input_tokens integer NOT NULL DEFAULT 0,
    cache_creation_input_tokens integer NOT NULL DEFAULT 0,
    cost_estimate_usd numeric(10,6),
    created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ix_llm_usage_time ON core.llm_usage (created_at);
CREATE INDEX ix_llm_usage_request ON core.llm_usage (request_id);
```

```sql
-- rag schema (v1.1). Corpora (FR1): notes vault, journals, mail archive, chat history.
-- Chat corpus sources (Phase 4; schema supports from day one):
--  (a) assistant conversations, continuously ingested from core.messages
--      (core.messages stays canonical; rag holds derived conversation-window
--      chunks; source = 'chat://assistant/<session_id>/<window_ordinal>')
--  (b) imported chat exports (Telegram JSON, WhatsApp .txt, Discord logs)
--      via import drop-folder; source = 'chat://import/<file>#<window>'
CREATE TABLE rag.documents (
    id uuid PRIMARY KEY,
    source text NOT NULL,                 -- vault path, URL, or chat:// URI
    source_type text NOT NULL DEFAULT 'note'
        CHECK (source_type IN ('note','journal','mail','chat','web')),
    title text, language text, content_hash text NOT NULL,
    meta jsonb NOT NULL DEFAULT '{}'::jsonb,
        -- chat docs: {"channel":"telegram","participants":[...],
        --             "started_at":..., "ended_at":...}
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    UNIQUE (source)
);
CREATE INDEX ix_documents_source_type ON rag.documents (source_type);

CREATE TABLE rag.chunks (
    id uuid PRIMARY KEY,
    doc_id uuid NOT NULL REFERENCES rag.documents(id) ON DELETE CASCADE,
    ordinal integer NOT NULL, text text NOT NULL, language text,
    embedding vector(1024) NOT NULL,      -- bge-m3
    created_at timestamptz NOT NULL DEFAULT now(),
    UNIQUE (doc_id, ordinal)
);
CREATE INDEX ix_chunks_embedding_hnsw
    ON rag.chunks USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 128);
```

**DR 2.4 — HNSW.** `m=16, ef_construction=128`, cosine; session `hnsw.ef_search=40` default, ~100 for cited queries. `halfvec(1024)` deferred as a scale lever (RAG LLD).
**DR 2.5 — APScheduler.** Pin **3.11.x** (`apscheduler>=3.11,<4`) + `SQLAlchemyJobStore(tableschema="jobs")`; 4.0 is pre-release with unstable schema and no 3.x migration path. APScheduler owns its `jobs.apscheduler_jobs` DDL — excluded from Alembic.

```sql
-- memory schema: app-owned Phase-4 metadata. mem0 (Phase 4) writes its own
-- table into `public` (no schema option): <collection>(id UUID, vector vector(N),
-- payload JSONB) + <collection>_hnsw_idx. Configure collection_name='mem0_memories'
-- and embedding_model_dims=1024 (bge-m3); mem0 default dims is 1536 — must override.
CREATE TABLE memory.notes (
    id uuid PRIMARY KEY,
    session_id uuid REFERENCES core.sessions(id) ON DELETE SET NULL,
    kind text NOT NULL,               -- 'fact' | 'preference' | 'summary'
    content text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
);
```

**Alembic.** Async template; `MetaData(naming_convention=...)` fixed (ix/uq/ck/fk/pk patterns); file template `%%(year)d%%(month).2d%%(day).2d_%%(rev)s_%%(slug)s`; `include_object` excludes schema `jobs` and all `public` tables. Per-component LLDs append linear autogenerate revisions; never edit `0001_initial`.

## 3. Request Lifecycle State Machine

States: `RECEIVED → ROUTED → CONTEXT_ASSEMBLED → EXECUTING → (AWAITING_CONFIRMATION) → RESPONDED`; `FAILED` from any non-terminal. Transitions:

| From | To | Trigger |
|---|---|---|
| RECEIVED | ROUTED / FAILED | RouteDecision / validation error |
| ROUTED | CONTEXT_ASSEMBLED / FAILED | context gathered / error |
| CONTEXT_ASSEMBLED | EXECUTING | handler dispatched |
| EXECUTING | AWAITING_CONFIRMATION / RESPONDED / FAILED | confirm needed / reply sent / error after retries |
| AWAITING_CONFIRMATION | EXECUTING / FAILED | user confirms / cancel or timeout |

Persistence: one transactional `UPDATE core.session_state ...` per transition; the RESPONDED transition commits the assistant `core.messages` row in the same transaction.

Idempotency: `request_id = uuid7()` at RECEIVED; action keys `f"{request_id}:{action}:{sha1(canonical_args)[:12]}"` checked before any external side effect.

Resume-after-crash: startup scan via `ix_session_state_nonterminal`, time-ordered by UUIDv7; `RECEIVED|ROUTED|CONTEXT_ASSEMBLED` → re-run from RECEIVED (no side effects yet); `EXECUTING` → re-run handler (side effects key-guarded); `AWAITING_CONFIRMATION` → re-prompt, never auto-execute.

Single-writer per session: per-session `asyncio.Lock` + FIFO queue for events arriving during EXECUTING; `session_control` intents preempt.

## 4. Docker Compose Skeleton

**DR 4.1 — Ollama CPU tuning.** `OLLAMA_NUM_PARALLEL=1`, `OLLAMA_MAX_LOADED_MODELS=1` (8 GB) / `2` (64 GB), `OLLAMA_KEEP_ALIVE=30m`, `OLLAMA_FLASH_ATTENTION=1`. Required RAM scales with parallelism × context; constrained boxes start at 1/1.

```yaml
name: assistant
x-logging: &default-logging
  driver: json-file
  options: { max-size: "10m", max-file: "3" }

services:
  postgres:
    image: pgvector/pgvector:0.8.5-pg16
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${PG_USER}
      POSTGRES_PASSWORD: ${PG_PASSWORD}
      POSTGRES_DB: ${PG_DB}
    volumes: [ pgdata:/var/lib/postgresql/data ]
    ports: [ "127.0.0.1:5432:5432" ]      # loopback only
    shm_size: "256mb"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${PG_USER} -d ${PG_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    mem_limit: 2g      # 64GB profile: 8g
    cpus: 1.0          # 64GB profile: 2.0
    logging: *default-logging

  ollama:
    image: ollama/ollama:0.12.9
    restart: unless-stopped
    environment:
      OLLAMA_HOST: 0.0.0.0:11434
      OLLAMA_KEEP_ALIVE: "30m"
      OLLAMA_NUM_PARALLEL: "1"
      OLLAMA_MAX_LOADED_MODELS: "1"       # 64GB: "2"
      OLLAMA_FLASH_ATTENTION: "1"
    volumes: [ ollama:/root/.ollama ]
    ports: [ "127.0.0.1:11434:11434" ]
    healthcheck:
      test: ["CMD", "ollama", "list"]
      interval: 30s
      timeout: 10s
      retries: 3
    mem_limit: 4g      # 64GB: 16g
    cpus: 2.0          # 64GB: 4.0
    logging: *default-logging

  orchestrator:
    build: { context: ., dockerfile: Dockerfile }
    restart: unless-stopped
    depends_on:
      postgres: { condition: service_healthy }
      ollama: { condition: service_started }
    env_file: .env
    environment:
      DATABASE_URL: postgresql+asyncpg://${PG_USER}:${PG_PASSWORD}@postgres:5432/${PG_DB}
      OLLAMA_BASE_URL: http://ollama:11434
    secrets: [ telegram_token, anthropic_key ]
    healthcheck:
      test: ["CMD", "python", "-m", "assistant.healthcheck"]
      interval: 30s
      timeout: 10s
      retries: 3
    mem_limit: 1g      # 64GB: 4g
    cpus: 1.0          # 64GB: 2.0
    logging: *default-logging

  # --- Phase 2/3 placeholders (activated by their LLDs) ---
  # mcp-mail: { ... }   # radicale: { ... }   # ntfy: { ... }   # stt: { ... }

volumes: { pgdata: {}, ollama: {} }
networks:
  default: { name: assistant_net }
secrets:
  telegram_token: { file: ./secrets/telegram_token }
  anthropic_key:  { file: ./secrets/anthropic_key }
```

No published WAN ports anywhere; orchestrator publishes nothing (Telegram long-polling).

## 5. Configuration & Secrets Layout

```
assistant-project/
├── docker-compose.yml / Dockerfile / pyproject.toml / alembic.ini
├── .env                      # non-secret config (.env.example committed)
├── secrets/                  # gitignored Docker secret files
├── config/
│   ├── model_tiers.yaml      # tier -> model id + pricing + limits
│   ├── routing.yaml          # thresholds, intent->route rules
│   ├── egress.yaml           # egress/redaction policy
│   ├── prompts/{router,synth}.yaml
│   └── templates/
├── migrations/               # alembic
├── src/assistant/
│   ├── settings.py contracts/ db/ orchestrator/ interfaces/
│   ├── channels/ llm/ rag/ logging.py healthcheck.py
└── tests/{conftest.py, contract/, smoke/}
```

Secrets (Docker secrets, never committed): telegram_token, anthropic_key, PG_PASSWORD, future mail creds. Config: everything else. Precedence: env vars → `/run/secrets` files → `.env` → defaults. YAML packs are data loaded by owning components.

```python
# src/assistant/settings.py
from pathlib import Path
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict

def _read_secret(name: str) -> str | None:
    p = Path("/run/secrets") / name
    return p.read_text().strip() if p.exists() else None

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    database_url: str
    ollama_base_url: str = "http://ollama:11434"
    slm_model: str = "llama3.2:3b"
    embed_model: str = "bge-m3"
    log_level: str = "INFO"
    config_dir: Path = Path("config")
    telegram_token: str = Field(default_factory=lambda: _read_secret("telegram_token") or "")
    anthropic_key: str = Field(default_factory=lambda: _read_secret("anthropic_key") or "")

settings = Settings()
```

## 6. Inter-Component API Contracts

Phase 0/1: everything in-process behind ABCs; MCP servers appear in Phase 2 (calendar, reminders, mail, URL fetch) via the official MCP client over stdio. RAG stays an in-process library.
**DR 6.1 — MCP pin.** `mcp>=1.27,<2` (v2 is pre-release).
**DR 6.2 — logging.** structlog 25.x + contextvars + orjson JSONRenderer + BytesLoggerFactory.

```python
# src/assistant/interfaces/protocols.py
from abc import ABC, abstractmethod
from typing import Protocol, runtime_checkable
from assistant.contracts.events import CanonicalEvent, OutboundMessage, Transcript
from assistant.contracts.routing import RouteRequest, RouteDecision
from assistant.contracts.llm import LlmRequest, LlmResponse
from assistant.contracts.rag import RetrieveRequest, RetrievedChunk

class ChannelAdapter(ABC):
    name: str
    @abstractmethod
    async def start(self) -> None: ...
    @abstractmethod
    async def stop(self) -> None: ...
    @abstractmethod
    async def to_canonical(self, raw: object) -> CanonicalEvent: ...
    @abstractmethod
    async def send(self, msg: OutboundMessage) -> None: ...

class SttEngine(ABC):
    @abstractmethod
    async def transcribe(self, voice_ref: str) -> Transcript: ...

class Router(ABC):
    @abstractmethod
    async def route(self, req: RouteRequest) -> RouteDecision: ...

class LlmClient(ABC):
    @abstractmethod
    async def complete(self, req: LlmRequest) -> LlmResponse: ...

@runtime_checkable
class VectorStore(Protocol):
    async def query(self, req: RetrieveRequest) -> list[RetrievedChunk]: ...
    async def upsert(self, chunks: list[RetrievedChunk]) -> None: ...

@runtime_checkable
class MemoryProvider(Protocol):
    async def recall(self, session_id, query: str, k: int) -> list[str]: ...
    async def remember(self, session_id, content: str, kind: str) -> None: ...

class Notifier(ABC):
    @abstractmethod
    async def notify(self, user_id: str, text: str) -> None: ...
```

```python
# src/assistant/registry.py — explicit DI container, no framework
from dataclasses import dataclass
from assistant.interfaces.protocols import *

@dataclass
class Services:
    router: Router
    llm_fast: LlmClient
    llm_deep: LlmClient
    vectors: VectorStore
    memory: MemoryProvider | None
    notifier: Notifier
    channels: dict[str, ChannelAdapter]
    stt: SttEngine | None = None
```

```python
# src/assistant/errors.py
class AssistantError(Exception): ...
class TransientError(AssistantError):    # retry 3x, backoff 1s/2s/4s
    retryable = True
class PermanentError(AssistantError):    # -> FAILED immediately
    retryable = False
class UserFacingError(AssistantError):   # send user_message, mark RESPONDED
    def __init__(self, user_message: str):
        super().__init__(user_message); self.user_message = user_message
```

Logging contract: `request_id` (UUIDv7) is the correlation key, bound via `structlog.contextvars.bind_contextvars(request_id=..., session_id=..., channel=...)`. INFO = lifecycle transitions + one line per LLM call with usage; WARNING = retries/degraded; ERROR = FAILED with exc_info.

## 7. Testing & Validation Scaffold

**DR 7.1 — fixtures.** `testcontainers[postgres]` with the pinned pgvector image (session-scoped container, function-scoped rollback); `pytest-postgresql`/SQLite rejected (no pgvector). `docker_available` guard skips container tests without Docker.

Contract tests: one shared suite per interface; every implementation (each ChannelAdapter, LlmClient, VectorStore) parametrizes through the same suite before adding its own.

Workflow (solo dev, CI-less): `make test` (unit+contract), `make test-int` (containers), `make migrate`, `make smoke`; pre-commit runs ruff + fast subset.

## 8. Phase-0 Acceptance

1. `docker compose up` healthy beside Immich+Plex at 8 GB (degraded) and comfortably at 64 GB.
2. `alembic upgrade head` clean on fresh volume; downgrade/upgrade round-trips.
3. Schemas core/rag/jobs/memory exist; `vector` extversion ≥ 0.8.2; `rag.chunks.embedding vector(1024)` + HNSW index; `rag.documents.source_type` + `meta` present (v1.1).
4. Session survives restart; injected non-terminal `session_state` row resumes to terminal without duplicate side effects.
5. Walking-skeleton smoke: internal `CanonicalEvent` → orchestrator stub → echo `OutboundMessage` → both turns + RESPONDED state persisted; `request_id` correlates across all log lines.
6. JSON logs carry request_id/session_id; `core.llm_usage` writes a row per stubbed call.
7. All contract suites green; testcontainers integration green.

Checklist: pinned deps (`pydantic>=2.13,<3`, `sqlalchemy[asyncio]>=2.0,<2.1`, `asyncpg`, `alembic`, `apscheduler>=3.11,<4`, `structlog`, `orjson`, `mcp>=1.27,<2`, `python-telegram-bot>=22,<23`); `docker compose config` valid, loopback-only ports; healthchecks green; `0001_initial` applied with `include_object` exclusions; contracts round-trip; resume verified; smoke green.

## Caveats

- pgvector image-vs-extension version discrepancy: treat extension 0.8.2 as the security floor; verify `extversion` in the pulled image.
- APScheduler 4.0 stabilizing later is a separate migration decision (no auto-import from 3.x stores).
- Re-evaluate the `mcp<2` pin when v2 stabilizes — don't auto-adopt.
- Compose limits are starting points; validate against real Immich/Plex load.
- `uuid.uuid7()` needs Python 3.14; otherwise use a pg-sort-compatible UUIDv7 lib (`uuid6`, `edwh-uuid7` — not the `uuid7` package).
- mem0's `public`-schema table is external to our migrations; collection `mem0_memories`, dims 1024.

## Change Log

| Version | Change |
|---|---|
| 1.0 | Initial Phase-0 foundation |
| 1.1 | Chat-history corpus support: `rag.documents.source_type` CHECK now includes `chat`; added `meta jsonb` + `ix_documents_source_type`; `SourceType` enum + `RetrievedChunk.source_type`; documented chat:// source URIs and both chat ingestion paths (core.messages continuous + export imports); mail archive confirmed in scope |
