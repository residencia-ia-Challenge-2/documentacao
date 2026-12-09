# Ambiente local

## Pré-requisitos

| Ferramenta | Para quê | Versão |
| --- | --- | --- |
| Python | API, pipelines, ETL, testes | TODO |
| Docker e Docker Compose | PostgreSQL + pgvector | TODO |
| Ollama | Executar a LLM local (Qwen 2.5 7B) | TODO |
| DVC | Versionamento e reprodução dos dados (só no `mira-dados`) | TODO |
| Git | Fluxo de contribuição | — |

!!! warning "TODO"
    Preencher as versões mínimas, o gerenciador de dependências do código (pip, uv, poetry…) e o comando de instalação do pacote `mira`.

## 1. Obter o código e os dados

```bash
git clone git@github.com:residencia-ia-Challenge-2/ia.git
git clone git@github.com:residencia-ia-Challenge-2/data.git   # mira-dados: base de dados
cd ia && python3 -m venv .venv && source .venv/bin/activate && pip install -e ".[dev,etapas]"
```

Os dados vêm do `mira-dados`: o remote do DVC (`s3://mira-dados/dvc`) já existe, e sem acesso a ele `python -m mira_dados.ingerir` baixa as fontes das URLs originais e confere o SHA-256. Ver [Dados e DVC](../guides/dados-dvc.md#regenerar-os-dados).

## 2. Preparar a LLM

```bash
ollama pull qwen2.5:7b
```

!!! warning "TODO"
    Confirmar a *tag* exata do modelo usada no projeto (ADR-014) e se há parâmetros de execução específicos.

## 3. Subir o banco e carregar a base

O banco é publicado pelo `mira-dados`. O `ia` só lê.

```bash
# no repositório mira-dados
make up            # PostgreSQL na porta 5433 + S3 local
python -m mira_dados.ingerir && make data   # ou: scripts/bootstrap_local.sh no backend, que faz tudo
make db-publish    # staging → smoke → swap (Ollama ligado)
```

No `.env` do `ia`, aponte para esse banco:

```bash
DATABASE_URL=postgresql://mira:mira@localhost:5433/mira_dados
```

O `mira-dados` usa a porta 5433 para conviver com o `mira-postgres` do `ia` (5432).

Depois, copie para o `ia` a mesma versão da base e confira o hash com o banco:

```bash
# no repositório ia
scripts/sincronizar_base.sh
```

O `ia` não tem mais ETL, DVC nem banco próprio (ADR-044). Para refazer as etapas antigas como foram medidas, use a tag `etapa-N` do `ia`.

## 4. Subir o serviço de IA

```bash
# no repositório ia: sobe e confere Docker, banco, Ollama e base; inicia o serviço na porta 8001
scripts/subir_ambiente.sh --servico
```

A API pública (`/v1/*`) e a demonstração em Streamlit ficam no repositório `backend`, que chama o serviço interno do `ia`. Ver [Serviço interno e contrato](../ia/servico.md).

## 5. Verificar a instalação

```bash
ruff check src tests eval && pytest
```

Os testes rodam **sem rede** e com **LLM falsa**. Ver [Rodar testes e lint](../guides/testes.md).

**Fonte:** [Estrutura do Mira](../assets/pdfs/estrutura-mira.pdf), seções 3, 6 e 7.
