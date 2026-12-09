# Documentação Técnica — Mira (FoodScan)

Esta página consolida a **Documentação Técnica** da solução **Mira (FoodScan)** (**Grupo 13 · Challenge II · Residência em IA**), reunindo a arquitetura de alto nível, a stack tecnológica completa e os procedimentos de execução local, homologação e implantação em produção.

---

## 1. Arquitetura de Alto Nível da Solução

### 1.1 Visão Geral e Princípio Fundamental

O **Mira (FoodScan)** automatiza o diário alimentar convertendo descrições em texto livre, fotos de pratos ou códigos de barras em itens alimentares identificados, gramas, calorias, macronutrientes e orientação qualitativa baseada no **Guia Alimentar para a População Brasileira** e em 18 publicações do Ministério da Saúde.

!!! abstract "A LLM entende e escolhe; os números vêm da base"
    A LLM nunca gera valores nutricionais. Todo cálculo é determinístico em código, a partir de fontes oficiais (TACO 4ª ed., IBGE POF 2008-2009 e Open Food Facts):

    ```text
    nutriente = gramas × (valor por 100 g / 100)
    ```

### 1.2 Arquitetura em Camadas e Componentes

O ecossistema é organizado em **camadas desacopladas** distribuídas em repositórios independentes. Cada camada acessa apenas a inferior por meio de contratos HTTP ou protocolos Python/Pydantic, e os clientes finais nunca acessam diretamente bancos de dados, modelos de IA ou serviços internos.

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

### 1.3 Responsabilidades por Repositório

| Repositório / Componente | Dono de quê | O que NÃO faz |
| --- | --- | --- |
| **`app-celular`** | App Android Flutter (`br.com.foodscan.mira`), leitura local de código de barras (`mobile_scanner`), captura de foto, armazenamento criptografado do token (`flutter_secure_storage`) e geração local de PDF A4. | Não acessa bancos de dados, `ia` ou `ModeloVisao` diretamente. |
| **`backend`** | API pública `/v1/*`, autenticação Argon2id + sessões de 90 dias, questionário LGPD, guardrails determinísticos de entrada (`< 1 ms`), conversão IBGE e cálculo determinístico TACO (`Decimal`), validação de `versao_base` (SHA-256), consulta ao Open Food Facts e demo Streamlit. | Não hospeda LLM nem pipelines de treinamento/ETL. |
| **`ia`** | Serviço interno `/interno/*` (porta `8001`), extração e confirmação semântica com `qwen2.5:7b`, busca híbrida (`GIN` + `pgvector HNSW` + `RRF`), grafos LangGraph (`v8_multiagentes`), orientação com fontes do Guia/MS, guardrails de saída e suíte de avaliação (`eval/`). | Não calcula números finais para o usuário final e (após ADR-044 Fase 4) não executa ETL nem DDL. |
| **`ModeloVisao`** | Serviço privado FastAPI (porta `8002` / `18084`) com `YOLOv8s-seg` em CPU para sugerir até 12 categorias visuais de alimentos a partir de imagens Base64. | Não estima gramas, volume ou calorias. |
| **`data` (`mira-dados`)** | Ingestão Bronze (manifestos + SHA-256), ETL medalhão (`Silver` → `Gold`), curadoria humana em Git, Data Quality Gate (35 regras bloqueantes + 7 alertas), migrações Alembic (`0001`, `0002`), DAG Airflow e publicação atômica (`staging` → `smoke` → `swap`). | Não contém API pública, prompts de LLM ou gabarito de avaliação (`eval/`). |
| **`documentacao`** | Site MkDocs Material publicado no GitHub Pages (`https://residencia-ia-challenge-2.github.io/documentacao/`). | Não contém código de aplicação. |

### 1.4 Fluxos Principais de Operação

1. **Canal 1 — Texto livre (MVP / `v5_rag_completo` e `v8_multiagentes`):**
   - O app envia `POST /v1/analisar-refeicao` (`orientar: false`) para priorizar a resposta numérica.
   - O `backend` executa guardrails determinísticos de entrada (`verificar_texto_refeicao()`), retornando HTTP `422` em casos de *prompt injection*, pedido de prescrição ou alertas clínicos (`alerta_saude_profissional`).
   - O `backend` chama `POST /interno/identificar` no `ia`:
     - **Extração (LLM):** converte o texto em `ItemExtraido` (nome, quantidade, unidade), validado por Pydantic.
     - **Busca híbrida (Código):** combina busca lexical (`GIN`/BM25) + vetorial (`pgvector` com `granite-embedding:278m`) via **RRF** (e trigramas `pg_trgm` no `v8`), retornando candidatos TACO (`Recall@3 = 1,00`).
     - **Escolha restrita (LLM):** `qwen2.5:7b` seleciona apenas um `alimento_id` pertencente à lista de candidatos (`Literal`) ou `null`. No `v8_multiagentes`, itens recusados disparam até 2 novas buscas (máx. 4 por refeição).
   - O `backend` valida `versao_base` (SHA-256 de `alimentos` e `medidas_caseiras`, retornando `503` se divergir) e confirma que `alimento_id` pertence aos candidatos (`502` se violado), converte medidas caseiras IBGE em gramas e calcula nutrientes via TACO preservando `null` (itens pendentes recebem status `sem_medida` ou `sem_alimento`).
   - Em seguida, o app dispara `POST /v1/orientar`: o `backend` envia o resultado + `perfil_usuario` para `POST /interno/orientar`, que recupera trechos do Guia Alimentar / MS, gera até 2 frases qualitativas sem números citando `trecho_id` (ou usa regras fixas como contingência no `v8`), aplica `filtrar_orientacao` e retorna ao app após o `backend` verificar via `completar()` que itens e totais não foram alterados.
   - Ajustes manuais de alimento ou gramas acionam `GET /v1/alimentos` e `POST /v1/recalcular` de forma 100% determinística, sem acionar a LLM.

2. **Canal 2 — Foto do prato (com confirmação humana e porção padrão estimada):**
   - O app redimensiona a foto (até `1600 px`, JPEG qualidade 80, máx. `3 MB`) e envia em Base64 para `POST /v1/identificar-foto`.
   - O `backend` aciona `POST /identificar` no `ModeloVisao`, que retorna rótulos sem duplicação (`CarneV/B/P` unificados em `"carne"`; `Vegetais_Cru/Cozidos` em `"vegetais"`).
   - O usuário revisa, especifica alimentos, preparo e medidas antes de enviar para `POST /v1/analisar-refeicao`.

3. **Canal 3 — Código de barras (Produtos industrializados):**
   - O app lê EAN/GTIN (8, 12, 13 ou 14 dígitos) localmente na câmera via `mobile_scanner` e consulta `GET /v1/produtos/{codigo}` (atualmente via API ao vivo do Open Food Facts com cache de 1 h e limite de 15 req/min; a base `mira-dados` já possui `26.389` produtos validados em `produtos_ean`).
   - O cálculo de porção usa `Decimal` em `POST /v1/produtos/calcular` com atribuição ODbL.

### 1.5 Garantias de Segurança, Integridade e Privacidade (LGPD)

- **Isolamento de bancos:** o banco `contas` (usuários, Argon2id, sessões Bearer de 90 dias, questionário de saúde) é fisicamente separado do banco `rag` (base nutricional e trechos).
- **Privacidade por construção:** APIs iniciam com `--no-access-log`, Caddy descarta logs (`output discard`), respostas enviam `Cache-Control: no-store`, e nenhuma refeição real de usuário ou dado identificável é versionada no Git ou incluída no recorte do Open Food Facts.
- **Consentimento e perfil:** cadastro exige aceite explícito dos termos LGPD (`termos_versao: "2026-12-v1"`); código de recuperação de 4 dígitos tem bloqueio após 5 tentativas erradas.
- **Contratos rígidos:** schemas Pydantic com `extra="forbid"` e `allow_inf_nan=False`; Swagger/OpenAPI bloqueados em produção (`404` no Caddy e no `ModeloVisao`).

Ver também: [Arquitetura](../architecture/index.md), [Pipeline de uma refeição](../architecture/pipeline-refeicao.md), [RAG e multiagentes](../ia/rag-multiagentes.md) e [Arquitetura de dados](../dados/index.md).

---

## 2. Stack Tecnológica Utilizada

Detalhamento completo por camada (ver também [Stack tecnológica](stack.md)):

### 2.1 Aplicativo Móvel (`app-celular`)

| Camada | Tecnologia / Biblioteca | Versão | Uso no Projeto |
| --- | --- | --- | --- |
| SDK e Linguagem | Flutter / Dart | Dart `^3.13.7` | App Android (`br.com.foodscan.mira` e `.debug`). |
| Interface e Tipografia | Material Design, `flutter_svg`, `Inter`, `JetBrains Mono` | `flutter_svg ^2.3.2` | Tema visual com fontes embarcadas offline. |
| Cliente HTTP | `http` | `^1.6.0` | Cliente REST (`ApiClient`) com timeout de 180 s, sem retries em `POST`, HTTPS estrito em release. |
| Armazenamento Seguro | `flutter_secure_storage` | `^11.2.0` | Persistência criptografada do token Bearer e perfil offline. |
| Código de Barras | `mobile_scanner` | `^7.5.0` | Leitura 100% local de EAN/GTIN pela câmera. |
| Captura de Fotos | `image_picker` | `^1.2.1` | Câmera/galeria com redimensionamento até 1600 px (máx. 3 MB). |
| Exportação PDF | `pdf` + `MethodChannel` | `^3.13.1` | Geração local de relatório A4 da refeição analisada. |
| Qualidade e Testes | `flutter_lints`, `flutter_test`, `integration_test` | `flutter_lints ^6.0.0` | Análise estática, testes de widget e integração. |
| Descoberta em Debug | Broadcast UDP (porta `45873`) | — | Descoberta automática do servidor na rede Wi-Fi no sabor Debug. |

### 2.2 API Pública, Regras de Negócio e Demo Web (`backend`)

| Camada | Tecnologia / Biblioteca | Versão | Uso no Projeto |
| --- | --- | --- | --- |
| Runtime e API | Python, FastAPI, Uvicorn, Pydantic | Python `>=3.11` (`3.12-slim`), FastAPI `>=0.115`, Uvicorn `>=0.30`, Pydantic `>=2.7` | Gateway `/v1/*`, `--no-access-log`, validação estrita (`extra="forbid"`, `allow_inf_nan=False`). |
| Cliente Interno | HTTPX | `>=0.27` | Comunicação com `ia` (`/interno/*`), `ModeloVisao` (`/identificar`) e Open Food Facts. |
| Autenticação e Banco | `argon2-cffi`, SQLAlchemy, `psycopg[binary]` | Argon2 `>=25.1`, SQLAlchemy `>=2,<3`, psycopg `>=3.2,<4` | Argon2id (`time_cost=2`, `memory_cost=19456`), tokens SHA-256 (90 dias), rate limit IP/usuário, middleware de payload (`128 KiB` padrão / `4,3 MiB` foto). |
| Guardrails de Entrada | Regex determinístico (`guardrails.py`) | Próprio (`< 1 ms`) | Bloqueio imediato (HTTP `422`) de *prompt injection*, prescrição e alertas clínicos. |
| Cálculo Nutricional | Pandas, PyArrow, `Decimal` (stdlib) | Pandas `>=2.2`, PyArrow `>=15` | Leitura de Parquets, checagem SHA-256 contra a IA e cálculo exato TACO/IBGE/produtos. |
| Interface Web (Demo) | Streamlit | `>=1.40` | `app/streamlit_app.py` para demonstração comparativa dos pipelines (`v1` a `v5`). |

### 2.3 Serviço Interno de IA, RAG e Multiagentes (`ia`)

| Camada | Tecnologia / Biblioteca | Versão | Uso no Projeto |
| --- | --- | --- | --- |
| Runtime e API Interna | Python, FastAPI, Uvicorn, Pydantic | Python `>=3.11` (`3.12-slim`), FastAPI `>=0.115`, Uvicorn `>=0.30`, Pydantic `>=2.7` | Rotas `/interno/*` com pool de instâncias por pipeline (`MIRA_INSTANCIAS`). |
| LLM Local | **Qwen 2.5 7B** via **Ollama** | `qwen2.5:7b` (`temperature=0`, ADR-014/032) | Extração de itens, confirmação/escolha entre candidatos e orientação qualitativa. |
| Embeddings | **Granite Embedding 278M** via **Ollama** | `granite-embedding:278m` | Vetores de 768 dimensões com janela máxima de 512 tokens. |
| RAG e Multiagentes | PostgreSQL 17 + `pgvector`, LangChain, LangGraph, `rank_bm25`, `numpy`, `rapidfuzz` | `pgvector:0.8.7-pg17-bookworm`, `langchain >=1.4`, `langchain-ollama >=1.1`, `rank_bm25 >=0.2.2` | Busca híbrida (full-text `GIN` + vetorial `HNSW` + RRF + `pg_trgm`) e grafos `StateGraph` (`v8_multiagentes`). |
| Guardrails de Saída | Filtro determinístico (`dominio/guardrails.py`) | Próprio (`< 1 ms`) | Bloqueio pós-LLM de prescrição clínica, tom punitivo e conflitos com restrições alimentares. |
| Testes e Qualidade | `pytest`, `ruff` | `pytest >=8`, `ruff >=0.5` | 239 testes (offline com LLM falsa), verificação de camadas (`test_arquitetura.py`) e lint. |

### 2.4 Visão Computacional (`ModeloVisao`)

| Camada | Tecnologia / Biblioteca | Versão | Uso no Projeto |
| --- | --- | --- | --- |
| API e Imagem | Python, FastAPI, Uvicorn, Pillow | `3.12-slim`, FastAPI `0.162.0`, Uvicorn `0.54.0` | `POST /identificar` (Base64 JPEG/PNG/WebP até 3 MiB e 20 MP), transposição EXIF, Swagger desabilitado. |
| Motor de Inferência | PyTorch (CPU) + Ultralytics **YOLOv8s-seg** | `torch 2.9.1`, `torchvision 0.24.1`, `ultralytics 8.4.212` | Segmentação/detecção em 12 classes visuais (`conf=0.40`, mín. `0.25`), serialização com `threading.Lock` (licença **AGPL-3.0**). |

### 2.5 Engenharia de Dados, Persistência, Infraestrutura e Documentação

| Camada | Ferramenta / Tecnologia | Versão / Equivalente AWS | Papel na Solução |
| --- | --- | --- | --- |
| Banco de Dados | PostgreSQL 17 + `pgvector` + `unaccent` + `pg_trgm` | `pgvector:0.8.7-pg17-bookworm` / Amazon RDS | Bancos isolados `contas` e `rag` em produção; local `mira-dados` na porta `5433`. |
| ETL e Contratos | Python, Pandas, PyArrow, DuckDB, PyMuPDF, `xlrd`, RapidFuzz, Pydantic, Pandera | Pandas `3.1.1`, PyArrow `26.0.1`, DuckDB `2.0`, PyMuPDF `2.1`, Pandera `0.36`, Pydantic `2.14.3` | Processamento medalhão (`Bronze` → `Silver` → `Gold`), parsing TACO/IBGE/PDF/OFF, 35 regras bloqueantes de Data Quality. |
| Migrações DDL | Alembic | `1.20` | Revisões `0001_schema_inicial` e `0002_filtros_rag_regras_trgm` parametrizadas por schema. |
| Data Lake e Versionamento | SeaweedFS + DVC | SeaweedFS `4.52` (S3 local `:8333`), DVC `3.67.1` / Amazon S3 | Remote `s3://mira-dados/dvc` e controle de linhagem (`dvc.yaml`, `dvc.lock`). |
| Orquestração | Apache Airflow | `3.3.2` (`LocalExecutor` `:8080`) / Amazon MWAA | DAG `mira_ciclo_dados` (17 tasks) com venv isolado para o ETL (`requirements.lock`). |
| Contêineres, Proxy e Exposição | Docker, Docker Compose, Caddy, Tailscale Funnel | Caddy `2.10.2-alpine` | Orquestração de 6 contêineres (`contas`, `rag`, `ia`, `visao`, `backend`, `entrada`) e HTTPS público `.ts.net`. |
| IaC, CI/CD e Docs | Terraform, GitHub Actions, MkDocs + Material | — | Esqueletos Terraform (`s3_data_lake`, `rds_postgres`, `ecr`), workflows CI e publicação da documentação no GitHub Pages. |

---

## 3. Instruções para Execução e Implantação da Aplicação

Roteiro detalhado em [Execução e implantação](execucao-implantacao.md) e [Operação do `ia`](../ia/operacao.md).

### 3.1 Pré-requisitos

| Ferramenta | Finalidade | Versão / Observação |
| --- | --- | --- |
| **Python** | `backend`, `ia`, `mira-dados`, scripts de deploy e smoke test | `3.11+` (`3.12` nas imagens Docker) |
| **Flutter & Dart SDK** | Compilar e testar o `app-celular` | Dart `^3.13.7` + Android SDK e licenças aceitas |
| **Docker e Docker Compose** | Contêineres PostgreSQL + `pgvector`, `ModeloVisao`, `backend`, `ia`, SeaweedFS, Airflow e Caddy | Docker Desktop (macOS) ou Docker Engine |
| **Ollama** | Servir `qwen2.5:7b` e `granite-embedding:278m` nativamente no host | Em execução na porta `11434` |
| **Git e DVC** | Versionamento de código e reprodução dos dados (`data` / `ia`) | DVC `3.50+` |
| **Tailscale** *(produção)* | Exposição HTTPS com DNS estável via Funnel | Necessário apenas para publicação pública sem IP fixo |

### 3.2 Execução Local (Serviços Separados)

#### Passo 1 — Preparar os modelos no Ollama (porta `11434`)

```bash
ollama pull qwen2.5:7b
ollama pull granite-embedding:278m
curl http://127.0.0.1:11434/api/tags
```

#### Passo 2 — Subir a base de dados (`data` / `mira-dados`, porta `5433`) e o serviço de IA (`ia`, porta `8001`)

!!! info "Fluxo atual pós-ADR-044 Fase 4"
    O repositório `data` (`mira-dados`) publica o banco na porta `5433` (`mira_dados`), e o `ia` apenas lê esse banco e sincroniza os Parquets via `scripts/sincronizar_base.sh`. Em revisões do `ia` anteriores à remoção do DVC local, também é possível subir o banco diretamente pelo `ia` (ver aba alternativa abaixo).

=== "Fluxo recomendado (`mira-dados` + `ia`)"

    ```bash
    # 1. No repositório data (mira-dados)
    python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"
    cp .env.example .env
    make up                 # Sobe PostgreSQL (:5433) + SeaweedFS S3 (:8333)
    python -m mira_dados.ingerir   # o remote DVC padrão é um SeaweedFS local, vazio numa máquina nova
    dvc repro               # Silver -> Gold -> Data Quality Gate
    make db-publish         # staging -> smoke -> swap atômico (Ollama ligado)
    make db-status          # confirma mira / mira_staging / mira_anterior

    # 2. No repositório ia
    python3 -m venv .venv && source .venv/bin/activate
    pip install -e ".[dev,etapas]"
    cp .env.example .env    # configurar DATABASE_URL=postgresql://mira:mira@localhost:5433/mira_dados
    scripts/sincronizar_base.sh
    scripts/subir_ambiente.sh --servico   # confere ambiente e inicia uvicorn na porta 8001
    ```

=== "Bootstrap isolado no `ia` (legado)"

    ```bash
    # Na raiz do repositório ia
    python3 -m venv .venv && source .venv/bin/activate
    pip install -e ".[dev]"
    bash scripts/baixar_fontes.sh
    dvc repro
    cp .env.example .env
    docker compose up -d
    python -m mira.repositorios.postgres carregar
    python -m mira.repositorios.postgres status
    .venv/bin/uvicorn mira.service.app:app --port 8001
    ```

#### Passo 3 — Subir o serviço de visão (`ModeloVisao`, porta `18084` → `8002`)

```bash
# Na raiz do repositório ModeloVisao
docker build -t mira-visao -f service/Dockerfile service
docker run --rm -p 127.0.0.1:18084:8002 -v "$PWD:/modelo:ro" mira-visao
```

#### Passo 4 — Preparar e iniciar o `backend` (porta `8000`)

```bash
# Na raiz do repositório backend
python3 -m venv .venv && source .venv/bin/activate
pip install -e '.[dev]'
mkdir -p data/processed .local
cp ../ia/data/processed/{alimentos,medidas_caseiras,sinonimos}.parquet data/processed/

python3 -c "import secrets; open('.local/auth-secret', 'w').write(secrets.token_hex(32))"
export AUTH_DATABASE_URL="postgresql+psycopg://mira:SENHA@127.0.0.1:5433/mira_contas"
export AUTH_RATE_SECRET_FILE="$(pwd)/.local/auth-secret"
export MIRA_IA_URL="http://127.0.0.1:8001"
export MIRA_VISAO_URL="http://127.0.0.1:18084"

python -m mira_backend.auth
uvicorn mira_backend.app:app --port 8000 --no-access-log

# Validação de saúde e prontidão
curl -s http://127.0.0.1:8000/v1/saude
curl -s http://127.0.0.1:8000/v1/prontidao
```

!!! warning "Consistência entre `ia` e `backend`"
    A cada requisição `/v1/analisar-refeicao`, o `backend` compara o hash SHA-256 de `alimentos.parquet` e `medidas_caseiras.parquet` com `versao_base` retornado pelo `ia`. Se divergirem, a API responde com **HTTP 503**. Sempre copie os Parquets novamente após atualizar a base.

#### Passo 5 — Iniciar um Cliente (Android ou Streamlit)

=== "Android (Emulador)"

    ```bash
    # Na raiz de app-celular
    flutter pub get
    flutter devices
    flutter run --debug --dart-define=API_BASE_URL=http://10.0.2.2:8000
    ```

=== "Android físico (USB)"

    ```bash
    adb reverse tcp:8000 tcp:8000
    flutter run --debug --dart-define=API_BASE_URL=http://127.0.0.1:8000
    ```

=== "Android físico (Wi-Fi / Debug)"

    ```bash
    flutter build apk --debug
    python3 scripts/compartilhar_apk.py
    ```

=== "Demo Web (Streamlit)"

    ```bash
    # Na raiz de backend
    export MIRA_API_URL=http://127.0.0.1:8000
    streamlit run app/streamlit_app.py
    ```

### 3.3 Principais Variáveis de Ambiente

| Serviço | Variável | Padrão / Exemplo | Finalidade |
| --- | --- | --- | --- |
| `backend` | `MIRA_ENV` | `production` (em deploy) | Exige HTTPS (exceto `/v1/saude`) e valida conexão ao banco de contas na inicialização. |
| `backend` | `MIRA_IA_URL` | `http://127.0.0.1:8001` | Endereço privado do serviço interno de IA. |
| `backend` | `MIRA_VISAO_URL` | `http://127.0.0.1:18084` | Endereço privado do serviço `ModeloVisao`. |
| `backend` | `MIRA_DADOS_DIR` | `data/processed` | Diretório dos Parquets `alimentos`, `medidas_caseiras` e `sinonimos`. |
| `backend` | `AUTH_DATABASE_URL` | `postgresql+psycopg://...` | String SQLAlchemy do banco isolado de contas e sessões. |
| `backend` | `AUTH_RATE_SECRET_FILE` | `/run/secrets/auth` | Arquivo com segredo para hash dos contadores de rate limit. |
| `ia` | `DATABASE_URL` | `postgresql://mira:mira@localhost:5433/mira_dados` | Conexão somente leitura ao PostgreSQL + `pgvector`. |
| `ia` | `MIRA_SCHEMA` | `mira` | Schema ativo no PostgreSQL (ou `mira_exp_<nome>` em ablações). |
| `ia` | `LLM_PROVIDER` / `LLM_MODEL` | `ollama` / `qwen2.5:7b` | Provedor e modelo da LLM (`LLM_TEMPERATURE=0`). |
| `ia` | `EMBEDDINGS_MODEL` | `granite-embedding:278m` | Modelo de embeddings das buscas vetoriais. |
| `ia` | `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` (`http://host.docker.internal:11434` em Docker) | Endpoint do Ollama no host. |
| `ia` | `MIRA_PIPELINE` | `v8_multiagentes` | Pipeline padrão do serviço interno (ADR-045). |
| `ia` | `MIRA_INSTANCIAS` / `MIRA_ESPERA_S` / `MIRA_PRAZO_RECUPERACAO_S` | `2` / `90` / `15` | Pool de concorrência por pipeline, timeout antes do `503` e prazo de nova busca no `v8`/`v9`. |
| `ModeloVisao` | `MIRA_VISAO_MODELO` / `MIRA_VISAO_CONF` | `/modelo` / `0.40` | Caminho dos pesos e confiança mínima (`0.15` a `0.90`). |
| `app-celular` | `API_BASE_URL` *(compile-time)* | `https://SEU-DOMINIO` | Passado via `--dart-define=API_BASE_URL=...`; HTTPS obrigatório no build release. |

### 3.4 Implantação (Homologação e Produção)

#### Cenário A — Homologação Local com HTTPS via Wi-Fi (Mac)

1. No repositório `backend`:
   ```bash
   python3 scripts/release_mac.py prepare --ia-dir /CAMINHO/PARA/ia
   python3 scripts/release_mac.py start
   python3 scripts/release_mac.py status
   # Para encerrar preservando volumes e Ollama:
   python3 scripts/release_mac.py stop
   ```
2. No repositório `app-celular` (gera APKs por ABI embutindo o certificado público gerado):
   ```bash
   python3 scripts/release_local.py build \
     --api-url https://IP-PRIVADO-DO-MAC:PORTA \
     --certificate /CAMINHO/PARA/servidor.pem \
     --prepare-signing
   python3 scripts/release_local.py serve --ip IP-PRIVADO-DO-MAC
   ```

#### Cenário B — Implantação de Produção (`Docker Compose + Caddy + Tailscale Funnel`)

A partir da raiz de `backend` (`backend/compose.yaml` sobe 6 contêineres isolados: `contas`, `rag`, `ia`, `visao`, `backend`, `entrada`, conectando-se ao Ollama nativo do host via `host.docker.internal:11434`):

```bash
# 1. Gerar configuração isolada, credenciais e volumes
cfg=$(python3 scripts/prepare_compose.py --vision-dir /CAMINHO/PARA/ModeloVisao --port 18086)
alias dc="docker compose --env-file $cfg"
dc config -q
dc build backend ia

# 2. (Opcional) Restaurar dumps existentes para os volumes contas e rag (pg_dump -Fc -> pg_restore --exit-on-error)

# 3. Subir os 6 contêineres e validar prontidão
dc up -d --wait
curl -fsS http://127.0.0.1:18086/v1/prontidao

# 4. Publicar via Tailscale Funnel (HTTPS .ts.net) e verificar certificado
python3 scripts/deploy_public.py prepare
python3 scripts/deploy_public.py start --compose-env "$cfg"
python3 scripts/deploy_public.py verify
```

!!! warning "Cuidados operacionais em produção"
    Em produção, apenas o proxy `entrada` (Caddy) escuta em `127.0.0.1:18086` para o túnel Tailscale, aceitando somente `/v1/*` (limite de 5 MB) e devolvendo `404` para `/docs` e `/openapi.json`. Os serviços `contas`, `rag`, `ia` e `visao` não expõem portas no host.

#### Cenário C — Build e Assinatura do APK Release (`br.com.foodscan.mira`)

Requer `android/key.properties` e `API_BASE_URL` HTTPS válida:

```bash
# Build único na raiz de app-celular
flutter build apk --release --no-pub --dart-define=API_BASE_URL=https://SEU-DOMINIO

# Ou geração multi-ABI (arm64-v8a, armeabi-v7a, x86_64) em build/release-mac/apks/
python3 scripts/release_local.py build --api-url https://SEU-DOMINIO
```

### 3.5 Verificação Pós-Implantação e Testes Automatizados

**Smoke test automatizado de produção (`backend/scripts/smoke_public.py`):**

```bash
python3 scripts/smoke_public.py --url https://SEU-DOMINIO --with-account
```

Verifica `/v1/saude` (`200`), `/v1/prontidao` (`200` com alimentos carregados), `/docs` (`404`), `/v1/alimentos` sem token (`401`), fluxo completo de conta sintética (cadastro `201`, login `200` com sessão ≥ 89 dias, `/v1/auth/me` com `X-Session-Expires-At`, busca autenticada `200`, bloqueio de *prompt injection* `422`) e exclusão limpa da conta (`200`).

**Suítes de testes e qualidade por repositório:**

```bash
# backend
.venv/bin/python -m pytest

# ia (sem rede, LLM falsa — 239 testes)
ruff check src tests eval && pytest

# app-celular
flutter analyze && flutter test

# data (mira-dados)
make lint && make test && make test-dag && make tf-validate
```
