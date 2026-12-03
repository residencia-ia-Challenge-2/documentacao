# Mira — Plano de Execução em Paralelo: Multimodalidade e Engenharia de Dados

!!! info "Documento migrado"
    Plano de trabalho paralelo para a entrada multimodal, escrito antes da separação entre `backend` e `ia`. Migrado do repositório `ia` em 2026-12-03 sem mudança de conteúdo; só os links foram ajustados. A proposta atual está em [Sistema multiagentes multimodal](../architecture/multiagentes.md).

Documento de coordenação técnica para executar **em paralelo** o desenvolvimento de todos os meios de entrada do Mira — **Texto Livre (RAG)**, **Código de Barras (EAN + OCR)**, **Visão Computacional** e **Escolha Manual** — em sintonia com o ciclo de vida descrito em [`ENGENHARIA_DE_DADOS.md`](engenharia-dados-ia.md).

O objetivo é permitir que **Engenharia de Dados**, **Ciência de Dados**, **Visão Computacional**, **Desenvolvimento (Backend/App)** e **MLOps** avancem simultaneamente sem bloqueios mútuos, convergindo através de **contratos únicos** em [`src/mira/dominio/modelos.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dominio/modelos.py).

---

## 1. Princípio arquitetural: 4 entradas, 1 núcleo determinístico

Independentemente de como o usuário informa a refeição, **nenhum meio de entrada calcula calorias por conta própria** (Regra fixa 1 de [`CLAUDE.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/CLAUDE.md)). Todos os meios convergem para o mesmo núcleo de cálculo e orientação:

```mermaid
flowchart LR
    subgraph ENTRADAS["Meios de Entrada (Trilhas Paralelas)"]
        M1["1. Texto Livre<br/>(RAG + T5 / T2)"]
        M2["2. Código de Barras<br/>(GTIN/EAN + OCR Rótulo)"]
        M3["3. Visão Computacional<br/>(Foto do Prato → Classes)"]
        M4["4. Escolha Manual<br/>(Autocomplete / Catálogo)"]
    end

    subgraph CONTRATO["Contrato Convergente (mira.dominio)"]
        C1["ItemExtraido / AlimentoResolvido<br/>(alimento_id ou consulta + quantidade/unidade)"]
    end

    subgraph NUCLEO["Núcleo Único (Determinístico + Guia)"]
        N1["Conversão em gramas<br/>(medidas IBGE / porção embalagem)"]
        N2["Cálculo nutricional<br/>(gramas × valor por 100 g/ml)"]
        N3["Orientação qualitativa<br/>(grupos + NOVA + trechos MS)"]
    end

    subgraph DADOS["Base Unificada (Engenharia de Dados)"]
        D1[("PostgreSQL + pgvector<br/>alimentos · produtos_ean · porcoes<br/>sinonimos · trechos_ampliados")]
    end

    M1 & M2 & M3 & M4 --> CONTRATO
    CONTRATO --> N1 --> N2 --> N3
    D1 <--> M1 & M2 & M4
    D1 <--> N1 & N2 & N3
```

---

## 2. Sincronização inicial: o contrato que destrava todas as trilhas

Para que todas as equipes trabalhem em paralelo sem retrabalho no merge, **a primeira entrega conjunta (Ponto de Sincronização S0)** é evoluir o contrato de [`src/mira/dominio/modelos.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dominio/modelos.py) antes da ingestão dos novos datasets:

| Entidade | Situação atual (`feat/mvp-rag`) | Evolução necessária para destravar o paralelo |
| --- | --- | --- |
| **`Alimento`** | Aceita apenas `^taco_\d+$` e `taco_id` (1..597) | Aceitar `alimento_id` multi-fonte (`taco_*`, `tbca_*`, `ean_*`, `ocr_*`), campo `fonte`, `gtin: str \| None`, `marca: str \| None`, `grupo_nova: int \| None` (`1..4`) |
| **`Nutrientes`** | `kcal`, `proteina_g`, `lipidios_g`, `carboidrato_g`, `fibra_g` | Manter os atuais e adicionar campos opcionais da **RDC 429/2020**: `acucares_adicionados_g`, `gordura_saturada_g`, `sodio_mg` (sem quebrar pipelines `v1..v5`) |
| **`MedidaCaseira` / `Porcao`** | Exige `ibge_codigo` e `ibge_preparacao` | Permitir também porção de embalagem/rótulo (`origem`: `ibge \| rotulo \| padrao`, `unidade_base`: `g \| ml`, `densidade_g_ml: float \| None`) |
| **`OrigemEntrada`** | Apenas `texto` | Enum explícito (`texto`, `codigo_barras`, `visao`, `manual`) no `ItemExtraido` / `ItemResultado` para telemetria, validação e UX |

> **Regra de ouro do paralelo:** definido esse contrato (e mockado em testes), **Frontend/App**, **Visão**, **Código de Barras**, **RAG** e **Engenharia de Dados** passam a desenvolver contra interfaces estáveis, sem esperar os dados finais uns dos outros.

---

## 3. Mapa de execução em paralelo (Cronograma por ondas)

```mermaid
flowchart TB
    S0["Ponto de Sincronização S0<br/>Contrato multi-fonte em dominio/modelos.py<br/>+ separação batch vs online (Eng. Dados Fase 1)"]

    subgraph ONDA1["Onda 1 — Execução 100% em Paralelo"]
        T_ED["Trilha A · Engenharia de Dados<br/>• DQ Gate (qualidade.py) + staging swap<br/>• Ingestão OFF Brasil (DuckDB + filtro físico)<br/>• Tabela produtos_ean + índice pg_trgm<br/>• Revisão das 136 ligações TACO-IBGE"]
        T_CB["Trilha B · Código de Barras + OCR<br/>• Leitor EAN on-device (ML Kit/ZXing)<br/>• Validador GTIN (mod 10) + endpoint /v1/codigo-barras<br/>• Fallback OCR de tabela nutricional (RDC 429)<br/>• Fluxo de confirmação/cadastro assistido"]
        T_VC["Trilha C · Visão Computacional<br/>• Levantamento datasets BR (Brazilian Food, MyFood)<br/>• Definição da taxonomia (label_map -> alimento_id)<br/>• Protocolo de coleta própria + anonimização LGPD<br/>• Baseline detector/segmentador + endpoint /v1/analisar-foto"]
        T_CM["Trilha D · Escolha Manual & Texto/RAG<br/>• Endpoint /v1/alimentos/buscar (prefixo + trigram < 50 ms)<br/>• Promover T5 (+ T2 contingência) para API<br/>• Filtro por público/tema na orientação MS<br/>• Ampliar eval/queries.jsonl (15 → 40+ refeições)"]
    end

    S1["Ponto de Integração S1<br/>Merge dos conectores no Serving (Postgres)<br/>+ Testes E2E por modalidade + CI/CD (MLOps)"]

    S0 --> T_ED & T_CB & T_VC & T_CM
    T_ED & T_CB & T_VC & T_CM --> S1
```

---

## 4. Plano detalhado por trilha (Escopo, Datasets, Entregáveis e Vínculo com Dados)

### Trilha A — Engenharia de Dados (Ciclo de Vida e Base Unificada)
*Baseada em [`ENGENHARIA_DE_DADOS.md`](engenharia-dados-ia.md); fornece o alicerce para as demais trilhas sem bloquear protótipos (que usam mocks/staging).*

- **Responsável:** Engenheiro de Dados (+ apoio de Nutricionista na revisão).
- **Entregáveis paralelos:**
  1. **Separação Batch vs Online & Quality Gate:** extrair DDL/carga para `dados/publicar_postgres.py`, criar `dados/qualidade.py` (`validar_qualidade` no `dvc.yaml`) e implementar carga atômica `mira_staging → mira`.
  2. **Pipeline Bronze → Gold do Open Food Facts Brasil:**
     - Fonte: dump `.jsonl.gz` do Open Food Facts filtrado para `en:brazil` via DuckDB.
     - **Quality Gate específico para EAN:** rejeitar/quarentenar itens com `kJ` confundido com `kcal`, soma de macros > `105 g/100 g`, valores de porção gravados em `_100g` ou erro de consistência energética (`4*P + 4*C + 9*L` vs `kcal`).
     - Publicar em `mira.produtos_ean` (índice B-tree em `gtin`) + tabela unificada `mira.alimentos` / `mira.porcoes`.
  3. **Expansão de bases oficiais e medidas:** revisar as 136 ligações TACO–IBGE pendentes, avaliar termos da **TBCA** e ampliar medidas para grupos críticos (carnes e pescados).
  4. **Índices para Escolha Manual e Orientação:** criar índice `pg_trgm` (GIN/GiST) sobre `nome` + `sinonimos` e expor `tema`/`relevancia` na busca de `trechos_ampliados`.
  5. **Reprodutibilidade & Feedback:** configurar `dvc remote` e criar tabela/evento de lacunas anonimizadas (`item_nao_encontrado`, `alimento_sem_medida`, `ajuste_gramas`).

---

### Trilha B — Código de Barras (EAN/GTIN + Fallback OCR RDC 429)
*Frente de maior ganho rápido de precisão (100 % determinístico quando o EAN é encontrado).*

- **Responsável:** Desenvolvimento (App Android + Backend API) em conjunto com Engenharia de Dados.
- **Datasets e fontes:**
  - **Primária (offline/local):** `mira.produtos_ean` populada pelo pipeline do Open Food Facts Brasil.
  - **Secundária (lookup online):** API v2 do Open Food Facts + API Bluesoft Cosmos (metadados comerciais/nome/marca quando ausente no OFF).
  - **Terciária (OCR):** tabela nutricional da própria embalagem (padrão Anvisa RDC 429/2020, que traz obrigatoriamente `por 100 g / 100 ml`).
- **Tarefas executáveis em paralelo:**
  1. **App (Mobile):** leitura de código de barras *on-device* (ML Kit / ZXing) enviando apenas o código numérico `gtin` para o backend.
  2. **Backend (`src/mira/api/`):** criar `GET /v1/codigo-barras/{gtin}` com normalização (EAN-8/UPC-A/EAN-13/GTIN-14), validação do dígito verificador (módulo 10) e cascata: `Postgres local → cache/API externa → sinalizar "precisa OCR ou cadastro manual"`.
  3. **OCR de Rótulo (Backend/IA):** criar `POST /v1/rotulo-ocr` recebendo foto recortada da tabela nutricional → extração estruturada via VLM/OCR validada por Pydantic (mesmas travas físicas do DQ Gate: consistência energética e soma ≤ 105 g) → retorno para confirmação do usuário antes do cálculo.
  4. **Unidade e Porção:** suportar seleção de `"1 embalagem"`, `"1 unidade"` ou `"gramas/ml"` conectado ao mesmo `/v1/recalcular`.
- **Critério de aceite:** tempo de resposta < 50 ms para EAN em cache local; 0 produtos com inconsistência energética aceitos sem aviso ao usuário.

---

### Trilha C — Visão Computacional (Reconhecimento de Pratos)
*Pode evoluir 100 % em paralelo no repositório de Visão/fase 2, desde que respeite o `label_map` acordado na sincronização S0.*

- **Responsável:** Equipe de Visão Computacional + Ciência de Dados.
- **Datasets:**
  - **Brasileiros (domínio):** *Brazilian Food Images* (Mendeley Data), *MyFood Dataset* (Zenodo DOI `10.5281/zenodo.4041488`), *Typical Brazilian Foods* (Kaggle).
  - **Pré-treino / Transfer Learning:** *Food-101*, *UECFOOD-100/256*, *FoodSeg103*.
  - **Coleta própria (LGPD):** fotos reais de refeições brasileiras com protocolo de anonimização (strip de EXIF, sem rostos/identificadores).
- **Tarefas executáveis em paralelo:**
  1. **Construção da Taxonomia (`data/curadoria/visao_classes.csv`):** mapear cada classe visual do modelo para um `alimento_id` canônico e uma porção padrão inicial (ex.: `arroz_cozido → taco_3`, `feijao_carioca → taco_561`).
  2. **Treino do Baseline de Detecção/Segmentação:** treinar detector/segmentador (ex.: YOLO / Mask R-CNN) começando pelas classes de maior frequência nos pratos brasileiros (arroz, feijão, carnes, salada, ovo, massas).
  3. **Contrato da Rota `/v1/analisar-foto`:** retornar lista de `ItemExtraido` (com `origem="visao"`, `confianca` e opção sugerida/editável de porção) para o usuário confirmar/ajustar gramas via `/v1/recalcular` (evitando erro silencioso de estimativa 2D de peso).
  4. **Avaliação offline própria:** conjunto de fotos anotadas com `alimento_id` esperado para medir F1 de detecção e acurácia de mapeamento antes de integrar à API.
- **Critério de aceite:** saída 100 % aderente ao contrato `ItemExtraido` / `ResultadoRefeicao`, sem estimativa direta de calorias pelo modelo visual.

---

### Trilha D — Escolha Manual & Evolução do Texto/RAG
*Garante que o usuário sempre consiga registrar e corrigir qualquer item, além de consolidar o pipeline de texto já existente.*

- **Responsável:** Ciência de Dados + Desenvolvimento (Backend/UI).
- **Datasets:** base unificada (`TACO` + `TBCA` + `IBGE` + `Open Food Facts Brasil` + `sinônimos`).
- **Tarefas executáveis em paralelo:**
  1. **Busca Instantânea para Escolha Manual (`GET /v1/alimentos/buscar?q=...`):** busca determinística sem LLM usando prefixo + `pg_trgm` + sinônimos + filtro opcional por `fonte`/`grupo`, devolvendo `alimento_id`, `nome`, `grupo`, `kcal_100g` e lista de `porcoes` disponíveis (< 50 ms).
  2. **Promover `T5` e `T2` para a API:** expor `rag_llm_confirma` (principal) e `rag_sem_llm` (contingência/resposta rápida) em [`PIPELINES_DEMO`](https://github.com/residencia-ia-Challenge-2/ia/blob/46978233a069dae08c092ba6ad77a451b1152dcb/src/mira/api/app.py#L36-L43), mantendo `v1..v5` funcionando.
  3. **Filtro de público na Orientação:** usar `tema` de `mira.documentos` para filtrar trechos incompatíveis com o perfil do usuário (gestante, criança < 2 anos, diabetes, etc.).
  4. **Validação científica:** expandir [`eval/queries.jsonl`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/eval/queries.jsonl) para 40+ refeições (com parcela cega sem sinônimos curados ad-hoc) e concluir validação humana do LLM-juiz (`docs/revisao/etapa5_juiz*.csv`).

---

### Trilha E — MLOps, Qualidade e Infraestrutura (Transversal)
*Mantém todas as trilhas integráveis com segurança.*

- **Responsável:** MLOps / DevOps.
- **Tarefas executáveis em paralelo:**
  1. **Separar dependências no [`pyproject.toml`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/pyproject.toml):** extras `[api]`, `[etl]`, `[ui]`, `[eval]`, `[vision]`, `[notebook]` (isolando o PyMuPDF AGPL e pacotes pesados de treino/UI da imagem da API).
  2. **CI/CD (`.github/workflows/`):** rodar `ruff check`, `pytest` (sem rede, LLM falsa), `dvc status` e validação de contratos Pydantic a cada PR.
  3. **Containerização e Concorrência:** criar `Dockerfile` da API, substituir o `lock` global de [`_Registro`](https://github.com/residencia-ia-Challenge-2/ia/blob/46978233a069dae08c092ba6ad77a451b1152dcb/src/mira/api/app.py#L95) por pool de conexões PostgreSQL (`psycopg_pool`) e configurar healthcheck (`/v1/saude`) verificando conexão com banco, `base_sha256` e disponibilidade do Ollama.
  4. **Orquestração local única (`Makefile`):** comandos padronizados (`make data`, `make dq`, `make db-publish`, `make test`, `make serve`).

---

## 5. Matriz de responsabilidades e desbloqueio entre áreas

| Área | Pode começar **hoje** (sem esperar ninguém) | Precisa alinhar em **S0** | Entrega para **S1** |
| --- | --- | --- | --- |
| **Eng. de Dados** | DQ Gate, `publicar_postgres.py`, ETL Open Food Facts Brasil, revisão de ligações | Schema final de `Alimento` e `Porcao` multi-fonte | Base unificada no `mira_staging` + `mira` + índices `gtin` e `pg_trgm` |
| **Desenvolvedores** | Leitor EAN no app, endpoints stub `/v1/codigo-barras` e `/v1/alimentos/buscar`, extras no `pyproject.toml` | Contrato Pydantic de entrada/saída das rotas novas | Fluxo completo no app/UI integrando Texto, EAN, Foto e Manual + `/v1/recalcular` |
| **Ciência de Dados** | Expansão de `eval/queries.jsonl`, validação humana do juiz, filtro por `tema`, promoção `T5`/`T2` | Regra de corte/consistência para OCR de rótulos e fallback | Pipeline `T5` em produção + métricas atualizadas em conjunto cego |
| **Visão Computacional** | Download/preparo dos datasets BR, coleta LGPD, treino de detector/segmentador | `label_map` fechado (`classe_visual → alimento_id`) | Serviço/modelo `/v1/analisar-foto` emitindo `ItemExtraido` + métricas offline |
| **MLOps** | `Makefile`, GitHub Actions (`ruff` + `pytest`), `Dockerfile`, `dvc remote` | Variáveis de `.env` para novos serviços/modelos | Pipeline de CI/CD + carga automatizada no banco após merge |

---

## 6. Regras de integração contínua para não quebrar o projeto

1. **Nenhuma trilha grava direto no schema ativo do Postgres:** toda nova fonte (TACO, TBCA, Open Food Facts, classes de Visão) passa por `data/curadoria/` → *Data Quality Gate* → `mira_staging` → swap atômico.
2. **Números nutricionais sempre auditáveis:** mesmo no OCR de código de barras ou na Visão Computacional, os valores são validados por Pydantic e o cálculo final continua sendo executado por [`src/mira/nutricao/calculo.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/nutricao/calculo.py).
3. **Degradação graciosa (Fallbacks entre meios):**
   - Falhou a **Visão** (baixa confiança / item ambíguo)? → Sugere confirmação ou **Escolha Manual**.
   - Falhou o **Código de Barras** (EAN ausente/inválido no OFF)? → Abre **OCR do rótulo** ou **Escolha Manual**.
   - Falhou a **LLM do Texto** (Ollama fora/timeout)? → Cai automaticamente para **`T2` (`rag_sem_llm`)** ou **Escolha Manual**.
