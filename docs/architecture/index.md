# Arquitetura

## Visão em camadas

Cada camada só conhece a de baixo, por meio de uma interface. É isso que permite trocar implementação em memória por framework ou banco, ou texto por foto, sem mexer no resto.

```mermaid
flowchart TB
    subgraph CLI["1. Camada de Clientes"]
        direction LR
        APP["<b>App Android (Flutter)</b><br/><i>app-celular</i> · Texto, Foto, EAN local e PDF A4"]
        ST["<b>Demo Web (Streamlit)</b><br/><i>backend/app/streamlit_app.py</i> · v1 a v5"]
    end

    subgraph EDGE["2. Borda HTTPS (Produção)"]
        direction LR
        TS["<b>Tailscale Funnel</b><br/>DNS estável <code>.ts.net</code>"]
        CADDY["<b>Proxy Caddy 2.10.2 (entrada)</b><br/>Só <code>/v1/*</code> · máx. 5 MB · <code>/docs</code> → 404"]
        TS --> CADDY
    end

    subgraph API["3. Orquestração Pública e Regras de Negócio"]
        BE["<b>API Pública — backend (:8000)</b><br/>FastAPI · Argon2id · Guardrails entrada (&lt; 1 ms)<br/>Cálculo TACO/IBGE (<code>Decimal</code>) · Valida SHA-256"]
    end

    subgraph SERV["4. Serviços Internos Especializados"]
        direction LR
        subgraph IA["Serviço Interno de IA — ia (:8001)"]
            direction TB
            SV["<b>API Interna · src/mira/service/</b><br/>/interno/identificar · /interno/orientar · /interno/metadados · /interno/produto"]
            PIPE["<b>Pipelines &amp; Agentes (LangGraph)</b><br/>produto: T5 · T2 · v8 · v9 · etapas: v1 … v5"]
            subgraph MODS["Núcleo Modular"]
                direction LR
                LLM["<b>LLM</b><br/><code>src/mira/llm/</code><br/>Ollama + prompts"]
                BUSCA["<b>Busca</b><br/><code>src/mira/busca/</code><br/>Híbrida + RRF + pg_trgm"]
                NUT["<b>Nutrição</b><br/><code>nutricao/</code><br/>gramas × TACO (avaliação)"]
            end
            DOM["<b>Domínio · src/mira/dominio/</b><br/>modelos Pydantic, perfis, guardrails de saída"]
            SV --> PIPE --> MODS --> DOM
        end

        VIS["<b>Visão — ModeloVisao (:8002 / :18084)</b><br/>FastAPI + PyTorch CPU + YOLOv8s-seg<br/><code>POST /identificar</code> (12 categorias visuais)<br/><i>sugestões com confirmação humana</i>"]
    end

    subgraph DATA["5. Motores Locais, Persistência e Engenharia de Dados"]
        direction LR
        OLL["<b>Ollama (:11434)</b><br/><code>qwen2.5:7b</code> (temp 0)<br/><code>granite-embedding:278m</code>"]
        CONTAS[("<b>PostgreSQL 17 — contas</b><br/>Usuários, sessões 90d<br/>questionário e rate limit")]
        RAG[("<b>PostgreSQL + pgvector — rag</b><br/>597 TACO · 1.580 medidas<br/>2.424 trechos · 26.389 OFF")]
        DADOS["<b>Dados — repositório data (mira-dados)</b><br/>Bronze → Silver → Gold → DQ (35 regras)<br/>Airflow 3.3.2 · Swap atômico"]
        OFF["<b>Open Food Facts</b><br/>API ao vivo (EAN/GTIN)<br/>cache 1 h · ODbL 1.0"]
    end

    APP -->|"HTTPS /v1/*"| TS
    ST -->|"HTTP local"| BE
    CADDY -->|"Proxy interno"| BE

    BE -->|"HTTP /interno/*"| SV
    BE -->|"HTTP /identificar"| VIS
    BE -->|"SQLAlchemy"| CONTAS
    BE -->|"HTTPX"| OFF

    LLM -->|"REST"| OLL
    BUSCA -->|"Leitura SQL + RRF"| RAG
    DADOS -->|"Publicação atômica"| RAG
    DADOS -.->|"Parquets SHA-256"| BE

    classDef client fill:#E0F2FE,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef edge fill:#F3E8FF,stroke:#7E22CE,stroke-width:1.5px,color:#3B0764
    classDef backend fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef ai fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef vision fill:#FCE7F3,stroke:#DB2777,stroke-width:1.5px,color:#831843
    classDef data fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A

    class APP,ST client
    class TS,CADDY edge
    class BE backend
    class SV,PIPE,LLM,BUSCA,NUT,DOM ai
    class VIS vision
    class OLL,CONTAS,RAG,DADOS,OFF data
```

[:material-file-image: Abrir versão vetorial (SVG) do diagrama](../assets/arquitetura_mira.svg){ .md-button }

## Componentes de infraestrutura

| Componente | Tecnologia | Papel |
| --- | --- | --- |
| Interface | App Android e demonstração em Streamlit (repositório `backend`) | Só falam HTTP com a API pública. |
| API | FastAPI (servida com Uvicorn) | API pública no `backend`; serviço interno `/interno/*` no `ia`. Ver [API HTTP](../reference/api.md) e [Serviço interno](../ia/servico.md). |
| LLM | Qwen 2.5 7B local via Ollama (ADR-014) | Extração, escolha, recuperação e orientação. Só modelos locais e gratuitos (ADR-032); cliente falso nos testes. |
| Banco | PostgreSQL 17 + pgvector | Bancos isolados `contas` (autenticação/perfil) e `rag` (alimentos, medidas, sinônimos, grupos, trechos e produtos). Publicado pelo `mira-dados`; o `ia` só lê. Ver [Banco de dados](../reference/dados.md). |
| Visão | FastAPI + PyTorch CPU + YOLOv8s-seg (`ModeloVisao`) | Sugere até 12 categorias visuais em `/identificar` para confirmação do usuário. Ver [Visão computacional](visao-computacional.md). |
| Proxy e Exposição | Caddy 2.10.2 + Tailscale Funnel | Encaminha apenas `/v1/*` em produção (bloqueia `/docs` com 404) e expõe HTTPS `.ts.net`. Ver [Execução e implantação](../aplicacao/execucao-implantacao.md). |
| Dados | DVC, Alembic, Airflow (repositório `mira-dados`) | Versionamento das fontes, ETL, Data Quality, migrações e publicação. Ver [Arquitetura de dados](../dados/index.md). |
| Busca | BM25 + embeddings + RRF (manual, LangChain ou pgvector) | Recuperação de candidatos e trechos. Embeddings `granite-embedding:278m` (768 dimensões). |

## Nesta seção

- [Documentação técnica consolidada](../aplicacao/documentacao-tecnica.md) — visão executiva de arquitetura, stack tecnológica e guia de execução/implantação.

- [Pipeline de uma refeição](pipeline-refeicao.md) — os 6 passos do pipeline v5.
- [Etapas e avaliação](etapas.md) — evolução v1 → v5 e métricas comparativas.
- [Regras fixas e ADRs](decisoes.md) — o que só muda com um ADR.
- [Visão computacional](visao-computacional.md) — detector atual (`ModeloVisao`), limites e arquitetura de referência original.
- [Sistema multiagentes multimodal (proposta)](multiagentes.md) — texto e foto, orquestrador em código, agentes especialistas e roteiro da Etapa 8.
- [RAG e multiagentes no `ia`](../ia/rag-multiagentes.md) — o que já está implementado para texto (`v8_multiagentes`) e os resultados.

**Fontes:** [Estrutura do Mira](../assets/pdfs/estrutura-mira.pdf), seções 1 e 2; [Modelo de dados](../dados/modelo-dados.md).
