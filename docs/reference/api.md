# API HTTP

O Mira tem duas APIs, em repositórios diferentes:

| API | Onde | Quem chama |
| --- | --- | --- |
| Pública, `/v1/*` | repositório `backend` (`mira_backend.app`) | App Android e demonstração |
| Interna, `/interno/*` | repositório `ia` (`mira.service.app`, porta 8001) | Só o `backend` |

## API pública (`backend`)

Rotas listadas no README do `backend`:

| Rota | Descrição |
| --- | --- |
| `/v1/saude`, `/v1/prontidao` | Saúde da API e prontidão dos serviços (IA, banco, visão) |
| `/v1/pipelines` | Pipelines disponíveis na IA |
| `/v1/analisar-refeicao` | Texto livre → itens, gramas, kcal, macros e grupos do Guia |
| `/v1/orientar` | Orientação qualitativa baseada no Guia Alimentar |
| `/v1/recalcular` | Recalcula nutrientes depois de a pessoa ajustar as gramas, sem chamar a LLM |
| `/v1/alimentos` | Busca de alimentos para o registro manual |
| `/v1/produtos/{codigo}`, `/v1/produtos/calcular` | Código de barras |
| `/v1/identificar-foto` | Foto → alimentos, pelo serviço de visão |

!!! warning "TODO"
    Para cada rota pública, documentar o corpo da requisição, a resposta, os códigos de erro e um exemplo com `curl`, a partir do OpenAPI do `backend` (`/openapi.json`).

## API interna (`ia`)

Rotas, contrato (versão 1.0, com retrato do OpenAPI versionado), concorrência e códigos de erro estão em [Serviço interno e contrato](../ia/servico.md).

## Limitações conhecidas

- **Latência:** com o `qwen2.5:7b` local, de 13 a 20 s até os números no T5, e mais com a orientação e no v8. Ver [RAG e multiagentes](../ia/rag-multiagentes.md#resultados).
- **Pedidos simultâneos:** o serviço interno atende até `MIRA_INSTANCIAS` pedidos por pipeline (ADR-039). Na LLM, o paralelismo depende de `OLLAMA_NUM_PARALLEL`. O backend ainda transforma o 503 da IA em 502.

**Fontes:** README do repositório `backend`; `src/mira/service/` e `docs/DESENVOLVIMENTO.md` do repositório `ia`.
