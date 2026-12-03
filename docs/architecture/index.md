# Arquitetura

## Visão em camadas

Cada camada só conhece a de baixo, por meio de uma interface. É isso que permite trocar implementação em memória por framework ou banco, ou texto por foto, sem mexer no resto.

```mermaid
flowchart TB
    APP["<b>App Android · demonstração</b><br/><i>só fala HTTP com o backend</i>"]
    API["<b>API pública</b><br/>repositório backend<br/>/v1/analisar-refeicao · /v1/orientar · /v1/recalcular · produtos · contas<br/>gramas e nutrientes em código"]
    SV["<b>Serviço interno de IA</b><br/>ia · src/mira/service/<br/>/interno/identificar · /interno/orientar · /interno/metadados · /interno/produto"]
    PIPE["<b>Pipelines</b><br/>src/mira/pipelines/<br/>produto: T5 · T2 · v8 · v9 · etapas: v1 … v5 (todas continuam rodando)"]
    AG["<b>Agentes</b><br/>src/mira/agentes/<br/>grafos LangGraph"]
    LLM["<b>LLM</b><br/>src/mira/llm/<br/>cliente Ollama + prompts versionados<br/>(falso nos testes)"]
    BUSCA["<b>Busca</b><br/>src/mira/busca/<br/>texto · embeddings · RRF · repositórios"]
    NUT["<b>Nutrição</b><br/>nutricao/<br/>gramas × TACO (avaliação)"]
    DOM["<b>Domínio</b><br/>src/mira/dominio/<br/>modelos Pydantic, perfis, guardrails"]
    DADOS["<b>Dados</b><br/>repositório mira-dados<br/>Bronze → Silver → Gold → Data Quality → PostgreSQL"]

    APP --> API --> SV --> PIPE
    PIPE --> AG & LLM & BUSCA & NUT
    AG --> LLM & BUSCA
    LLM & BUSCA & NUT --> DOM
    BUSCA --> DADOS
```

## Componentes de infraestrutura

| Componente | Tecnologia | Papel |
| --- | --- | --- |
| Interface | App Android e demonstração em Streamlit (repositório `backend`) | Só falam HTTP com a API pública. |
| API | FastAPI (servida com Uvicorn) | API pública no `backend`; serviço interno `/interno/*` no `ia`. Ver [API HTTP](../reference/api.md) e [Serviço interno](../ia/servico.md). |
| LLM | Qwen 2.5 7B local via Ollama (ADR-014) | Extração, escolha, recuperação e orientação. Só modelos locais e gratuitos (ADR-032); cliente falso nos testes. |
| Banco | PostgreSQL 17 + pgvector | Alimentos, medidas, sinônimos, grupos, trechos e produtos. Publicado pelo `mira-dados`; o `ia` só lê. Ver [Banco de dados](../reference/dados.md). |
| Dados | DVC, Alembic, Airflow (repositório `mira-dados`) | Versionamento das fontes, ETL, Data Quality, migrações e publicação. Ver [Arquitetura de dados](../dados/index.md). |
| Busca | BM25 + embeddings + RRF (manual, LangChain ou pgvector) | Recuperação de candidatos e trechos. Embeddings `granite-embedding:278m` (768 dimensões). |

## Nesta seção

- [Pipeline de uma refeição](pipeline-refeicao.md) — os 6 passos do pipeline v5.
- [Etapas e avaliação](etapas.md) — evolução v1 → v5 e métricas comparativas.
- [Regras fixas e ADRs](decisoes.md) — o que só muda com um ADR.
- [Visão computacional](visao-computacional.md) — detector atual (`ModeloVisao`), limites e arquitetura de referência original.
- [Sistema multiagentes multimodal (proposta)](multiagentes.md) — texto e foto, orquestrador em código, agentes especialistas e roteiro da Etapa 8.
- [RAG e multiagentes no `ia`](../ia/rag-multiagentes.md) — o que já está implementado para texto (`v8_multiagentes`) e os resultados.

**Fontes:** [Estrutura do Mira](../assets/pdfs/estrutura-mira.pdf), seções 1 e 2; [Modelo de dados](../dados/modelo-dados.md).
