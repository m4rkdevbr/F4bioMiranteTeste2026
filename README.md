<div align="center">

# PL/pgSQL → Python AI Modernizer

**A hybrid LangGraph pipeline that turns legacy PostgreSQL stored procedures into typed, validated, async Python, and proves the result behaves like the original.**

[![CI](https://github.com/m4rkdevbr/plpgsql-to-python-ai-modernizer/actions/workflows/ci.yml/badge.svg)](https://github.com/m4rkdevbr/plpgsql-to-python-ai-modernizer/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12%20%E2%86%92%203.14-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-orchestration-1C3C3C)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-tracing-0A0A0A)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[How it works](#how-it-works) · [Results](#results) · [Quick start](#quick-start) · [API](#api) · [Design decisions](#design-decisions) · [Português](README.pt-BR.md)

</div>

---

## The problem

Banks, governments and ERPs still run critical business rules inside thousands of PL/pgSQL procedures. Rewriting them by hand is slow and risky. Asking an LLM to "translate this file" is fast but untrustworthy: it hallucinates, drops transactions, and turns set-based SQL into N+1 loops.

## The approach

This project treats the LLM as **one step** in a deterministic pipeline, never as the whole solution:

1. **Parse** the procedure into an intermediate representation (IR) with `sqlglot` plus a PL/pgSQL parser.
2. **Analyze** it deterministically: parameters, cursors, `FOR UPDATE` locks, exception blocks, and the risks they carry.
3. **Generate** Python with an LLM that receives the structured IR and risk hints, not the raw SQL.
4. **Validate** the output with `ast.parse`, `ruff` and metrics, retrying once on syntax failure.
5. **Persist** every run, successful or not, with its full report.
6. **Prove** behavioral equivalence: legacy procedure and modern Python run against the same Postgres schema and must produce the same rows.

## Before → after

<table>
<tr><th>Legacy PL/pgSQL</th><th>Generated Python (async, typed, parameterized)</th></tr>
<tr><td>

```sql
CREATE OR REPLACE FUNCTION
  fn_saldo_cliente(p_cliente_id BIGINT)
RETURNS NUMERIC(18,2)
LANGUAGE plpgsql AS $$
DECLARE
  v_total NUMERIC(18,2);
BEGIN
  SELECT COALESCE(SUM(saldo), 0)
    INTO v_total
    FROM contas
   WHERE cliente_id = p_cliente_id
     AND status = 'ATIVA';
  RETURN v_total;
END; $$;
```

</td><td>

```python
async def fn_saldo_cliente(
    p_cliente_id: int, session: AsyncSession
) -> Decimal:
    """Total balance of the client's active accounts."""
    sql = text("""
        SELECT COALESCE(SUM(saldo), 0)
        FROM contas
        WHERE cliente_id = :cliente_id
          AND status = :status
    """)
    result = await session.execute(
        sql, {"cliente_id": p_cliente_id, "status": "ATIVA"}
    )
    total = result.scalar()
    return Decimal(total) if total is not None else Decimal("0")
```

</td></tr>
</table>

All five generated modules live in [`fixtures/output/`](fixtures/output), each with a JSON report of the run.

## How it works

```mermaid
flowchart LR
  Client[HTTP client] --> CLI[LangGraph CLI server]
  CLI --> Routes[FastAPI custom routes]
  Routes --> Graph[Modernization graph]
  subgraph nodes [LangGraph nodes]
    P[parsing]
    S[semantic analysis]
    G[generation · LLM]
    V[validation]
    Pers[persist]
  end
  Graph --> P --> S --> G --> V
  V -->|AST fails once| G
  V --> Pers
  Pers --> PG[(PostgreSQL)]
  G --> OR[OpenRouter · model fallback chain]
  Graph -.-> LF[Langfuse traces]
```

| Node | Deterministic | What it does |
|------|:---:|---|
| `parsing` | ✅ | Builds the IR (sqlglot + PL/pgSQL parser) |
| `semantic_analysis` | ✅ | Parameters, cursors, locks, risks and translation hints |
| `generation` | 🤖 LLM | Structured prompt from the IR, with a free-model fallback chain |
| `validation` | ✅ | `ast.parse`, ruff, metrics; one retry if the AST fails |
| `persist` | ✅ | Always writes to `modernization_history` |

## Results

Batch run over five banking procedures of increasing complexity (scalar function, OUT params, row locks, cursor loop, recursive CTE report):

| Procedure | What makes it hard | Status | Valid AST | Risk coverage | LOC |
|---|---|:---:|:---:|:---:|---:|
| `fn_saldo_cliente` | Scalar aggregation | ✅ success | 1.0 | 1.0 | 21 |
| `sp_atualizar_status_contas_inativas` | OUT parameter, `GET DIAGNOSTICS` | 🟡 partial | 1.0 | 1.0 | 53 |
| `sp_transferir_entre_contas` | `FOR UPDATE` locks, atomic rollback | 🟡 partial | 1.0 | 1.0 | 140 |
| `sp_processar_lote_taxas` | Cursor loop → set-based (anti N+1) | 🟡 partial | 1.0 | 1.0 | 177 |
| `sp_relatorio_mensal_cliente` | Recursive month spine, nested aggregates | 🟡 partial | 1.0 | 1.0 | 115 |

- **5/5** procedures produced syntactically valid Python on free LLMs.
- **5/5** detected risks (locks, cursors, exceptions) are addressed in the generated code.
- `partial` means style findings from ruff, not a translation failure.
- **15 behavioral equivalence tests** compare legacy `CALL`s and modern Python on a real Postgres: same balances, same rollbacks, same report rows.

## Quick start

Requirements: Docker and a free [OpenRouter](https://openrouter.ai) key.

```bash
cp .env.example .env            # set OPENROUTER_API_KEY
docker compose up --build -d
curl -s http://localhost:8123/health
```

| Service | URL |
|---|---|
| LangGraph server + custom routes | http://localhost:8123 |
| OpenAPI / Swagger | http://localhost:8123/docs |
| PostgreSQL | localhost:5432 |

Modernize a procedure:

```bash
curl -s -X POST http://localhost:8123/modernize \
  -H "Content-Type: application/json" \
  -d "{\"source_code\": $(jq -Rs . sql/fixtures/fn_saldo_cliente.sql)}"
```

Run all five examples and write the reports:

```bash
python scripts/run_examples.py
```

With tracing (self-hosted Langfuse at http://localhost:3000):

```bash
docker compose -f docker-compose.yml -f docker-compose.langfuse.yml up --build -d
```

## API

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness check |
| `POST` | `/modernize` | Runs the graph on `source_code` (optional `schema_sql` for context) |
| `GET` | `/evaluation/summary` | Averages of the latest evaluation metrics |

Full reference in [docs/API.md](docs/API.md).

## Design decisions

1. **Hybrid SQL in Python.** Set-based aggregations and complex CTEs stay as parameterized SQL (SQLAlchemy); control flow and validation move to Python.
2. **Transactions stay explicit.** `FOR UPDATE` becomes one explicit transaction, never ad hoc optimistic locking.
3. **Cursors are a red flag.** A naive row-by-row translation is flagged as a critical risk; the prompt asks for a set-based path.
4. **The prompt is never the raw procedure.** The user message is JSON with the IR, the semantic profile and optional schema.
5. **Model-agnostic.** A primary free model plus a fallback chain; switching models is an env var.
6. **Every run is persisted**, including failures, so quality can be tracked over time.

## Quality

```bash
ruff check src tests scripts
mypy src/modernization_pipeline
pytest -q                       # behavioral tests need DATABASE_URL_SYNC
```

CI runs ruff, mypy and pytest on every push and pull request.

## Project structure

```
src/modernization_pipeline/
├── graph.py            # LangGraph definition
├── nodes/              # parsing, semantic_analysis, generation, validation
├── services/           # sql_parser, semantic_analyzer, prompt_builder, llm_client
├── validation/         # ast_check, ruff_check, metrics
├── persistence/        # SQLAlchemy models + repository
├── observability/      # Langfuse integration
└── api/routes.py       # FastAPI routes mounted on the LangGraph server
sql/fixtures/           # legacy procedures used as examples
fixtures/output/        # generated modules + JSON reports
tests/                  # unit + behavioral equivalence tests
```

## Roadmap

- Async `/modernize` with Redis queue and workers
- Parse cache by `source_code` hash
- `SqlDialect` interface for T-SQL and Oracle PL/SQL
- LLM-as-judge on sampled outputs
- Behavioral tests run directly against the LLM-generated module

## Docs

[Architecture](docs/ARCHITECTURE.md) · [Development](docs/DEVELOPMENT.md) · [API](docs/API.md) · [LLM and prompts](docs/LLM_AND_PROMPTS.md) · [Evaluation](docs/EVALUATION.md) · [Observability](docs/OBSERVABILITY.md)

## Author

**Fábio Marques**, Full-Stack & AI Engineer · [LinkedIn](https://www.linkedin.com/in/m4rkdev/) · [GitHub](https://github.com/m4rkdevbr)

Released under the [MIT License](LICENSE).
