# Estrutura do repositório

O código do Mira fica em dois repositórios: o [`ia`](https://github.com/residencia-ia-Challenge-2/ia) (aplicação, pipelines e avaliação) e o [`data`](https://github.com/residencia-ia-Challenge-2/data) (`mira-dados`, ciclo de vida dos dados). A fronteira entre eles está em [Escopo](../produto/escopo.md#repositorios).

## Repositório `ia`

| Pasta | Conteúdo | Área responsável |
| --- | --- | --- |
| `src/mira/dominio/` | Modelos Pydantic, unidades, perfis, produtos e guardrails: o "idioma comum" do projeto | Todos (mudança via PR revisado) |
| `src/mira/nutricao/` | Cálculo determinístico, testado com valores conhecidos da TACO | Ciência de dados |
| `src/mira/busca/` | Busca (texto, embeddings, BM25, RRF) e `repositorios/` (PostgreSQL, produtos; local e LangChain das Etapas 2 e 3) | Ciência (busca) + Eng. de dados (banco) |
| `src/mira/llm/` | Cliente de LLM (Ollama e falso) e prompts versionados | Ciência de dados |
| `src/mira/agentes/` | Grafos LangGraph de identificação, orientação e produtos | Ciência de dados |
| `src/mira/pipelines/` | Registro, `comum/`, `produto/` (T5, T2, v8, v9) e `etapas/` (v1 … v5) | Ciência de dados |
| `src/mira/service/` | Serviço interno `/interno/*` e o contrato com o backend | Ciência de dados + Desenvolvimento |
| `eval/` | Gabaritos (`queries*.jsonl`), avaliador comum (`run_eval.py`), juiz da orientação, resultados em JSON | Ciência de dados |
| `tests/` | `unidade/`, `produto/`, `servico/`, `etapas/`, `integracao/`; sem rede, com LLM falsa | Todos; CI/CD executa |
| `Dockerfile`, `scripts/` | Imagem do serviço; `sincronizar_base.sh`, `subir_ambiente.sh`, `medir.sh` | CI/CD + Ciência de dados |
| `docs/` | Registros internos: `DESENVOLVIMENTO.md` (diário, ADRs, métricas), revisões, retrato do contrato | Quem fecha a etapa |
| `data/` | Cópia da base publicada pelo `mira-dados` (fora do Git) e `FONTES.md`. O ETL saiu do `ia` (ADR-044) | Eng. de dados |

A organização em camadas está em [Visão geral do `ia`](../ia/index.md).

## Repositório `data` (`mira-dados`)

| Pasta | Conteúdo | Área responsável |
| --- | --- | --- |
| `data/raw/` + `FONTES.md` | Bronze: TACO, IBGE POF, Guia, 18 publicações do MS, Open Food Facts, tokenizer do embedding (DVC) | Eng. de dados |
| `data/curadoria/nutricional/` | Manifesto das fontes, alimentos, ligações TACO↔IBGE, sinônimos | Eng. de dados + Ciência |
| `data/curadoria/especialista/` | Catálogo de publicações, grupos do Guia, público dos documentos, regras oficiais | Eng. de dados + Ciência |
| `data/interim/`, `data/processed/` | Silver e Gold, gerados por `dvc repro`. **Nunca se editam à mão** | Eng. de dados |
| `src/mira_dados/` | Ingestão, ETL (`silver/`, `gold/`), Data Quality e publicação no PostgreSQL | Eng. de dados |
| `alembic/` | Migrações do schema `mira` (`0001`, `0002`) | Eng. de dados |
| `orchestration/` | DAG `mira_ciclo_dados` do Airflow | Eng. de dados |
| `infra/terraform/` | Esqueleto AWS (S3, RDS, ECR) | Eng. de dados + CI/CD |
| `docker-compose.yml`, `Makefile`, `.github/` | PostgreSQL + pgvector, SeaweedFS (S3 local), Airflow; CI | Eng. de dados |
| `docs/` | Documentação própria (MkDocs): definição, pipelines, arquitetura, operação | Eng. de dados |

*Fora dos dois repositórios:* visão computacional, no `ModeloVisao` (modelo e serviço); o dataset de fotos e a estimativa de porção pela foto ainda não existem.

## Fluxo dos dados

```mermaid
flowchart LR
    raw["mira-dados<br/>data/raw/<br/>TACO · IBGE · Guia · MS · OFF"] -->|dvc repro| interim["data/interim/<br/>(Silver)"]
    interim -->|dvc repro| proc["data/processed/<br/>(Gold)"]
    cur["data/curadoria/<br/>decisões humanas"] --> proc
    proc --> dq{"Data Quality Gate"}
    dq -->|"make db-publish"| pg[("PostgreSQL + pgvector<br/>schema mira")]
    pg -->|só leitura| ia["ia<br/>busca/repositorios/postgres"]
```

A curadoria entra no estágio Gold (`base_nutricional`, `grupos_guia`, `catalogo`, `regras_oficiais`). Ver [Dados e DVC](../guides/dados-dvc.md).

**Fontes:** [Estrutura do Mira](../assets/pdfs/estrutura-mira.pdf), seções 2 e 3; [Estrutura do repositório `data`](../dados/repositorio.md).
