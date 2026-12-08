# Aplicação

Esta seção documenta a **aplicação Mira** de ponta a ponta: como os componentes se conectam em operação, a stack tecnológica de cada serviço, os roteiros de execução local e implantação em produção, além de uma demonstração completa da jornada do usuário.

## Ecossistema da aplicação

O produto em operação combina duas interfaces de cliente e quatro componentes de retaguarda desacoplados:

| Componente | Repositório | Papel |
| --- | --- | --- |
| **Aplicativo Android (Flutter)** | `app-celular` | **Interface entregue** (cliente principal). |
| **Interface Web (Streamlit)** | `backend/app/streamlit_app.py` | Demonstração secundária para comparar etapas/pipelines (`v1_baseline` a `v5_rag_completo`) lado a lado. |
| **API Pública e Regras (`backend`)** | `backend` | Gateway FastAPI, contas/sessões/LGPD, questionário, guardrails de entrada, Open Food Facts, conversão IBGE e cálculo determinístico TACO. |
| **Serviço Interno de IA (`ia`)** | `ia` | Serviço FastAPI interno (porta 8001): extração e escolha semântica (Qwen 2.5 7B via Ollama), busca híbrida (`pgvector`), orientação com fontes e guardrails de saída. |
| **Serviço de Visão (`ModeloVisao`)** | `ModeloVisao` | Serviço privado FastAPI (porta 8002 / 18084) com `YOLOv8s-seg` em CPU para sugerir categorias visuais a partir da foto do prato. |
| **Base de Dados (`mira-dados`)** | [`data`](../dados/index.md) | Pipeline medalhão (DVC, Data Quality, Alembic, Airflow) que publica os dados nutricionais, medidas e trechos documentais. |

```mermaid
flowchart LR
    APP["App Android (Flutter)"] -->|"HTTPS /v1/* + X-Request-ID"| EDGE
    WEB["Demo Web (Streamlit)"] -->|HTTP /v1/*| BE
    EDGE["Tailscale Funnel + Caddy 2.10.2"] --> BE["backend (FastAPI :8000)"]

    BE --> AUTH[("PostgreSQL 17<br/>contas")]
    BE --> OFF["Open Food Facts API<br/>(ODbL)"]
    BE -->|"/identificar"| VIS["ModeloVisao<br/>(YOLOv8s-seg :8002)"]
    BE -->|"/interno/*"| IA["ia (FastAPI :8001)"]

    IA --> RAG[("PostgreSQL 17 + pgvector<br/>rag")]
    IA --> OLL["Ollama nativo<br/>qwen2.5:7b + granite-embedding:278m"]
    BE -.->|"logs JSON (request_id)"| LOG[["stdout / docker compose logs"]]
    IA -.->|"logs JSON (request_id)"| LOG
```

### Dentro do serviço de IA: o grafo multiagente (`v8_multiagentes`)

O pipeline da demonstração é o `v8_multiagentes` (ADR-037 e ADR-046 no `ia`): dois grafos LangGraph sobre o mesmo RAG híbrido. Cada nó aparece nos logs (`agentes_passos`, `agentes_orientacao`).

```mermaid
flowchart LR
    subgraph ID["Identificação (/interno/identificar)"]
        EX["extrator<br/>(LLM: itens e quantidades)"] --> IDN["identificacao<br/>(busca híbrida: full-text + pgvector + RRF,<br/>LLM confirma ou recusa o 1º candidato)"]
        IDN -->|"item recusado com tentativa sobrando"| REC["recuperacao<br/>(LLM reformula a consulta; teto e prazo<br/>MIRA_PRAZO_RECUPERACAO_S, ADR-040)"]
        REC --> IDN
        IDN -->|"nenhum a recuperar"| VER["verificador (código)<br/>(regra 2: id entre os candidatos<br/>e existente na base)"]
    end
    subgraph OR["Orientação (/interno/orientar)"]
        ORI["orientador<br/>(trechos do Guia + perfil → LLM)"] -->|"sem fonte válida ou frase barrada"| FIX["regras_fixas<br/>(texto oficial do Guia)"]
    end
    VER --> CALC["backend: gramas × valor/100 g<br/>(TACO + medidas IBGE)"]
    CALC --> ORI
```

A LLM nunca produz números: extrai itens, escolhe entre candidatos recuperados e redige a orientação. Calorias e macros saem do cálculo determinístico no backend.

!!! abstract "Separação de responsabilidades em tempo de execução"
    O aplicativo móvel e a interface Streamlit nunca acessam bancos de dados, modelos de IA ou serviços internos diretamente. Toda requisição passa pela API pública (`backend`), que valida sessão, aplica guardrails de entrada, calcula nutrientes de forma determinística e verifica a integridade dos resultados antes de devolvê-los ao usuário.

## Nesta seção

| Página | Conteúdo |
| --- | --- |
| [Stack tecnológica](stack.md) | Linguagens, frameworks, bibliotecas, modelos de IA, bancos de dados e infraestrutura por camada. |
| [Execução e implantação](execucao-implantacao.md) | Pré-requisitos, execução local com serviços separados, variáveis de ambiente, homologação HTTPS e implantação com Docker Compose + Caddy + Tailscale Funnel. |
| [Demonstração e jornada do usuário](demonstracao.md) | Jornada completa do usuário da autenticação à resposta final: fluxo de texto livre, foto do prato, código de barras, ajuste de gramas, PDF e demo comparativa. Inclui o **roteiro da entrega final** com os logs esperados. |

## Páginas relacionadas

- [Pipeline de uma refeição (v5)](../architecture/pipeline-refeicao.md) — detalhamento dos 6 passos internos do pipeline RAG.
- [Visão computacional](../architecture/visao-computacional.md) — classes, métricas e limites do modelo `YOLOv8s-seg`.
- [Arquitetura de dados](../dados/index.md) — ciclo Bronze → Silver → Gold e publicação atômica no PostgreSQL.
- [API HTTP](../reference/api.md) — contratos e endpoints de referência.
