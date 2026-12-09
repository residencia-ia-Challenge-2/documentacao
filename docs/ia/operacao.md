# Operação do `ia`

## Instalação

```bash
git clone git@github.com:residencia-ia-Challenge-2/ia.git && cd ia
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,etapas]"      # núcleo + LangChain da Etapa 3; a imagem do serviço instala só o núcleo
ollama pull qwen2.5:7b && ollama pull granite-embedding:278m
cp .env.example .env                 # DATABASE_URL do mira-dados, MIRA_DADOS_DIR, limites do serviço
```

## A base

O `ia` não tem ETL nem DVC (ADR-044, fase 4). A base vem da versão publicada pelo `mira-dados`:

```bash
# no mira-dados (uma vez por máquina): sobe o banco e publica a base
cd ~/data && make up && .venv/bin/python -m mira_dados.ingerir && make data && make db-publish && make db-status
# no ia: copia a mesma versão e confere o hash com o banco
scripts/sincronizar_base.sh
```

O script copia os 6 Parquets lidos pelo serviço para `data/processed/` e o catálogo de documentos para `data/catalogo/`. Depois confere o hash local contra o `base_sha256` do banco. Se não bater, a base publicada é outra versão.

!!! warning "Não fazer no `ia`"
    Não rode `python -m mira.busca.repositorios.postgres carregar` no banco publicado: ele recria o schema por conta própria. Esse comando existe só para o banco descartável dos testes.

## Dia a dia

```bash
scripts/subir_ambiente.sh             # sobe o Docker e os contêineres do mira-dados, confere o Ollama e a base
scripts/subir_ambiente.sh --servico   # idem, e inicia o serviço na porta 8001
```

## Testes

```bash
pytest                                     # sem rede e sem banco: os testes de banco são pulados
DATABASE_URL=postgresql://mira:mira@localhost:5433/mira_dados_teste pytest   # inclui os de banco (descartável)
pytest tests/produto                       # só uma camada
ruff check src tests eval
```

| Pasta | O que cobre |
| --- | --- |
| `tests/unidade/` | domínio, cálculo, LLM, métricas, gabarito, avaliador, base publicada e a regra das camadas |
| `tests/produto/` | T5, T2, v8, v9 e as regras oficiais |
| `tests/servico/` | o `/interno/*` e o contrato |
| `tests/etapas/` | v1 a v5 |
| `tests/integracao/` | base publicada no banco e escolha do schema |

## Medir

Pipelines comparados rodam no mesmo dia, na mesma máquina e em sequência, porque juntos disputam o Ollama. No macOS, o roteiro usa o `caffeinate` para o Mac não entrar em repouso, o que distorceria a latência.

```bash
scripts/medir.sh queries.jsonl - rag_llm_confirma v8_multiagentes          # conjunto de desenvolvimento
scripts/medir.sh queries_cego.jsonl cego rag_llm_confirma v8_multiagentes  # parcela cega
python -m eval.comparar_sprint --data <AAAA-MM-DD> --rotulo cego           # certo / erro visível / erro silencioso
```

## Mudar o contrato do serviço

```bash
python -m mira.service.contrato    # regera docs/contrato/openapi_interno.json
```

Suba `VERSAO_CONTRATO` em `src/mira/service/contrato.py` e avise o backend. O `tests/servico/test_contrato.py` falha enquanto o retrato não for regerado.

## Etapas antigas

Para refazer as Etapas 0 a 5 exatamente como foram medidas, com o ETL e a base da época, use a tag correspondente: `git checkout etapa-5`.

**Fontes:** `README.md`, `scripts/` e `docs/DESENVOLVIMENTO.md` do repositório `ia`.
