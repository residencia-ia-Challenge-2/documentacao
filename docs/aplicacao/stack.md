# Stack tecnológica

A aplicação Mira é composta por serviços especializados com tecnologias escolhidas para garantir cálculo nutricional determinístico, baixa exposição de dados sensíveis e portabilidade entre execução local e implantação em contêineres.

## 1. Aplicativo móvel (`app-celular`)

| Camada | Tecnologia / Pacote | Versão | Uso no projeto |
| --- | --- | --- | --- |
| **SDK e linguagem** | Flutter / Dart | Dart `^3.13.7` | Interface nativa Android (`br.com.foodscan.mira` e `br.com.foodscan.mira.debug`). |
| **Design e tipografia** | Material Design + fontes locais (`Inter`, `JetBrains Mono`) + `flutter_svg` | `flutter_svg ^2.3.2` | Tema visual do Mira com fontes embarcadas sem dependência de rede. |
| **Comunicação HTTP** | `http` | `^1.6.0` | Cliente REST (`ApiClient`) com timeout de 180 s, sem retries automáticos em requisições `POST` e validação estrita de HTTPS em release. |
| **Armazenamento seguro** | `flutter_secure_storage` | `^11.2.0` | Persistência criptografada do token Bearer de sessão e das anotações do perfil offline no aparelho. |
| **Leitura de código de barras** | `mobile_scanner` | `^7.5.0` | Leitura local de códigos EAN/GTIN pela câmera (nenhuma imagem do código é enviada ao servidor). |
| **Captura de fotos** | `image_picker` | `^1.2.1` | Seleção da câmera ou galeria para foto do prato (redimensionamento até 1600 px, limite de 3 MB). |
| **Relatório em PDF** | `pdf` | `^3.13.1` | Geração local de relatório A4 da refeição analisada com exportação via `MethodChannel` no Android. |
| **Qualidade e testes** | `flutter_lints`, `flutter_test`, `integration_test` | `flutter_lints ^6.0.0` | Análise estática, testes unitários/widget e testes de integração. |

## 2. API pública e regras de negócio (`backend`)

| Camada | Tecnologia / Biblioteca | Versão | Uso no projeto |
| --- | --- | --- | --- |
| **Runtime e servidor** | Python + FastAPI + Uvicorn | Python `>=3.11` (Docker `3.12-slim`), FastAPI `>=0.115`, Uvicorn `>=0.30` | Exposição das rotas `/v1/*` com `--no-access-log` em produção e validação de contratos com `pydantic >=2.7` (`extra="forbid"`, `allow_inf_nan=False`). |
| **Cliente HTTP interno** | HTTPX | `>=0.27` | Chamadas ao serviço de IA (`/interno/*`), ao serviço de visão (`/identificar`) e à API do Open Food Facts. |
| **Autenticação e segurança** | `argon2-cffi`, SQLAlchemy, `psycopg[binary]` | `argon2-cffi >=25.1`, SQLAlchemy `>=2,<3`, `psycopg >=3.2,<4` | Hash de senhas/códigos com Argon2id (`time_cost=2`, `memory_cost=19456`), tokens Bearer (SHA-256 em banco isolado), sessão de 90 dias com renovação diária, rate limiting por IP/usuário e middleware de tamanho de corpo (128 KiB padrão; 4,3 MiB em `/v1/identificar-foto`). |
| **Guardrails de entrada** | Expressões regulares determinísticas (`guardrails.py`) | Código próprio (`< 1 ms`) | Bloqueio imediato (HTTP `422`) de solicitações fora de escopo (prescrição de dietas, *prompt injection*) ou alertas sensíveis de saúde antes de acionar a LLM. |
| **Base nutricional e cálculo** | Pandas, PyArrow, `Decimal` (stdlib) | `pandas >=2.2`, `pyarrow >=15` | Leitura de `alimentos.parquet`, `medidas_caseiras.parquet` e `sinonimos.parquet`, checagem SHA-256 contra o serviço de IA e cálculo determinístico TACO/IBGE e produtos (conversão exata em `Decimal`). |
| **Interface web de demo** | Streamlit | `>=1.40` | Interface (`app/streamlit_app.py`) para demonstração e comparação ao vivo dos pipelines. |

## 3. Serviço interno de IA e RAG (`ia`)

| Camada | Tecnologia / Biblioteca | Versão | Uso no projeto |
| --- | --- | --- | --- |
| **Runtime e API interna** | Python + FastAPI + Uvicorn + Pydantic | Python `>=3.11` (`3.12-slim`), FastAPI `>=0.115`, Uvicorn `>=0.30`, Pydantic `>=2.7` | Serviço interno (`/interno/saude`, `/interno/pipelines`, `/interno/identificar`, `/interno/orientar`, `/interno/metadados`), isolado do cliente final. |
| **LLM principal** | **Qwen 2.5 7B** via **Ollama** | `qwen2.5:7b` (ADR-014) | Execução local com aceleração de hardware no host para extração de itens, escolha entre candidatos e geração de orientação qualitativa (suporte alternativo a `anthropic >=2.0`). |
| **Embeddings** | **Granite Embedding 278M** via **Ollama** | `granite-embedding:278m` | Vetorização semântica dos alimentos da base e dos trechos do Guia Alimentar / publicações do MS. |
| **Orquestração multiagente** | **LangGraph** | `langgraph >=1.2` | Grafos do `v8_multiagentes`: identificação (`extrator → identificacao ⇄ recuperacao → verificador`) e orientação (`orientador → regras_fixas`), ADR-037. |
| **Busca híbrida e RAG** | PostgreSQL 17 + `pgvector`, LangChain, `rank_bm25`, `numpy`, `rapidfuzz` | `pgvector:0.8.7-pg17-bookworm`, `langchain >=1.4`, `langchain-classic >=1.0`, `langchain-community >=0.4`, `langchain-ollama >=1.1`, `rank_bm25 >=0.2.2` | Combinação de busca lexical/full-text e vetorial com *Reciprocal Rank Fusion* (RRF). |
| **Guardrails de saída** | Filtro determinístico (`dominio/guardrails.py`) | Código próprio (`< 1 ms`) | Validação pós-LLM das frases de orientação contra prescrições clínicas, linguagem punitiva e conflitos com restrições do perfil (`sem_lactose`, `sem_gluten`, `vegetariano_vegano`, `reduzir_acucar_sodio`). |
| **Testes, lint e ETL legado** | `pytest`, `ruff`, `dvc`, `pymupdf`, `xlrd` | `pytest >=8`, `ruff >=0.5`, `dvc >=3.50`, `pymupdf >=1.24`, `xlrd >=2.0` | Suíte automatizada sem rede (com LLM falsa), lint e reprodução de dados. |

## 4. Visão computacional (`ModeloVisao`)

| Camada | Tecnologia / Biblioteca | Versão | Uso no projeto |
| --- | --- | --- | --- |
| **API e validação de imagem** | FastAPI, Uvicorn, Pillow | Python `3.12-slim`, FastAPI `0.162.0`, Uvicorn `0.54.0` | Endpoint `POST /identificar` (Base64 JPEG/PNG/WebP até 3 MiB e 20 MP), com transposição EXIF e bloqueio de Swagger/OpenAPI público. |
| **Motor de inferência** | PyTorch (CPU) + Ultralytics **YOLOv8s-seg** | `torch 2.9.1`, `torchvision 0.24.1`, `ultralytics 8.4.212` | Detecção e segmentação de 12 categorias visuais de alimentos com inferência serializada por `threading.Lock`, limiar padrão `conf=0.40` e filtro geométrico de bordas/área mínima (`1%`). |

## 5. Persistência, dados, proxy e implantação

| Camada | Tecnologia | Uso no projeto |
| --- | --- | --- |
| **Bancos de dados** | PostgreSQL 17 (`pgvector/pgvector:0.8.7-pg17-bookworm`) | Dois bancos isolados em produção: `contas` (usuários, sessões, questionário, limites) e `rag` (alimentos, medidas, embeddings e trechos do Guia/MS). |
| **Pipeline de dados** | Python, DuckDB, Pandera, Alembic, DVC, Apache Airflow, SeaweedFS / AWS S3 | Construção medalhão (Bronze → Silver → Gold), 35 regras bloqueantes de Data Quality e publicação atômica (detalhes em [Infraestrutura de dados](../dados/infraestrutura.md)). |
| **Contêineres e proxy** | Docker, Docker Compose, Caddy `2.10.2-alpine` | Orquestração de 6 serviços (`contas`, `rag`, `ia`, `visao`, `backend`, `entrada`); Caddy encaminha apenas `/v1/*`, limita payload a `5MB`, injeta `X-Forwarded-Proto https` e bloqueia `/docs` com `404`. |
| **Exposição HTTPS pública** | Tailscale Funnel | Fornece endereço HTTPS com nome DNS estável (`.ts.net`) apontando para o loopback do servidor, sem exigir VPN no celular nem IP fixo de Wi-Fi. |
| **Descoberta local (debug)** | Broadcast UDP (`45873`) + HTTP local | Exclusivo do sabor `Mira Debug` para localizar automaticamente o servidor na mesma rede Wi-Fi. |

## 6. Licenciamento e privacidade

- **Open Food Facts (ODbL):** consulta de produtos industrializados por código de barras com atribuição explícita exibida no aplicativo e aviso de conferência de rótulo.
- **Ultralytics (`AGPL-3.0`):** o detector `YOLOv8s-seg` depende do pacote Ultralytics; avaliar as implicações da licença antes de distribuir ou expor o serviço publicamente.
- **Observabilidade sem dados pessoais:** logs JSON estruturados (`mira_backend.observabilidade` e `mira.observabilidade`, só biblioteca padrão) com `request_id` propagado entre backend, IA e visão; campos de diagnóstico de lista fechada (ADR-045 no `ia`).
- **Privacidade por construção:** APIs iniciam com `--no-access-log` (o log de acesso do Uvicorn; os eventos próprios substituem), Caddy descarta logs (`output discard`), respostas HTTP incluem `Cache-Control: no-store` e o banco de contas é fisicamente separado da base de IA/RAG.
