# Visão geral do `ia`

O repositório [`ia`](https://github.com/residencia-ia-Challenge-2/ia) identifica os alimentos de uma refeição escrita em texto livre e escreve a orientação qualitativa do prato. Ele não calcula para o usuário nem guarda refeições: quem calcula gramas e nutrientes e conversa com o aplicativo é o `backend`, e quem publica a base é o `mira-dados`.

```mermaid
flowchart LR
    APP["App / backend<br/>/v1/*"] -->|"/interno/identificar<br/>/interno/orientar"| SV["ia · service/<br/>pool de instâncias"]
    SV --> PP["pipelines/produto<br/>T5 · T2 · v8 · v9"]
    PP --> AG["agentes/<br/>grafos LangGraph"]
    PP --> CM["pipelines/comum<br/>fluxo RAG · orientação · regras"]
    AG --> BU["busca/<br/>híbrida: texto + vetores + RRF"]
    CM --> BU
    BU -->|só leitura| PG[("PostgreSQL + pgvector<br/>schema mira (mira-dados)")]
    AG --> LLM["Ollama<br/>qwen2.5:7b · granite-embedding"]
    CM --> LLM
```

## Como o código está organizado

A organização segue as camadas do ADR-044. O código de produção nunca importa o histórico das etapas, e um teste (`tests/unidade/test_arquitetura.py`) confere isso a cada execução.

| Pasta | O que tem |
| --- | --- |
| `src/mira/dominio/` | Modelos Pydantic, unidades, perfis, produtos e guardrails. Sem I/O |
| `src/mira/nutricao/` | Cálculo determinístico (gramas × valor por 100 g), usado pela avaliação |
| `src/mira/llm/` | Cliente da LLM (Ollama e um falso para os testes) e prompts versionados |
| `src/mira/busca/` | Texto, embeddings, BM25 e RRF em memória; `repositorios/` com o PostgreSQL, os produtos e os repositórios das Etapas 2 e 3 |
| `src/mira/extracao/` | Extração por regras, sem LLM (usada pelo T2) |
| `src/mira/agentes/` | Grafos LangGraph de identificação, orientação e produtos |
| `src/mira/pipelines/` | `base.py` (registro), `comum/`, `produto/` e `etapas/` |
| `src/mira/service/` | Serviço interno `/interno/*` e o contrato com o backend |
| `eval/` | Gabaritos, avaliador comum, LLM-juiz e resultados em JSON |
| `tests/` | `unidade/`, `produto/`, `servico/`, `etapas/` e `integracao/` |
| `docs/` | Registros internos: `DESENVOLVIMENTO.md` (diário e ADRs), planilhas de revisão, retrato do contrato |

## Produto e etapas

Cada pipeline tem um nome registrado que nunca muda; é ele que o avaliador, os resultados e o backend usam. O registro marca cada nome como "produto" ou "etapa", e o `/interno/pipelines` devolve esse tipo.

| Tipo | Pipelines | Para quê |
| --- | --- | --- |
| Produto | `rag_llm_confirma` (T5), `rag_sem_llm` (T2), `v8_multiagentes`, `v9_produtos` | Candidatos ao produto (ADR-031, 037, 038) |
| Etapa | `p0_gabarito`, `v1_baseline` … `v5_rag_regras_fixas`, `rag_llm_extracao` | Histórico, mantido rodando para refazer a comparação |

## Situação

- **Recomendação provisória** (ADR-031): T5 para os números, T2 como resposta imediata e contingência. O v8 reduz o erro visível e orienta mais refeições, mas não cumpre à risca o critério do ADR-037. A escolha final é da equipe; ver [RAG e multiagentes](rag-multiagentes.md).
- **Padrão do serviço:** `v8_multiagentes` (ADR-045), também no `compose.dev.yaml` do `backend`. Com ele, o erro silencioso medido subiu de 13 % para 15 % e a latência fica perto de 45 s por refeição; trocar com `MIRA_PIPELINE` não exige mudar código.
- **Decisões e números detalhados:** `docs/DESENVOLVIMENTO.md` do `ia`, que é o registro interno de etapas, ADRs e métricas.

**Fontes:** `CLAUDE.md`, `README.md` e `docs/DESENVOLVIMENTO.md` do repositório `ia` (ADR-031, ADR-037 a ADR-044).
