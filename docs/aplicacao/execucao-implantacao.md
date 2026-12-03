# Execução e implantação

Este guia reúne os passos para subir a aplicação Mira em **desenvolvimento local** (com todos os serviços separados) e para **homologação/produção** (com Docker Compose, Caddy, Tailscale Funnel e APK release assinado).

## 1. Pré-requisitos

| Ferramenta | Para quê | Versão / Observação |
| --- | --- | --- |
| **Python** | `backend`, `ia`, scripts de deploy e smoke test | `3.11+` (`3.12` nas imagens Docker) |
| **Flutter e Dart SDK** | Compilar e testar o `app-celular` | Dart `^3.13.7` + Android SDK e licenças aceitas |
| **Docker e Docker Compose** | Contêineres PostgreSQL + `pgvector`, `ModeloVisao`, `backend`, `ia` e Caddy | Docker Desktop (macOS) ou Docker Engine |
| **Ollama** | Servir `qwen2.5:7b` e `granite-embedding:278m` nativamente no host | Instalado e em execução na porta `11434` |
| **DVC e Git** | Reprodução da base processada em `ia` / `data` | DVC `3.50+` |
| **Tailscale** *(produção)* | Exposição HTTPS com DNS estável via Funnel | Apenas para publicação pública sem IP fixo |

## 2. Execução local (serviços separados)

Os repositórios `app-celular`, `backend`, `ia` e `ModeloVisao` devem ser preparados na ordem abaixo para que a base processada (`data/processed/`), o banco vetorial e os serviços HTTP estejam sincronizados.

### Passo 1 — Preparar os modelos no Ollama

Com o Ollama ativo no host, baixe os dois modelos usados pela aplicação e confira se respondem:

```bash
ollama pull qwen2.5:7b
ollama pull granite-embedding:278m
curl http://127.0.0.1:11434/api/tags
```

### Passo 2 — Preparar e iniciar o serviço de IA (`ia`, porta `8001`)

Na raiz do repositório `ia`:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
bash scripts/baixar_fontes.sh
dvc repro
cp .env.example .env
```

Suba o PostgreSQL com `pgvector`, carregue os dados processados + embeddings e inicie o serviço interno:

```bash
docker compose up -d
python -m mira.repositorios.postgres carregar
python -m mira.repositorios.postgres status
.venv/bin/uvicorn mira.service.app:app --port 8001
```

### Passo 3 — Subir o serviço de visão (`ModeloVisao`, porta `18084`)

Na raiz do repositório `ModeloVisao`, construa a imagem CPU e monte o diretório atual com os pesos em modo somente leitura:

```bash
docker build -t mira-visao -f service/Dockerfile service
docker run --rm -p 127.0.0.1:18084:8002 -v "$PWD:/modelo:ro" mira-visao
```

### Passo 4 — Preparar e iniciar o `backend` (porta `8000`)

Na raiz do repositório `backend`, crie a virtualenv, copie os três arquivos Parquet processados gerados na etapa da IA e configure o banco de contas:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e '.[dev]'
mkdir -p data/processed .local
cp ../ia/data/processed/{alimentos,medidas_caseiras,sinonimos}.parquet data/processed/
```

!!! important "Consistência entre `ia` e `backend`"
    A cada requisição `/v1/analisar-refeicao`, o `backend` confere o hash SHA-256 de `alimentos.parquet` e `medidas_caseiras.parquet` contra o hash reportado pela IA. Se as versões divergirem, a API responde com HTTP `503`. Sempre copie os Parquets novamente e recarregue o PostgreSQL da IA após alterar a base.

Prepare o segredo de *rate limit*, aponte o banco de contas (PostgreSQL separado ou SQLite/Postgres local configurado em `AUTH_DATABASE_URL`), migre as tabelas e inicie a API:

```bash
python3 -c "import secrets; open('.local/auth-secret', 'w').write(secrets.token_hex(32))"
export AUTH_DATABASE_URL="postgresql+psycopg://mira:SENHA@127.0.0.1:5433/mira_contas"
export AUTH_RATE_SECRET_FILE="$(pwd)/.local/auth-secret"
export MIRA_IA_URL="http://127.0.0.1:8001"
export MIRA_VISAO_URL="http://127.0.0.1:18084"

python -m mira_backend.auth
uvicorn mira_backend.app:app --port 8000 --no-access-log
```

Valide que ambos os serviços estão acessíveis:

```bash
curl -s http://127.0.0.1:8000/v1/saude
curl -s http://127.0.0.1:8000/v1/prontidao
```

### Passo 5 — Iniciar o cliente (Android ou Streamlit)

=== "Android (Emulador)"

    Na raiz de `app-celular`, aponte para o host do computador via `10.0.2.2`:

    ```bash
    flutter pub get
    flutter devices
    flutter run --debug --dart-define=API_BASE_URL=http://10.0.2.2:8000
    ```

=== "Android físico (USB)"

    Com depuração USB ativa e o aparelho conectado:

    ```bash
    adb reverse tcp:8000 tcp:8000
    flutter run --debug --dart-define=API_BASE_URL=http://127.0.0.1:8000
    ```

    O endereço também pode ser ajustado em tempo de execução no menu **Desenvolvedor** do **Mira Debug**.

=== "Android físico (Wi-Fi / Debug)"

    Para compilar um único APK debug sem fixar IP:

    ```bash
    flutter build apk --debug
    python3 scripts/compartilhar_apk.py
    ```

    O sabor **Mira Debug** (`br.com.foodscan.mira.debug`) usa descoberta automática na rede Wi-Fi (UDP `45873`) quando não recebe `API_BASE_URL`.

=== "Demo Web (Streamlit)"

    Na raiz de `backend` (com a virtualenv ativada):

    ```bash
    export MIRA_API_URL=http://127.0.0.1:8000
    streamlit run app/streamlit_app.py
    ```

    !!! note "Autenticação na demo Streamlit"
        Quando a API pública exige autenticação (`require_auth=True`, padrão de produção), use o Streamlit em ambiente de demonstração com `require_auth=False` em instância local controlada ou com as rotas públicas/pipelines configurados para avaliação.

## 3. Variáveis de ambiente principais

| Serviço | Variável | Padrão / Exemplo | Finalidade |
| --- | --- | --- | --- |
| `backend` | `MIRA_ENV` | `production` (em deploy) | Exige HTTPS (exceto `/v1/saude`) e verifica conexão ao banco de contas na inicialização. |
| `backend` | `MIRA_IA_URL` | `http://127.0.0.1:8001` | Endereço privado do serviço interno de IA. |
| `backend` | `MIRA_VISAO_URL` | `http://127.0.0.1:18084` | Endereço privado do serviço `ModeloVisao`. |
| `backend` | `MIRA_DADOS_DIR` | `data/processed` | Diretório dos Parquets `alimentos`, `medidas_caseiras` e `sinonimos`. |
| `backend` | `AUTH_DATABASE_URL` | `postgresql+psycopg://...` | String SQLAlchemy do PostgreSQL isolado de contas e sessões. |
| `backend` | `AUTH_RATE_SECRET_FILE` | `/run/secrets/auth` | Arquivo com segredo persistente usado para hash dos contadores de rate limit. |
| `ia` | `DATABASE_URL` | `postgresql://...` | Conexão ao PostgreSQL + `pgvector` com base nutricional e trechos do Guia. |
| `ia` | `LLM_PROVIDER` / `LLM_MODEL` | `ollama` / `qwen2.5:7b` | Provedor e modelo da LLM (`anthropic` disponível como alternativa). |
| `ia` | `EMBEDDINGS_MODEL` | `granite-embedding:278m` | Modelo de embeddings usado nas buscas vetoriais. |
| `ia` | `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` (`http://host.docker.internal:11434` em Docker) | Endpoint do servidor Ollama no host. |
| `ia` | `MIRA_PIPELINE` | `v5_rag_completo` | Pipeline padrão usado quando a requisição não especifica outro. |
| `ModeloVisao` | `MIRA_VISAO_MODELO` / `MIRA_VISAO_CONF` | `/modelo` / `0.40` | Caminho dos pesos descompactados e confiança mínima (limitada entre `0.15` e `0.90`). |
| `app-celular` | `API_BASE_URL` *(compile-time)* | `https://SEU-DOMINIO` | Passado via `--dart-define=API_BASE_URL=...`; obrigatório e HTTPS no build release. |

## 4. Implantação (Homologação e Produção)

### Cenário A — Homologação local com HTTPS via Wi-Fi (Mac)

Para testar o APK **release** no celular físico na mesma rede Wi-Fi antes de publicar um domínio:

1. No `backend`, prepare o ambiente local com certificado autoassinado válido por 30 dias para o IP privado do Mac e inicie os serviços:

    ```bash
    python3 scripts/release_mac.py prepare --ia-dir /CAMINHO/PARA/ia
    python3 scripts/release_mac.py start
    python3 scripts/release_mac.py status
    ```

2. Em `app-celular`, gere os APKs release por ABI (`arm64-v8a`, `armeabi-v7a`, `x86_64`) embutindo somente o certificado público gerado:

    ```bash
    python3 scripts/release_local.py build \
      --api-url https://IP-PRIVADO-DO-MAC:PORTA \
      --certificate /CAMINHO/PARA/servidor.pem \
      --prepare-signing
    python3 scripts/release_local.py serve --ip IP-PRIVADO-DO-MAC
    ```

3. Para encerrar os processos locais preservando volumes e Ollama: `python3 scripts/release_mac.py stop`.

### Cenário B — Implantação com Docker Compose + Caddy + Tailscale Funnel

O arquivo `backend/compose.yaml` orquestra seis contêineres isolados para servir a API em produção, mantendo o Ollama nativo no macOS via `host.docker.internal:11434`:

```mermaid
flowchart LR
    T["Tailscale Funnel (:443 HTTPS)"] -->|"loopback :18086"| C["entrada (Caddy :8080)<br/>somente /v1/* · max 5 MB"]
    C --> B["backend (:8000)<br/>MIRA_ENV=production"]
    B --> DB1[("contas<br/>PostgreSQL 17")]
    B --> V["visao (:8002)<br/>YOLOv8s-seg"]
    B --> I["ia (:8001)<br/>v5_rag_completo"]
    I --> DB2[("rag<br/>PostgreSQL 17 + pgvector")]
    I --> O["Ollama (host :11434)"]
```

**Passo a passo de implantação a partir da raiz de `backend`:**

1. Gere a configuração isolada, credenciais e volumes Docker (`contas` e `rag`):

    ```bash
    cfg=$(python3 scripts/prepare_compose.py --vision-dir /CAMINHO/PARA/ModeloVisao --port 18086)
    alias dc="docker compose --env-file $cfg"
    dc config -q
    dc build backend ia
    ```

2. Caso esteja migrando de bancos existentes, restaure os dumps de `contas` e `rag` nos novos volumes antes de subir os serviços de aplicação (`pg_dump -Fc` → `pg_restore --exit-on-error`).
3. Suba toda a pilha e confirme a saúde dos seis serviços (`contas`, `rag`, `ia`, `visao`, `backend`, `entrada`):

    ```bash
    dc up -d --wait
    curl -fsS http://127.0.0.1:18086/v1/prontidao
    ```

4. Publique a rota `/v1/` pela URL HTTPS estável do Tailscale Funnel e valide o certificado público:

    ```bash
    python3 scripts/deploy_public.py prepare
    python3 scripts/deploy_public.py start --compose-env "$cfg"
    python3 scripts/deploy_public.py verify
    ```

!!! warning "Cuidados operacionais em produção"
    - O Caddy (`deploy/Caddyfile`) aceita apenas `/v1/*` e devolve `404` para `/docs`, `/openapi.json` e demais caminhos.
    - Os serviços `ia`, `visao`, `contas` e `rag` não expõem portas no host; apenas `entrada` escuta em `127.0.0.1:18086` para o túnel.
    - No modelo atual com Tailscale Funnel, o servidor (Mac) precisa permanecer ligado e conectado; migração para VPS/AWS exige adaptar o proxy de borda e apontar o DNS público.

### Cenário C — Build e assinatura do APK Release (`br.com.foodscan.mira`)

O APK de distribuição **Mira** (`br.com.foodscan.mira`) desabilita ferramentas de desenvolvedor, descoberta UDP e conexões HTTP sem TLS. A compilação é bloqueada se não houver `android/key.properties` e URL HTTPS válida:

```bash
# Na raiz de app-celular, após configurar android/key.properties:
flutter build apk --release --no-pub --dart-define=API_BASE_URL=https://SEU-DOMINIO
```

Ou utilizando o gerador multi-ABI (`arm64-v8a`, `armeabi-v7a`, `x86_64`) sem `--certificate`:

```bash
python3 scripts/release_local.py build --api-url https://SEU-DOMINIO
```

Os pacotes verificados com `apksigner` e `aapt` são gravados em `build/release-mac/apks/` com manifesto SHA-256.

## 5. Verificação pós-implantação e testes

### Smoke test automatizado de produção

O script `backend/scripts/smoke_public.py` valida a implantação pública sem imprimir credenciais ou dados de refeições e exclui automaticamente a conta sintética ao término:

```bash
python3 scripts/smoke_public.py --url https://SEU-DOMINIO --with-account
```

O smoke test verifica:

1. `/v1/saude` retorna `200` e `/v1/prontidao` retorna `200` com base nutricional carregada (`alimentos > 0`).
2. `/docs` retorna `404` (documentação interna bloqueada) e `/v1/alimentos` sem token retorna `401`.
3. Fluxo completo de conta sintética: cadastro (`201`), login com sessão ≥ 89 dias (`200`), `/v1/auth/me` com renovação no cabeçalho `X-Session-Expires-At`, busca autenticada (`200`), bloqueio de *prompt injection* pelos guardrails (`422`) e exclusão limpa da conta (`200`).

### Testes automatizados por repositório

```bash
# backend
.venv/bin/python -m pytest

# ia (sem rede, com LLM falsa)
.venv/bin/python -m pytest

# app-celular
flutter analyze && flutter test
```
