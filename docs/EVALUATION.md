# Evaluation

## Métricas implementadas

| Métrica | Definição |
|---------|-----------|
| `ast_parse_success` | 1 se `ast.parse` ok |
| `pipeline_completion` | 1 se pipeline concluiu sem erro fatal |
| `structural_mapping_score` | Fração de `risk_flags` com evidência no código gerado |
| `generated_loc` | Linhas úteis geradas |
| `ruff_clean` | 1 se ruff sem findings |

Persistidas em `pipeline_evaluation_scores` e opcionalmente como Langfuse scores.

## Endpoint

`GET /evaluation/summary` — médias das últimas N medições.

## Resultados nos 5 exemplos (batch local)

Ver tabela no README e arquivos `fixtures/output/*.report.json`.

## O que captura / o que não captura

**Captura:** sintaxe Python, cobertura heurística de riscos, estabilidade do pipeline, LOC gerado.

**Comportamental (Postgres, `DATABASE_URL_SYNC`):**

| Procedure | Arquivo | Contrato |
|-----------|---------|----------|
| `fn_saldo_cliente` | `test_behavioral_saldo_cliente.py` | Smoke agregação saldo |
| `sp_atualizar_status_contas_inativas` | `test_behavioral_contas_inativas.py` | Inativação em lote + parâmetro inválido |
| `sp_transferir_entre_contas` | `test_behavioral_transferencia.py` | Transferência atômica + rollbacks |
| `sp_processar_lote_taxas` | `test_behavioral_lote_taxas.py` | Lote de taxas: cursor ≡ set-based |
| `sp_relatorio_mensal_cliente` | `test_behavioral_relatorio_mensal.py` | Relatório mensal (spine + agregados) |

Oráculos modernizados em `tests/integration/behavioral/modern_*.py` (asyncpg), comparados às fixtures PL/pgSQL no schema isolado `beh`.

**Fora do escopo atual:** similaridade semântica profunda AST SQL↔Python; LLM-as-judge.

## Evolução em produção

1. LLM-as-judge com rubrica objetiva (só em amostras).
2. Painel de regressão por procedure a cada mudança de prompt/modelo.
3. Golden comportamental também contra o artefato LLM gerado (hoje o oráculo é a implementação de referência asyncpg).
