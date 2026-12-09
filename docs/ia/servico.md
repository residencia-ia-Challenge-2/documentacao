# Serviço interno e contrato

O `ia` expõe um serviço HTTP só para o `backend` (`mira.service.app`, porta 8001). Ele identifica alimentos e escreve orientações. Gramas, nutrientes e a API pública ficam no backend.

## Rotas

| Rota | Entrada | Saída |
| --- | --- | --- |
| `POST /interno/identificar` | `texto`, `pipeline` (opcional; sem ele, `MIRA_PIPELINE`) | itens com `candidatos` e `alimento_id`, uso da LLM, diagnóstico e `versao_base` |
| `POST /interno/orientar` | `resultado` já calculado pelo backend; `perfil` e `perfil_usuario` opcionais | o mesmo resultado com a orientação e as fontes; itens e totais não mudam |
| `POST /interno/metadados` | `alimentos` e `fontes` (ids) | grupos do Guia e trechos citados |
| `GET /interno/produto/{gtin}` | código de barras | dados do produto do Open Food Facts, sem LLM |
| `GET /interno/pipelines` | — | nome, padrão, se orienta e `tipo` ("produto" ou "etapa") |
| `GET /interno/saude` | — | `versao_contrato`, pipeline padrão e estado dos pools |

## O contrato

- **Onde está:** as entradas e saídas estão em `src/mira/service/contrato.py` (versão **1.0**), e o retrato do OpenAPI, em `docs/contrato/openapi_interno.json` do `ia`. O backend deve testar contra esse retrato, em vez de copiar código.
- **Validação das respostas:** cada resposta é validada contra o contrato e sai só com os campos preenchidos. Um campo opcional que não se aplica não aparece, em vez de vir nulo. É o caso de `fonte` e `produto`, que só existem no v9.
- **Versão:** o primeiro número sobe quando uma mudança quebra o backend; o segundo, quando entra um campo opcional.
- **`versao_base`:** é o SHA-256 de `alimentos` e `medidas_caseiras`. O backend confere com a cópia dele e recusa uma base diferente.

## Concorrência e erros

Cada pipeline tem um pool de instâncias (ADR-039), cada uma com sua conexão com o banco e seu cliente de LLM.

| Situação | Resposta |
| --- | --- |
| Todas as instâncias ocupadas por mais de `MIRA_ESPERA_S` | 503 com `Retry-After: 10` |
| Saída inválida da LLM | 502; a instância volta ao pool |
| Banco, Ollama ou outro erro inesperado | 503; a instância é descartada e a próxima é criada de novo |
| Pipeline inexistente | 404 |

Para os pedidos andarem em paralelo também na LLM, o Ollama precisa de `OLLAMA_NUM_PARALLEL` igual a `MIRA_INSTANCIAS`. Com `OLLAMA_NUM_PARALLEL=1`, 4 pedidos simultâneos levaram 32 s com 1 ou com 2 instâncias.

| Variável | Padrão | O que faz |
| --- | --- | --- |
| `MIRA_PIPELINE` | `v8_multiagentes` | pipeline usado quando o pedido não diz qual (ADR-045) |
| `MIRA_INSTANCIAS` | 2 | pedidos simultâneos por pipeline |
| `MIRA_ESPERA_S` | 90 | espera por uma instância livre antes do 503 |
| `MIRA_PRAZO_RECUPERACAO_S` | vazio (sugestão: 15) | no v8 e no v9, nenhuma nova busca começa depois desse tempo |

## Implantação

- **Imagem:** a do serviço (`Dockerfile` do `ia`) instala só o núcleo das dependências, com 757 MB. O LangChain da Etapa 3 e o ETL antigo ficaram de fora, então o `v3_rag_framework` responde 503 dentro dela.
- **Compose:** o do backend sobe o `ia` com o Ollama nativo do macOS (`host.docker.internal`) e um PostgreSQL de busca próprio.

## O que falta no backend

Estes itens estão registrados no diário do `ia` para uma sessão no repositório `backend`:

- ~~trocar o `MIRA_PIPELINE` do Compose pelo pipeline escolhido~~ feito: `v8_multiagentes` no `compose.dev.yaml` (ADR-045); falta medir `MIRA_INSTANCIAS` e o `mem_limit` para a implantação;
- ~~repassar o 503 da IA com o `Retry-After`~~ feito: o backend devolve 503 `ia_ocupada` com `Retry-After`, e o app mostra a mensagem certa;
- mandar `perfil_usuario` (e `perfil`, se houver) no `/interno/orientar`;
- aceitar `fonte` e `produto` nos itens antes de usar o v9, porque o modelo `Identificado` do backend usa `extra="forbid"`;
- ~~restaurar o banco de busca a partir da publicação do `mira-dados`~~ feito no ambiente local: `scripts/bootstrap_local.sh` publica pelo `mira-dados` e o `ia` lê a porta 5433;
- ~~testar contra o retrato do contrato~~ feito: `tests/test_contrato_ia.py` do backend compara os modelos com o `openapi_interno.json` e as cópias do cálculo com o `ia`.

**Fontes:** `src/mira/service/` e `docs/contrato/openapi_interno.json` do `ia`; `docs/DESENVOLVIMENTO.md` (ADR-039, ADR-040, ADR-041 e ADR-044).
