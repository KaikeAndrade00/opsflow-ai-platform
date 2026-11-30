# OpsFlow AI Platform — Roadmap de Engenharia

Plataforma operacional e de gestão de estoque inteligente construída de forma incremental (Dados/SQL -> Backend/Cloud -> Agentes de IA -> Evals).

## Stack & Padrões Obrigatórios
- **Linguagem & Ambiente:** Python 3.12, `uv` (gerenciador de pacotes), `ruff` (linter/formatter)
- **Banco de Dados:** PostgreSQL 16 + `pgvector` via Docker (`localhost:5434`, container `opsflow_postgres`)
- **Regras de Banco:** Datas sempre em `TIMESTAMPTZ`, chaves estrangeiras protegidas com `ON DELETE RESTRICT`, índices B-Tree explícitos nas FKs e filtros frequentes.
- **Git & Repositório:** `github.com/KaikeAndrade00/opsflow-ai-platform`

---

## Fase 1: Dados & SQL (Fundação)
- [x] **Etapa 1.1 — Teoria 80/20:** Regras de linting/formatação (`ruff`) e integridade/indexação no PostgreSQL (`CHECK`, `UNIQUE`, `RESTRICT`, B-Tree).
- [x] **Etapa 1.2 — Infraestrutura Local:** Setup do repositório, `uv`, `ruff` no `pyproject.toml` e container PostgreSQL ativo na porta `5434`.
- [x] **Etapa 1.3 — Modelagem Relacional (`sql/01_schema.sql`):** Criação das tabelas `suppliers`, `products` e `inventory_movements`, constraints, índices e testes destrutivos validados.
- [ ] **Etapa 1.4 — Pipeline de Ingestão (`src/ingestion/`):** Gerar dados sujos simulados, validar/limpar com `pydantic` e gravar no PostgreSQL com `psycopg` usando `UPSERT` idempotente.
- [ ] **Etapa 1.5 — SQL Analítico (`sql/02_analytics.sql`):** Queries de negócio com `JOIN`, `GROUP BY`, CTEs e Window Functions (giro de estoque, ruptura e ranking de fornecedores).

## Fase 2: Backend & Cloud
- [ ] **Etapa 2.1 — API REST (`src/api/`):** Endpoints em FastAPI para cadastro de fornecedores, produtos e movimentações de estoque (`IN`, `OUT`, `ADJUSTMENT`).
- [ ] **Etapa 2.2 — Processamento Assíncrono:** Fila com Redis para processar planilhas grandes de ingestão em segundo plano sem travar a API.
- [ ] **Etapa 2.3 — Testes & Deploy:** Testes de integração com `pytest` e publicação da arquitetura containerizada na nuvem (GCP).

## Fase 3: Núcleo de IA (RAG & Agentes)
- [ ] **Etapa 3.1 — Busca Vetorial (`pgvector`):** Indexação de catálogos e contratos de fornecedores com embeddings no mesmo PostgreSQL.
- [ ] **Etapa 3.2 — Agente Operacional (Tool Calling):** Agente conectado ao banco SQL e à base vetorial para responder perguntas reais de estoque e compras.

## Fase 4: Confiabilidade & Evals
- [ ] **Etapa 4.1 — Guardrails & Segurança:** Proteção contra *prompt injection* e bloqueio de queries destrutivas geradas por LLM.
- [ ] **Etapa 4.2 — Avaliação & Custos (Evals):** Bateria automatizada de testes para medir alucinação de números, latência e custo por consulta.