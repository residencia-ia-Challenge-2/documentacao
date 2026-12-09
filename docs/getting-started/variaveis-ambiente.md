# Variáveis de ambiente

Os segredos ficam no arquivo `.env`, que **não é versionado** (regra fixa: *"Segredos no `.env` e LGPD"*).

## Variáveis do `ia`

O repositório `ia` versiona um `.env.example` sem valores reais.

| Variável | Obrigatória | Descrição | Exemplo |
| --- | --- | --- | --- |
| `LLM_PROVIDER` | sim | Provedor da LLM. Só `ollama` (ADR-032) | `ollama` |
| `LLM_MODEL` | sim | Modelo de todas as etapas (ADR-014) | `qwen2.5:7b` |
| `LLM_TEMPERATURE` | não | Temperatura; 0 em todas as medições (ADR-015) | `0` |
| `OLLAMA_BASE_URL` | não | Endereço do Ollama | `http://localhost:11434` |
| `EMBEDDINGS_MODEL` | não | Modelo de embeddings da busca (ADR-018) | `granite-embedding:278m` |
| `DATABASE_URL` | sim | Banco publicado pelo `mira-dados` (só leitura) | `postgresql://mira:mira@localhost:5433/mira_dados` |
| `MIRA_SCHEMA` | não | Schema lido; padrão `mira` | `mira_exp_palavras` |
| `MIRA_PIPELINE` | não | Pipeline padrão do serviço (ADR-045) | `v8_multiagentes` |
| `MIRA_INSTANCIAS` | não | Pedidos simultâneos por pipeline no serviço (ADR-039) | `2` |
| `MIRA_ESPERA_S` | não | Espera por uma instância livre antes do 503 | `90` |
| `MIRA_PRAZO_RECUPERACAO_S` | não | Prazo das novas buscas do v8 e do v9 no serviço (ADR-040) | `15` |
| `MIRA_DADOS_DIR` | não | Clone do `mira-dados`, de onde `scripts/sincronizar_base.sh` copia a base | `~/data` |
| `LLM_LOG_PATH` | não | Arquivo JSONL com tokens e latência de cada chamada | `logs/llm_chamadas.jsonl` |

As variáveis do `mira-dados` e do `backend` ficam nos respectivos `.env.example`.

**Fonte:** [Estrutura do Mira](../assets/pdfs/estrutura-mira.pdf), seções 3 e 5.
