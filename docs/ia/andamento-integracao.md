# Andamento — RAG e multiagentes sobre a base do `mira-dados`

!!! info "Documento migrado"
    Registro da integração entre o `ia` e o `mira-dados` até 2026-12-01. Migrado do repositório `ia` em 2026-12-03 sem mudança de conteúdo; só os links foram ajustados. **Não descreve o estado atual:** desde a fase 4 do ADR-044 o `ia` não tem ETL nem DVC e copia a base com `scripts/sincronizar_base.sh`. O estado atual está em [Visão geral do `ia`](index.md) e [Operação](operacao.md).

Registro vivo da integração entre este repositório (`ia`) e o repositório de engenharia de dados
(`mira-dados`, `residencia-ia-Challenge-2/data`), para validar o RAG e preparar os multiagentes.

**Escopo atual:** tudo em instâncias locais. O deploy (AWS, MWAA, Terraform) fica para depois.

**Última atualização:** 2026-12-01.

**Para continuar em outra sessão:** [`prompts/continuar-rag-multiagentes.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/docs/prompts/continuar-rag-multiagentes.md).

## 1. Como as peças se encaixam

```text
mira-dados (~/data)                                  ia (este repositório)
───────────────────                                  ─────────────────────
fontes → ETL → Gold → Data Quality Gate
            │ reprovado = nada é publicado
            ▼
PostgreSQL local :5433, banco mira_dados ─ schema mira ─►  RepositorioPostgres / RepositorioGuiaPostgres
(staging → smoke → swap; anterior em mira_anterior)        (só leitura; nunca carrega o banco)
            │                                              pipelines v4 / v5 / rag_* + eval/
            └─ ablações em mira_exp_<nome> ─────────────►  comparação entre versões de dados

data/processed/*.parquet (cópia) ───────────────────────►  data/processed/ do ia (hash_base, /interno/metadados)
                                                           backend: cópia própria de alimentos + medidas
```

- O `mira-dados` é dono do DDL, da carga e da qualidade dos dados. O `ia` só **lê** o schema `mira`.
- O gabarito (`eval/queries.jsonl`) e as métricas ficam **só aqui** (regra fixa 4 do `mira-dados`).
- O `backend` confere `versao_base` = SHA-256 de `alimentos` + `medidas_caseiras` (`mira.service.app`).

## 2. Status

| Item | Status | Evidência |
| --- | --- | --- |
| Base `0002` publicada localmente com embeddings reais (`granite-embedding:278m`) | ✅ 2026-11-24 | `make db-publish` no `mira-dados`: 20 de 20 checks do smoke |
| `ia` apontando para o banco do `mira-dados` | ✅ | `.env`: `DATABASE_URL=postgresql://mira:mira@localhost:5433/mira_dados` |
| Parquets do `ia` sincronizados | ✅ | `hash_base()` = `fe31cd63e243…` = `base_sha256` do banco |
| Código do `ia`, sem alteração, lendo o schema publicado | ✅ | `verificar_base=True` aceito; buscas e `obter_trecho` dos ids novos ok (seção 4) |
| Suíte de integração (`test_v4_banco`, `test_v5_orientacao`, `test_documentos`, `test_servico`) | ✅ 2026-11-24 | 114 testes no `mira_dados_teste`; `test_documentos` aceita `guia_148` em diante (Fase 1) |
| Testes de banco protegidos do `mira_dados` publicado | ✅ 2026-11-24 | `url_banco_teste` em `tests/conftest.py`: sem `DATABASE_URL=.../mira_dados_teste`, os 10 testes que criam schema são pulados |
| Nova linha de base do RAG (`v5_rag_ampliado`, T5 + juiz) na base `0002` | ✅ 2026-11-26 (M4) | Seção 4.1; `eval/resultados/*_2026-11-26.json` |
| Ablação do corte por tokens (`mira_exp_palavras`) | ⏳ aguardando publicação no `mira-dados` | Seção 5, passo 3 |
| Filtro por público na busca de trechos (`v5_rag_filtrado`, ADR-035) | ✅ 2026-11-26 | Seção 4.3; trechos fora do perfil de 21/67 para 0/67; `tests/etapas/test_filtro_publico.py` |
| Regras oficiais na orientação (`v5_rag_regras`, `v5_rag_regras_fixas`, ADR-036) | ✅ 2026-12-01 | Seção 4.4; fidelidade estrita de 0,44 para 0,75 (LLM) e 0,88 (fixas); `tests/produto/test_regras_oficiais.py` |
| Escolha do schema por variável de ambiente + metadados do banco no resultado | ✅ 2026-11-24 | `MIRA_SCHEMA` (padrão `mira`); `execucao.banco` no `run_eval`, no juiz e no `comparar_recuperadores`; `tests/integracao/test_schema_banco.py` |
| Gabarito com mais de 40 refeições + juiz validado por pessoas | ⏳ parcela cega revisada e medida (T5, v5, v8 em 2026-12-01); falta a validação do juiz (`docs/revisao/etapa8_juiz_multiagentes-cego.csv`) | `eval/queries_cego.jsonl`; o que preencher em `docs/revisao/fase5_parcela_cega.md` |
| Produtos do Open Food Facts: código de barras e texto com marca (`v9_produtos`, ADR-038, Etapa 9) | 🔧 implementado 2026-12-01; avaliação pendente | `GET /interno/produto/{gtin}`; `tests/produto/test_v9_produtos.py` |
| Multiagentes com LangGraph (`v8_multiagentes`, ADR-037, Etapa 8) | ✅ 2026-12-01 (aguarda decisão da equipe) | Seção 7; erro visível de 15 % para 5 %, silencioso de 13 % para 15 %; `tests/produto/test_v8_multiagentes.py` |

## 3. O que mudou na base (versão `0002` do `mira-dados`)

| | Antes (`0001`, 2026-11-17) | Agora (`0002`, 2026-11-24) |
| --- | ---: | ---: |
| Trechos da base ampliada | 2.394 | 2.424 |
| Trechos acima da janela de 512 tokens (truncados pelo Ollama) | 30 | **0** |
| Trechos do Guia (`trechos` e `guia_trechos`) | 147 | 148 |
| Filtros por trecho (`tema`, `relevancia`, `publico_alvo`, `condicao_saude`) | — | ✅ |
| Regras oficiais do Guia (`mira.regras_oficiais`) | — | 15 |
| Autocomplete por trigramas (`pg_trgm`) | — | ✅ |

- **Corte por tokens reais:** os 30 trechos longos foram divididos em partes. A 1ª parte mantém o `trecho_id`, e as
  demais recebem números novos depois do último do documento (`guia_148`, `cab36_0177`…). Nenhum id antigo sumiu.
  2.364 trechos ficaram idênticos.
- **Inalterados:** `alimentos`, `medidas_caseiras`, `sinonimos` e `grupos_guia` (md5 conferido). O `versao_base` do
  serviço, e portanto o contrato com o `backend`, não muda.
- **Mudaram:** `guia_trechos` e `documentos_trechos`, o que muda o `base_sha256` (os 6 Parquets do `hash_base()`).
- **Curadoria nova ainda não revisada:** público e condição (19 documentos) e as 15 regras estão como
  `proposto_agente`. Em dev entram; em produção (`aprovado_equipe`) ficam nulos até a revisão.
- Detalhes e consultas prontas: `docs/arquitetura/rag_agentes.md` no `mira-dados`.

## 4. Verificação executada (2026-11-24)

Código do `ia` sem alteração, contra o schema `mira` publicado:

```text
base_sha256 aceito pelo ia: fe31cd63e243 | versão 0002
  'macaxeira cozida'         → taco_129 Mandioca, cozida
  'feijão'                   → taco_561 Feijão, carioca, cozido
  'filé de frango grelhado'  → taco_410 Frango, peito, sem pele, grelhado
trechos            grupos(feijões, cereais) → guia_067, guia_069, guia_068, guia_070
trechos_ampliados  grupos(feijões, cereais) → guia_067, cab38_0105, crianca2_0035, guia_069
obter_trecho(guia_148) e obter_trecho(cab36_0177): ok (o padrão de id do TrechoGuia aceita)
```

A busca ampliada, para um prato comum de adulto, trouxe `crianca2_0035` (guia de crianças menores de 2 anos).
É o caso da questão aberta "Filtro por público na base ampliada", que os novos campos resolvem quando a busca
passar a usá-los.

### 4.1 Nova linha de base na `0002` (Fase 2, 2026-11-26)

Máquina: Apple M4, Ollama 0.32.0, `qwen2.5:7b` (digest `845dbda0ea48`, Q4_K_M), temperatura 0, 3 repetições, commit
`85d02a0`. As referências anteriores foram medidas em outras condições: `v5_rag_ampliado` e o juiz em 2026-11-05 (M4,
base de alimentos antiga com 192 itens, trechos `0001`) e o T5 em 2026-11-13 (Linux com RTX 3050, base de alimentos
ampliada, trechos `0001`). Todas as execuções tiveram variação 0 entre repetições.

**Busca isolada, sem LLM** (`recuperacao_2026-11-26.json`): o resultado local é idêntico ao de 2026-11-13 (híbrido:
R@1 0,82, R@3 1,00, MRR 0,90). Medido pela primeira vez no Postgres da `0002`: híbrido com R@1 0,85, R@3 1,00 e
MRR 0,92; vetorial com R@1 0,94. A busca de alimentos não mudou.

**Números do prato** (a base de alimentos é a mesma do dia 13, e só os trechos mudaram):

| Métrica | T5 em 13/11 (Linux) | T5 em 26/11 (M4) | v5 ampliado em 05/11 | v5 ampliado em 26/11 |
| --- | ---: | ---: | ---: | ---: |
| Mapeamento | 79 % | 73 % | 85 % | 82 % |
| Rejeição de ausentes | 67 % | 67 % | 83 % | 50 % |
| MAPE kcal item | 4,6 % | 3,3 % | 2,7 % | 6,7 % |
| MAPE kcal refeição | 3,1 % | **18,6 %** | 12,5 % | 18,6 % |
| Latência p50 / p95 | 9,8 / 19,9 s | 10,5 / 18,8 s | 24,3 / 28,6 s | 25,3 / 41,0 s |
| Tokens/refeição | 1.611 | 1.610 | 4.583 | 4.201 |
| Erro silencioso / visível (T5) | 15 % / 8 % | 13 % / 15 % | — | — |

A piora do T5 **não vem da base `0002`**: os alimentos, os prompts e o gabarito são os mesmos, e a busca isolada não
mudou. A mudança está na LLM, que responde diferente nesta máquina mesmo com o mesmo modelo e temperatura 0:
- q04 "ovos mexidos": o 1º candidato continua `taco_490` (ovo frito, o do gabarito), mas agora a LLM recusa. É a
  maior parte do MAPE.
- q11: a extração passou de "pão integral" para "pão". O 1º candidato vira pão de queijo, e a LLM recusa (recusa
  correta, mas o item é perdido).
- q03 "manteiga": antes a LLM aceitava "Couve, manteiga" (erro silencioso), e agora recusa. É uma melhora.

O MAPE de kcal por refeição usa só 9 refeições, então dois itens perdidos já levam o valor de 3 % para 19 %. O v5 de
05/11 usava a base de alimentos antiga e também não é comparável nos números do prato.

**Orientação** (`orientacao_ampliada_2026-11-26.json`; o juiz rodou duas vezes, com os 93 vereditos iguais):

| Métrica | 05/11 (`0001`) | 26/11 (`0002`) |
| --- | ---: | ---: |
| Refeições com orientação | 15 | 13 |
| Precisão de contexto | 0,62 | 0,64 |
| Fidelidade estrita | 0,54 | 0,46 |
| Fidelidade com parcial | 0,93 | 0,88 |
| Frases julgadas | 28 | 26 |
| Refeições com trecho de outro público (`crianca2`, `cardio`, `instrutivo`) | 9 | 8 |

- q09 (tapioca com queijo coalho) ficou sem orientação: a tapioca agora vai para `taco_551`, que não tem grupo do
  Guia na curadoria. Em 05/11, com a base antiga, ia para `taco_129`.
- q15: a LLM escreveu um número na frase, e o Pydantic recusou a orientação (a regra funcionou).
- As diferenças de fidelidade são de 2 a 3 frases em 26. Ainda não dá para separar o efeito do corte do efeito da
  máquina e da base de alimentos. A ablação `mira_exp_palavras`, no mesmo dia e na mesma máquina, faz essa separação.

### 4.2 Trechos fora do perfil na linha de base (2026-11-26)

Os `trechos_recuperados` do `v5_rag_ampliado_2026-11-26.json` foram cruzados com `publico_alvo` e `condicao_saude`
do schema `mira`, com o perfil "adulto sem condição" (`publico_alvo IN ('geral','adultos') AND condicao_saude IS
NULL`, 980 de 2.424 trechos):

- **21 de 67 trechos (31 %) estão fora do perfil**, e as 14 refeições com trechos têm pelo menos um. A contagem
  anterior (8 refeições) olhava só para `crianca2`, `cardio` e `instrutivo` e deixava de fora os cadernos de condição.
- `cab38_0105` e `cab38_0106` (Caderno de Atenção Básica 38, obesidade) aparecem em 13 refeições. O `cab38_0105` traz
  percentuais ("55% a 75% … devem vir dos carboidratos"), um candidato a explicar a frase com número recusada na q15.
- `crianca2_0035`/`crianca2_0041` (menores de 2 anos): 5 refeições. `instrutivo_0027` (`profissionais_saude`): 2.
  `cardio_0012`: 1.
- Os 148 trechos do Guia são todos `geral` sem condição, então o filtro não remove nenhum deles.

Proposta de filtro: ADR-035 em `DESENVOLVIMENTO.md`. Perfis propostos para as 15 refeições, todos "adulto sem
condição" e "a revisar", porque nenhum texto indica faixa ou condição: `docs/revisao/perfis_queries.csv`. Para
exercitar o caminho da condição, o gabarito ampliado (Fase 5) precisa de refeições com perfil declarado
(ex.: gestante, diabetes).

### 4.3 Filtro por público: `v5_rag_filtrado` (ADR-035, 2026-11-26)

Mesmo dia, máquina, modelo, prompt e gabarito da seção 4.1. Os 15 perfis são "adulto sem condição"
(`queries.jsonl`, campo `perfil`).

| Métrica | `v5_rag_ampliado` | `v5_rag_filtrado` |
| --- | ---: | ---: |
| Trechos fora do perfil | 21 de 67 (31 %) | **0 de 67** |
| Refeições com algum trecho fora do perfil | 14 de 14 | **0 de 14** |
| Refeições com orientação | 13 | **14** (a q15 deixou de ter frase com número) |
| Precisão de contexto | 0,64 | 0,63 |
| Fidelidade estrita | 0,46 | 0,44 |
| Fidelidade com parcial | 0,88 | 0,84 |
| Frases julgadas | 26 | 25 |
| Latência p50 / p95 | 25,3 / 41,0 s | 23,0 / 41,8 s |
| Números do prato (mapeamento, MAPE etc.) | — | idênticos (o filtro não toca no cálculo) |

- **O filtro resolve o problema que se propôs a resolver:** nenhum trecho de bebês, de manuais para profissionais
  ou de cadernos de condição chega a um adulto sem condição declarada.
- **Precisão e fidelidade ficaram iguais** (diferença de 1 a 2 frases em 25). O juiz considera relevante o
  `cab38_0105` ("Diretriz 2: cereais, tubérculos e raízes") para um prato com arroz: o assunto bate, e o juiz não
  avalia o público. O ganho do filtro, portanto, não aparece nessas métricas.
- **A fidelidade baixa tem outra causa:** as 4 frases `nao_apoiada` e a maior parte das `parcial` são conselhos que a
  LLM tira do próprio conhecimento, sem apoio nos trechos ("troque a granola por nozes", "carne de sol por peito
  de frango", "bolo de cenoura por quiabo"). É o alvo da Fase 4 (regras oficiais citadas literalmente).
- Arquivos: `eval/resultados/v5_rag_filtrado_2026-11-26.json`, `orientacao_filtrada_2026-11-26.json`; planilha do
  juiz em `docs/revisao/etapa5_juiz_filtrado.csv`.

Reproduzir:

```bash
python eval/run_eval.py --pipeline v5_rag_filtrado --repeticoes 3
python -m eval.avaliar_orientacao --pipeline v5_rag_filtrado --resultado eval/resultados/v5_rag_filtrado_<data>.json
```

### 4.4 Regras oficiais na orientação (ADR-036, Fase 4)

Pipelines medidos em 2026-11-26 (M4, `qwen2.5:7b`, 3 repetições, perfis "adulto sem condição"); juiz do
`v5_rag_regras` em 2026-12-01, na mesma máquina. Os números do prato são os mesmos do `v5_rag_filtrado`.

| Métrica | `v5_rag_filtrado` | `v5_rag_regras` (LLM) | `v5_rag_regras_fixas` |
| --- | ---: | ---: | ---: |
| Refeições com orientação | 14 | 11 | 13 |
| Sem orientação | 1 sem grupos | 2 sem regra, 2 erros de validação | 2 sem regra |
| Frases por refeição | 1,67 | 1,33 | 1,07 |
| Precisão de contexto | 0,63 | 0,68 | 0,86¹ |
| Fidelidade estrita | 0,44 | **0,75** | 0,88¹ |
| Fidelidade com parcial | 0,84 | 0,95 | 1,00¹ |
| Latência p50 / p95 | 23,0 / 41,8 s | 26,7 / 50,3 s | **11,7 / 18,4 s** |
| Tokens/refeição | 4.245 | 3.844 | 1.881 |

¹ Na variante fixa, a frase é o texto literal da regra, e o juiz vê a regra, então a fidelidade sai alta quase por
construção. A precisão de contexto dela conta só os trechos de origem das regras e não é comparável à das outras.

- **A regra muda a natureza da frase:** em vez de conselhos da própria LLM, cada frase aplica uma recomendação
  do Guia. A fidelidade estrita da variante com LLM vai de 0,44 a 0,75.
- **O custo da LLM aparece nas falhas:** 2 refeições perderam a orientação por saída inválida. É exatamente o
  caso que o grafo de orientação da Etapa 8 cobre, caindo para as regras fixas (ADR-037).
- **As regras fixas são baratas e seguras**, mas genéricas: uma frase por refeição, sem chamada de LLM a mais.
- **2 refeições ficam sem regra** porque os alimentos delas não têm processamento na curadoria (`grupos_guia`).
- Arquivos: `eval/resultados/v5_rag_regras_2026-11-26.json`, `v5_rag_regras_fixas_2026-11-26.json`,
  `orientacao_regras_2026-12-01.json`, `orientacao_regras_fixas_2026-11-26.json`; planilhas do juiz em
  `docs/revisao/etapa5_juiz_regras*.csv`.

Reproduzir:

```bash
for p in v5_rag_regras v5_rag_regras_fixas; do
  python eval/run_eval.py --pipeline $p --repeticoes 3
  python -m eval.avaliar_orientacao --pipeline $p --resultado eval/resultados/${p}_<data>.json; done
```

## 5. Próximos passos — validação do RAG

### Ambiente local (uma vez por máquina)

> **No dia a dia** (depois de reiniciar a máquina ou o Docker), rode só `scripts/subir_ambiente.sh`. Ele sobe o Docker,
> os contêineres do `mira-dados`, confere o Ollama e se a base publicada é a mesma dos Parquets do `ia`. Com
> `--servico`, também inicia o serviço de IA. Ele não carrega o banco: se o Docker tiver sido zerado, mostra os comandos
> do `mira-dados` abaixo.

```bash
# mira-dados
cd ~/data && cp .env.example .env && make up      # Postgres :5433 + SeaweedFS (S3 local)
.venv/bin/python -m mira_dados.ingerir && make data   # dvc pull só com um remote da equipe já populado
make db-publish                                   # com o Ollama rodando
make db-status                                    # anote o base_sha256

# ia
cd ~/ia
# .env: DATABASE_URL=postgresql://mira:mira@localhost:5433/mira_dados
for f in alimentos documentos_trechos grupos_guia guia_trechos medidas_caseiras sinonimos; do
  cp ~/data/data/processed/$f.parquet data/processed/; done
python -c "from mira.busca.repositorios.postgres import hash_base; print(hash_base())"   # = base_sha256
```

> **⚠️ Não fazer no `ia` enquanto ele usa o banco do `mira-dados`**
>
> - `python -m mira.busca.repositorios.postgres carregar`: recria o schema `mira` por conta própria e passa por cima da
>   publicação atômica. Quem carrega o banco é só o `mira-dados`.
> - `dvc repro`: regera `guia_trechos` e `documentos_trechos` com o corte antigo, e o `hash_base()` deixa de bater.
>   O `dvc status` do `ia` mostra esses dois arquivos como modificados, o que é esperado na transição.
> - Testes de banco do `ia`: rodar com `DATABASE_URL=.../mira_dados_teste` (banco descartável), porque eles criam o
>   schema `mira_teste`. Desde a Fase 1, se o `DATABASE_URL` for o `mira_dados`, esses testes são pulados.
> - `MIRA_SCHEMA` diferente de `mira` exige os Parquets daquele schema em `data/processed/`; sem eles o repositório
>   recusa o banco (o `base_sha256` não bate).

### Sequência

1. ✅ **Corrigir `tests/integracao/test_documentos.py:37`** (Fase 1, 2026-11-24).
2. ✅ **Nova linha de base** (2026-11-26, seção 4.1), com o mesmo modelo, temperatura 0 e 3 repetições:
   ```bash
   python -m eval.comparar_recuperadores --postgres
   python eval/run_eval.py --pipeline v5_rag_ampliado --repeticoes 3
   python -m eval.avaliar_orientacao --resultado eval/resultados/v5_rag_ampliado_<data>.json
   ```
   Referência anterior (`orientacao_ampliada_2026-11-05.json`, base `0001`): precisão de contexto **0,62**,
   fidelidade estrita **0,54** (0,93 com parcial), 15 refeições.
3. **Comparar versões de dados:**
   - ✅ schema por `MIRA_SCHEMA` (Fase 1): `MIRA_SCHEMA=mira_exp_palavras python eval/run_eval.py ...`;
   - ✅ o JSON de resultado grava `execucao.banco` = `{schema, metadados}`; o juiz grava também `hash_base_local` e
     `base_local_confere`, porque lê o texto dos trechos dos Parquets locais;
   - ablação do corte por tokens: `mira` contra `mira_exp_palavras`, publicado no `mira-dados` com
     `chunking.max_tokens: null`, no mesmo dia. Em 26/11 o banco só tem `mira` e `mira_anterior`. Comandos para o
     `mira-dados` (a equipe executa, e o `ia` não publica):
     ```bash
     cd ~/data
     # params.yaml: chunking.max_tokens: null   (hoje 512)
     dvc repro
     python -m mira_dados.publicar_postgres --fase staging --schema mira_exp_palavras   # sem swap; o mira fica intacto
     mkdir -p ~/mira_exp_palavras
     cp data/processed/{alimentos,documentos_trechos,grupos_guia,guia_trechos,medidas_caseiras,sinonimos}.parquet ~/mira_exp_palavras/
     # params.yaml: chunking.max_tokens: 512
     dvc repro && make db-status        # o base_sha256 do mira continua fe31cd63e243…
     ```
     No `ia`, depois da publicação: copiar os Parquets de `~/mira_exp_palavras/` para `data/processed/`, conferir
     `hash_base()` com o `base_sha256` do `mira_exp_palavras` e rodar os 4 comandos do passo 2 com
     `MIRA_SCHEMA=mira_exp_palavras`. Em seguida, copiar de volta os Parquets da `0002` (`~/data/data/processed/`) e
     conferir `fe31cd63e243…`.
4. ✅ **Filtro por público** (2026-11-26, seção 4.3, ADR-035): `v5_rag_filtrado`; trechos fora do perfil de 31 % para
   0 %, com precisão de contexto e fidelidade iguais. Para produção, falta a revisão da curadoria de público no
   `mira-dados` (`proposto_agente` → `aprovado_equipe`), sem a qual os campos ficam nulos e o filtro não devolve
   trechos.
5. ✅ **Regras oficiais na orientação** (seção 4.4, ADR-036): fidelidade estrita de 0,44 para 0,75 com a LLM e
   0,88 com as regras fixas. Para produção, falta a revisão das 15 regras no `mira-dados`.
6. **Validação de verdade (equipe):**
   - gabarito com mais de 40 refeições, com uma parcela cega;
   - `veredito_humano` preenchido e `--concordancia` do juiz;
   - curadoria revisada, `status_permitidos: [aprovado_equipe]` no `mira-dados`, republicar e medir de novo.

## 6. Problemas conhecidos

| Problema | Impacto | Encaminhamento |
| --- | --- | --- |
| `hash_base()` e `/interno/metadados` leem os Parquets locais | Sem cópia sincronizada, o banco é recusado e fontes novas (`guia_148`) não aparecem no `/interno/metadados` | Transição: copiar os Parquets. Definitivo: ler trechos e metadados do PostgreSQL |
| `dvc status` do `ia` acusa `guia_trechos`/`documentos_trechos` modificados | Só aviso | Some quando o `ia` deixar de gerar esses arquivos |
| `eval/resultados` anteriores usam a base `0001` | Comparação direta mistura dois efeitos | Ablação do passo 3 |
| Curadoria nova em `proposto_agente` | Filtros e regras não valem para produção | Revisão da equipe |

## 7. Multiagentes com LangGraph (Etapa 8, ADR-037)

Implementado em 2026-12-01 como o pipeline `v8_multiagentes`, com a seção própria no `DESENVOLVIMENTO.md`.
São dois grafos controlados (`StateGraph` com estado Pydantic), um para cada rota do serviço:

| Grafo | Rota | Nós | Dado |
| --- | --- | --- | --- |
| Identificação (`mira/agentes/identificacao.py`) | `/interno/identificar` | extrator → identificação ⇄ recuperação (até 2 por item) → verificador | `alimentos`, `sinonimos` |
| Orientação (`mira/agentes/orientacao.py`) | `/interno/orientar` | orientador (regras oficiais pela LLM) → regras fixas, se a LLM falhar | `trechos_ampliados`, `regras_oficiais`, `grupos_guia` |

Ficam fora desta versão as porções (a conversão em gramas continua em código, `medidas`) e os industrializados
(`produtos_ean`, que espera o código de barras na entrada). As regras fixas não mudam: os números vêm só da base,
o verificador rejeita id fora dos candidatos e toda saída da LLM é validada.

Medição em 2026-12-01 (M4, 3 repetições, mesmo dia que o T5 e o `v5_rag_regras`):

| | T5 | `v5_rag_regras` | `v8_multiagentes` |
| --- | ---: | ---: | ---: |
| Certo / erro visível / erro silencioso | 72 / 15 / 13 % | 77 / 3 / 21 % | 79 / 5 / 15 % |
| MAPE kcal por refeição | 18,6 % | 18,6 % | 7,5 % |
| Refeições com orientação | — | 11 | 13 |
| Fidelidade estrita | — | 0,75 | 0,78 |
| p95 | 21,3 s | 44,2 s | 45,5 s |

Recuperações:

- 16 por repetição, das quais 4 foram aceitas;
- 3 itens corrigidos: manteiga, molho de tomate e pão integral;
- 1 erro novo: ovo mexido → cozido;
- os 4 ausentes da TACO continuaram "não encontrado".

O erro silencioso subiu 1 item, então o critério do ADR-037 não é atendido à risca. A decisão de adotar o
pipeline fica com a equipe, depois da Fase 5 (refeições novas).

Para o backend usar: `POST /interno/identificar {"texto": ..., "pipeline": "v8_multiagentes"}` e
`POST /interno/orientar {..., "perfil": ...}` com o mesmo pipeline, ou `MIRA_PIPELINE=v8_multiagentes`.

## 8. Como voltar ao estado anterior

- `.env`: a linha antiga do `DATABASE_URL` (banco próprio, `:5432/mira`) ficou comentada logo acima da nova.
- Parquets: `dvc checkout data/processed` restaura os do `dvc.lock` do `ia`.
- Banco: `make db-rollback` no `mira-dados` troca `mira` ↔ `mira_anterior` (base `0001`).
