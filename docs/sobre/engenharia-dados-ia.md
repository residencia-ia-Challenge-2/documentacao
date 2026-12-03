# Mira — Engenharia de Dados: Ciclo de Vida e Pipeline Implementativo

!!! info "Documento migrado"
    Como era a engenharia de dados **dentro do `ia`** (ETL próprio com DVC), antes de o ciclo dos dados passar para o `mira-dados`. Migrado do repositório `ia` em 2026-12-03 sem mudança de conteúdo; só os links foram ajustados. O ETL saiu do `ia` na fase 4 do ADR-044; o estado atual está na seção [Dados](../dados/index.md).

Documento de especificação técnica e plano de implementação para estruturar o **ciclo de vida completo dos dados** no repositório `ia`, seguindo padrões de Engenharia de Dados (Arquitetura Medalhão, Data Contracts, Data Quality Gates, Lineage, Publicação Atômica e Privacy-by-Design/LGPD) e respeitando as regras fixas de [`CLAUDE.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/CLAUDE.md).

---

## 1. Diagnóstico do estado atual (De → Para)

Hoje o repositório já possui uma base sólida para o MVP (DVC, Parquets validados com Pydantic, curadoria humana separada em `data/curadoria/` e busca híbrida no PostgreSQL + pgvector), mas o **ciclo de vida ponta a ponta** apresenta lacunas estruturais:

| Dimensão | Estado atual (`feat/mvp-rag`) | Estado alvo (Padrão Eng. de Dados) |
| --- | --- | --- |
| **Orquestração** | [`dvc.yaml`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/dvc.yaml) para em `data/processed/*.parquet`; carga do banco é manual fora do DAG | Pipeline contínuo até a validação e publicação no Serving; `dvc remote` configurado |
| **Catálogo de fontes** | URLs e hashes duplicados entre [`FONTES.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/raw/FONTES.md), [`baixar_fontes.sh`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/scripts/baixar_fontes.sh) e [`documentos.csv`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/curadoria/documentos.csv) | Fonte única da verdade (manifesto único lido pelo script de ingestão e pelo DVC) |
| **Governança de curadoria** | Coluna `status` (`a_revisar`, `proposto_agente`) existe nos CSVs, mas [`base_mvp.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dados/base_mvp.py) ingere tudo sem filtrar | Política de promoção por ambiente (`dev` aceita rascunho; `prod` exige `aprovado_equipe`) |
| **Qualidade de dados (DQ)** | Validação de schema linha a linha (Pydantic) + contagens básicas em `relatorio_base.json` | *Quality Gate* bloqueante entre Gold e Serving (cobertura, nulos, chunks > 512 tokens, integridade) |
| **Separação Batch vs Online** | [`repositorios/postgres.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/repositorios/postgres.py) mistura DDL/carga batch (`carregar()`) com leitura online (`RepositorioPostgres`) | Separação estrita: módulo de publicação (`dados/publicar_postgres.py`) vs repositório de consulta |
| **Publicação no Postgres** | `DROP SCHEMA IF EXISTS mira CASCADE` direto no schema ativo (downtime e sem rollback) | Carga em schema `mira_staging`, checagens pós-carga e troca atômica (`mira_staging` ↔ `mira`) |
| **Feedback Loop (LGPD)** | Inexistente; lacunas ("não encontrado", "sem medida") só aparecem em testes manuais | Captura anonimizada de termos sem match / ajustes de gramas para retroalimentar curadoria e `eval/` |

---

## 2. Normas e padrões aplicados

As definições abaixo orientam toda evolução da camada de dados sem quebrar a comparabilidade das etapas (`v1`–`v5` e `T2`/`T3`/`T5`):

1. **Arquitetura Medalhão + Curadoria explícita:**
   - **Bronze (`data/raw/`):** arquivos originais imutáveis, versionados por DVC e verificados por SHA-256. Nunca editados manualmente.
   - **Silver (`data/interim/`):** extração, limpeza sintática, padronização de tipos e normalização estrutural (TACO, medidas IBGE, sugestões fuzzy).
   - **Curadoria (`data/curadoria/`):** única camada editável por humanos (e nutricionista), versionada no Git com trilha de aprovação (`status`, `origem`, `revisado_por`, `revisado_em`).
   - **Gold (`data/processed/`):** datasets analíticos e prontos para consumo (alimentos, medidas, sinônimos, grupos do Guia, trechos chunked), aprovados por *Quality Gate*.
   - **Serving (`PostgreSQL + pgvector`):** índices `GIN` (`tsvector`) e `HNSW` (`vector`), publicados de forma atômica.
2. **Contratos de Dados (Data Contracts):**
   - Toda fronteira entre camadas é validada por modelos Pydantic ([`dominio/modelos.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dominio/modelos.py) e [`dominio/orientacao.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dominio/orientacao.py)) e metadados de versão (`schema_version`, `base_sha256`, `modelo_embeddings`).
3. **Idempotência e Reprodutibilidade:**
   - Reexecutar qualquer estágio com as mesmas entradas e `params.yaml` deve produzir exatamente os mesmos artefatos (determinismo) e mesmo `base_sha256`.
4. **Quality Gates antes do Serving:**
   - Nenhum dado Gold chega ao banco sem passar por verificações automáticas de integridade referencial, cobertura mínima e limites do modelo de embeddings (ex.: 512 tokens para `granite-embedding:278m`).
5. **Privacidade by Design (LGPD — Regra fixa 9):**
   - O feedback loop nunca armazena texto livre completo da refeição, ID de usuário ou metadados identificáveis — apenas o **termo alimentar normalizado** e o **evento de falha/ajuste**.
6. **Rastreabilidade por ADRs:**
   - Alterações em regras compartilhadas (conversão de unidades, schemas de `dominio/`, critérios de curadoria ou troca de modelo de embeddings) exigem novo ADR em [`DESENVOLVIMENTO.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/docs/DESENVOLVIMENTO.md).

---

## 3. Desenho da arquitetura do ciclo de vida dos dados

### 3.1 Visão macro end-to-end (Medalhão → Serving → Feedback)

```mermaid
flowchart TB
    subgraph EXT["Fontes Externas Oficiais"]
        F1["TACO 4a ed. (.xls)"]
        F2["IBGE POF 2008-2009 (.zip)"]
        F3["Guia Alimentar + 18 Pubs MS (.pdf)"]
        F4["Expansão futura: TBCA / Medidas"]
    end

    subgraph BRONZE["1. Bronze — data/raw/ (DVC + SHA-256)"]
        RAW["Arquivos brutos imutáveis<br/>+ catálogo único de fontes"]
    end

    subgraph SILVER["2. Silver — data/interim/ (Padronização)"]
        S_TACO["taco.parquet<br/>(597 alimentos, marcadores Tr/NA/*)"]
        S_IBGE["ibge_medidas.parquet<br/>(11.801 medidas, chave composta)"]
        S_FUZZY["ligacoes_sugeridas.csv<br/>(candidatos fuzzy TACO-IBGE)"]
    end

    subgraph CUR["3. Governança & Curadoria — data/curadoria/ (Git)"]
        C_ALIM["alimentos_mvp + ampliacao"]
        C_LIG["ligacoes + sinonimos (status aprovado/revisar)"]
        C_GUIA["grupos_guia + documentos.csv"]
    end

    subgraph GOLD["4. Gold — data/processed/ (Consolidação + DQ Gate)"]
        G_PARQ["alimentos · medidas_caseiras · sinonimos<br/>grupos_guia · guia_trechos · documentos_trechos"]
        DQ{"Data Quality Gate<br/>(dq_check.py)"}
        DQ_REP["relatorio_dq.json<br/>(cobertura, nulos, tokens > 512)"]
    end

    subgraph SERVING["5. Serving — PostgreSQL 17 + pgvector"]
        STG["Schema mira_staging<br/>(embeddings + tsvector + HNSW/GIN)"]
        PROD["Schema mira (Ativo)<br/>Swap atômico após Smoke Test"]
    end

    subgraph APP["6. Consumo & Feedback Loop (LGPD)"]
        API["FastAPI + Pipelines RAG<br/>(leitura apenas em mira.*)"]
        FB["Eventos anonimizados:<br/>não encontrado / sem medida / recálculo"]
    end

    EXT -->|"ingestão + hash"| RAW
    RAW -->|"taco.py / medidas.py"| S_TACO & S_IBGE
    S_TACO & S_IBGE -->|"ligacoes.py"| S_FUZZY
    S_FUZZY -.->|"revisão humana / nutricionista"| C_LIG
    S_TACO & S_IBGE & CUR -->|"base_mvp.py / grupos_guia.py"| G_PARQ
    RAW & C_GUIA -->|"guia.py / documentos.py"| G_PARQ
    G_PARQ --> DQ
    DQ --> DQ_REP
    DQ -->|"Aprovado"| STG
    STG -->|"Smoke Test OK → Swap"| PROD
    PROD --> API
    API -->|"termos anônimos"| FB
    FB -.->|"prioriza backlog"| CUR
```

### 3.2 Desenho do pipeline implementativo (DAG + Publicação Atômica)

O desenho abaixo mostra como o pipeline executável (`dvc.yaml` + publicação no PostgreSQL) deve ser implementado para remover o acoplamento atual e evitar indisponibilidade do banco:

```mermaid
flowchart LR
    P["params.yaml<br/>base.ampliada<br/>base.incluir_distratores<br/>curadoria.apenas_aprovados<br/>embeddings.max_tokens"]

    subgraph DVC["DAG DVC (dvc.yaml)"]
        E0["0. verificar_fontes<br/>(manifesto único + SHA-256)"]
        E1["1a. taco<br/>mira.dados.taco"]
        E2["1b. medidas_ibge<br/>mira.dados.medidas"]
        E3["2. sugerir_ligacoes<br/>mira.dados.ligacoes"]
        E4["3a. base_mvp<br/>mira.dados.base_mvp"]
        E5["3b. grupos_guia<br/>mira.dados.grupos_guia"]
        E6["3c. guia + documentos<br/>mira.dados.documentos"]
        E7["4. validar_qualidade<br/>mira.dados.qualidade (DQ Gate)"]
    end

    subgraph PUB["Publicação no Banco (mira.dados.publicar_postgres)"]
        B1["Gerar embeddings em lote<br/>(cache por hash do texto)"]
        B2["Carga em mira_staging<br/>(DDL + COPY/executemany + GIN/HNSW)"]
        B3["Smoke Test no staging<br/>(contagens, base_sha256, 3 queries)"]
        B4["Transação atômica:<br/>mira → mira_anterior<br/>mira_staging → mira"]
    end

    P --> E4 & E5 & E7
    E0 --> E1 & E2 & E6
    E1 & E2 --> E3
    E1 & E2 --> E4
    E4 --> E5
    E4 & E5 & E6 --> E7
    E7 -->|"Passou no Gate"| B1
    B1 --> B2 --> B3 --> B4
```

---

## 4. Especificação detalhada por camada do pipeline

### 4.1 Camada Bronze — Manifesto único de fontes e DVC remoto

- **Problema atual:** URLs e SHA-256 aparecem repetidos em [`FONTES.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/raw/FONTES.md), [`scripts/baixar_fontes.sh`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/scripts/baixar_fontes.sh) e [`data/curadoria/documentos.csv`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/curadoria/documentos.csv); além disso, [`.dvc/config`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/.dvc/config) não tem remoto configurado.
- **Implementação alvo:**
  1. Manter um manifesto estruturado de fontes tabulares (`data/curadoria/fontes_tabelas.csv`) no mesmo padrão de `data/curadoria/documentos.csv` (`fonte_id`, `arquivo`, `url`, `sha256`, `licenca`, `obtido_em`).
  2. Substituir a lista hardcoded de `baixar_fontes.sh` por um módulo Python (`python -m mira.dados.ingerir`) que lê os dois manifestos, baixa os arquivos ausentes, valida o SHA-256 e falha imediatamente em caso de divergência.
  3. Configurar um **`dvc remote`** da equipe (S3, GCS ou Google Drive) para que `dvc pull` restaure `raw/`, `interim/` e `processed/` sem depender das URLs externas originais estarem no ar.

### 4.2 Camada Curadoria — Máquina de estados e filtro por ambiente

- **Problema atual:** existem **136 de 171 ligações** TACO–IBGE pendentes de revisão humana, e `base_mvp.py` não lê a coluna `status`.
- **Padrão de estados para todos os CSVs de `data/curadoria/`:**
  - `proposto_agente`: gerado por script/LLM, ainda não inspecionado.
  - `a_revisar`: sinalizado com ressalva conhecida (ex.: preparação aproximada no IBGE).
  - `aprovado_equipe`: revisado por membro da equipe.
  - `validado_especialista`: revisado por nutricionista.
- **Regra implementativa no `params.yaml`:**
  ```yaml
  curadoria:
    status_permitidos: ["aprovado_equipe", "validado_especialista"] # em dev pode incluir "a_revisar"
  ```
  - Em `prod`, apenas registros aprovados entram em `data/processed/`; em `dev/experimentos`, a equipe pode habilitar `a_revisar` de forma explícita e rastreável no `relatorio_dq.json`.

### 4.3 Camada Gold — Data Quality Gate (`mira.dados.qualidade`)

Criar um estágio dedicado no `dvc.yaml` (`validar_qualidade`) logo após `base_mvp`, `grupos_guia` e `documentos`. Ele lê `data/processed/` e grava `data/processed/relatorio_dq.json`, **falhando com exit code ≠ 0** se qualquer invariante crítica quebrar:

| Categoria | Regra verificada | Ação no Gate |
| --- | --- | --- |
| **Integridade referencial** | Todo `alimento_id` em `medidas_caseiras`, `sinonimos` e `grupos_guia` existe em `alimentos.parquet`; todo `documento_id` em `documentos_trechos` existe em `documentos.csv` | **Bloqueante** |
| **Unicidade** | Sem duplicatas em `(alimento_id)`, `(alimento_id, medida)`, `(alimento_id, termo_normalizado)` e `(trecho_id)` | **Bloqueante** |
| **Sanidade nutricional** | Todos os nutrientes ≥ 0; itens `exigido_mvp` têm `kcal` não nulo (exceto casos explicitamente listados como conhecidos, ex.: leite integral TACO) e ≥ 1 medida caseira | **Bloqueante** |
| **Janela de Embeddings** | Mede quantos trechos excedem `embeddings.max_tokens` (512 no `granite-embedding:278m`; hoje são 30 de 2.394). Alerta ou bloqueia conforme threshold em `params.yaml` | **Alerta / Configurável** |
| **Cobertura e Drift** | Registra % de alimentos com medida caseira por grupo TACO, % de nulos por nutriente (ex.: fibra) e % de trechos por `tema`/público | **Métrica observada** |

> **Observação:** corrigir o chunking dos 30 trechos acima de 512 tokens em [`guia.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dados/guia.py) / [`documentos.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dados/documentos.py) (hoje o corte usa contagem de palavras `160–265`, mas textos com siglas/pontuação geram > 1,9 token/palavra).

### 4.4 Camada Serving — Separação Batch vs Online e Publicação Atômica

1. **Separar responsabilidades de código:**
   - **`src/mira/dados/publicar_postgres.py`** (batch/ETL): cria schema, calcula embeddings, cria índices (`GIN`, `HNSW`), roda smoke tests e faz o swap atômico.
   - **`src/mira/repositorios/postgres.py`** (online/runtime): apenas implementa `RepositorioAlimentos` e `RepositorioGuiaPostgres` (leitura + `BuscaHibrida`), sem lógica de DDL ou carga.
   - Remover artefatos soltos de `data/processed/` (como `documentos_catalogo.csv`, garantindo que todo arquivo gerado esteja declarado em `outs:` do `dvc.yaml`).

2. **Protocolo de Publicação Atômica (Zero-Downtime):**
   Em vez de `DROP SCHEMA mira CASCADE` no schema em uso pela API:
   ```sql
   -- 1. Carga completa no schema isolado
   DROP SCHEMA IF EXISTS mira_staging CASCADE;
   CREATE SCHEMA mira_staging;
   -- (cria tabelas, popula dados/embeddings, cria índices GIN e HNSW, roda ANALYZE)

   -- 2. Smoke tests em mira_staging (contagens > 0, metadados.base_sha256 confere, 3 buscas retornam > 0)

   -- 3. Troca atômica em uma única transação (bloqueio de milissegundos)
   BEGIN;
     DROP SCHEMA IF EXISTS mira_anterior CASCADE;
     ALTER SCHEMA mira RENAME TO mira_anterior;       -- se mira existir
     ALTER SCHEMA mira_staging RENAME TO mira;
   COMMIT;
   ```
   - Benefícios: a API não cai durante os minutos de vetorização/criação de índices HNSW, e se a nova carga tiver regressão, o rollback para `mira_anterior` é imediato.
   - Acrescentar na tabela `mira.metadados`: `versao_schema`, `dq_aprovado` (`true/false`), `params_hash` e `ampliada` (`true/false`).

3. **Suporte a filtro por público na tabela `trechos_ampliados`:**
   - Incluir `tema` e `relevancia` diretamente (ou via join indexado com `mira.documentos`) na consulta de [`RepositorioGuiaPostgres`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/repositorios/postgres.py) para permitir filtro por perfil/contexto e evitar recomendações fora de público.

### 4.5 Camada Pós-Serving — Feedback Loop com LGPD

Sem alterar a API pública imediatamente, prever a coleta estruturada de **sinais de lacuna de dados** (sem armazenar o texto livre da refeição):

- **Eventos a registrar (apenas termos normalizados + contagem agregada):**
  1. `item_nao_encontrado`: consulta normalizada que terminou em `null` no `T5` / `v4` (alimenta `sinonimos.csv` e fila de novos alimentos/TBCA).
  2. `alimento_sem_medida`: `alimento_id` + `unidade_extraida` quando o item cai em "sem medida caseira" (prioriza ligações TACO ↔ IBGE faltantes).
  3. `ajuste_gramas_usuario`: `alimento_id` + `unidade_original` + `gramas_ajustadas` vindas do `/v1/recalcular` (ajuda a validar porções padrão com nutricionista).

---

## 5. Estrutura alvo de arquivos em `src/mira/dados/`

```text
src/mira/
├── dados/
│   ├── ingerir.py             # NOVO: download + conferência SHA-256 via manifesto único
│   ├── taco.py                # Bronze → Silver (TACO)
│   ├── medidas.py             # Bronze → Silver (IBGE)
│   ├── ligacoes.py            # Silver: sugestão fuzzy TACO ↔ IBGE
│   ├── base_mvp.py            # Silver + Curadoria (filtrada por status) → Gold (alimentos, medidas, sinônimos)
│   ├── guia.py                # Bronze → Gold (trechos do Guia, respeitando limite real de tokens)
│   ├── documentos.py          # Bronze → Gold (trechos das publicações MS, respeitando limite real de tokens)
│   ├── grupos_guia.py         # Gold (alimento → grupo do Guia e processamento)
│   ├── qualidade.py           # NOVO: Data Quality Gate + geração de relatorio_dq.json
│   ├── publicar_postgres.py   # NOVO: extraído de postgres.py (DDL, carga em mira_staging, smoke test, swap)
│   └── carregar.py            # Leitura dos Parquets Gold em objetos de domínio
└── repositorios/
    ├── base.py                # Protocol RepositorioAlimentos
    ├── local.py               # Etapa 2 (memória)
    ├── framework.py           # Etapa 3 (LangChain)
    └── postgres.py            # Apenas runtime online (consulta SQL + BuscaHibrida)
```

---

## 6. Plano de implementação em fases e critérios de aceite

Cada fase deve gerar um PR pequeno, com testes sem rede passando (`pytest`) e atualização de ADR quando alterar regras compartilhadas.

### Fase 1 — Limpeza de fronteiras e Quality Gate (Curto prazo, alto impacto)
- [ ] Extrair carga/DDL/CLI de [`repositorios/postgres.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/repositorios/postgres.py) para `dados/publicar_postgres.py` (mantendo alias temporário na CLI para não quebrar scripts existentes).
- [ ] Implementar `dados/qualidade.py` e adicioná-lo como estágio `validar_qualidade` no [`dvc.yaml`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/dvc.yaml).
- [ ] Remover ou incorporar ao DVC o arquivo não rastreado `data/processed/documentos_catalogo.csv`.
- [ ] Ajustar chunking em `guia.py`/`documentos.py` para garantir **0 trechos > 512 tokens** (ou split preventivo antes do embedding).
- **Aceite:** `dvc repro` executa até `validar_qualidade`, gera `relatorio_dq.json` com zero erros bloqueantes e `pytest` passa integralmente.

### Fase 2 — Publicação atômica e Governança de Curadoria
- [ ] Implementar carga em `mira_staging` + smoke test + swap atômico (`mira_staging` → `mira` / `mira_anterior`) em `dados/publicar_postgres.py`.
- [ ] Adicionar filtro configurável de `status` em `base_mvp.py` via `params.yaml` (`curadoria.status_permitidos`).
- [ ] Concluir revisão humana das **136 ligações pendentes** (`ligacoes_ampliacao.csv`) e das **5 linhas** de `grupos_guia.csv`.
- **Aceite:** simular carga com erro proposital no staging e comprovar que o schema `mira` ativo permanece intacto e a API continua respondendo; simular carga válida e validar troca sem erro na API.

### Fase 3 — Reprodutibilidade remota e Manifesto único
- [ ] Criar `data/curadoria/fontes_tabelas.csv` e `mira.dados.ingerir`, eliminando URLs duplicadas em `baixar_fontes.sh`.
- [ ] Configurar `dvc remote` da equipe em `.dvc/config` e validar `dvc pull` em ambiente limpo.
- [ ] Adicionar checagem de `dvc status` e execução de `test_etl.py` / `test_documentos.py` no workflow de CI.
- **Aceite:** clone limpo do repositório consegue baixar dados com `dvc pull` (ou `python -m mira.dados.ingerir`) e reproduzir toda a base sem intervenção manual.

### Fase 4 — Expansão da base de conhecimento e Feedback Loop
- [ ] Avaliar termos de uso da **TBCA** (questão em aberto no diário) e modelar novo conector Silver (`dados/tbca.py`) mantendo `alimento_id` prefixado por fonte (`taco_<id>`, `tbca_<id>`).
- [ ] Priorizar ampliação de **medidas caseiras** para os grupos de menor cobertura (carnes e pescados) e itens frequentes sem medida.
- [ ] Expor filtro por `tema`/público na busca documental (`RepositorioGuiaPostgres`) e implementar coleta anônima de termos sem match / sem medida para alimentar a curadoria contínua.
- **Aceite:** aumento mensurável da cobertura de medidas (> 27 % atual) e validação em conjunto cego de avaliação (40+ refeições), sem degradação de Recall@3 nem aumento de erro silencioso.

---

## 7. Novos ADRs recomendados para registrar em `DESENVOLVIMENTO.md`

Quando cada fase iniciar, registrar formalmente na tabela de ADRs:
- **ADR-035:** Política de publicação atômica no PostgreSQL (`mira_staging` → `mira` + `mira_anterior`) e separação entre `dados/publicar_postgres.py` (batch) e `repositorios/postgres.py` (online).
- **ADR-036:** Governança de curadoria (`status_permitidos` via `params.yaml`) e *Data Quality Gate* (`dados/qualidade.py`) obrigatório antes da carga.
- **ADR-037:** Estratégia de prefixação multi-fonte (`taco_`, `tbca_`) e regras de desempate caso um mesmo alimento exista em mais de uma tabela oficial.
