# Mira — Entrega da sprint: RAG nutricional

!!! info "Documento migrado"
    Entrega da sprint de 2026-11-05 (base ampliada e RAG híbrido). Migrada do repositório `ia` em 2026-12-03 sem mudança de conteúdo; só os links foram ajustados. Os caminhos de código citados são os da época.

Documento de entrega do Grupo 13 (Challenge II, Residência em IA). **Versão em PDF:** [`docs/entrega/Entrega_RAG_Mira.pdf`](../assets/pdfs/entrega-rag.pdf), com 24 páginas e os diagramas desenhados, gerada por `python docs/entrega/gerar_pagina.py --pdf`. Descreve a base de conhecimento curada, as estratégias de divisão (chunking) e de embeddings, o banco vetorial, a arquitetura, o pipeline de ingestão e uma demonstração com consultas reais, recuperação, resposta fundamentada e evidência das fontes. O histórico completo de decisões e métricas está em [`DESENVOLVIMENTO.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/docs/DESENVOLVIMENTO.md).

## Onde está cada item pedido

| Item da entrega | Onde está |
| --- | --- |
| Base de conhecimento curada | [seção 2](#2-base-de-conhecimento-curada); catálogo em [`data/curadoria/documentos.csv`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/curadoria/documentos.csv); fontes e hashes em [`data/raw/FONTES.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/raw/FONTES.md) |
| Mínimo de 20 documentos fonte | **21 fontes**: 2 tabelas oficiais (TACO e IBGE) e 19 publicações do Ministério da Saúde ([seção 2](#2-base-de-conhecimento-curada)) |
| Estratégia de chunking | [seção 3](#3-estratégia-de-chunking); código em [`src/mira/dados/guia.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dados/guia.py) e [`src/mira/dados/documentos.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/dados/documentos.py) |
| Estratégia de embeddings | [seção 4](#4-estratégia-de-embeddings) |
| Implementação de um banco vetorial | [seção 5](#5-banco-vetorial-postgresql--pgvector): PostgreSQL 17 + pgvector, em [`src/mira/repositorios/postgres.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/repositorios/postgres.py) |
| Demonstração: consulta, recuperação, resposta e fontes | [seção 8](#8-demonstração) e o registro completo em [`docs/entrega/demonstracao.md`](demonstracao-entrega.md) |
| Diagrama de arquitetura | [seção 6](#6-arquitetura) |
| Pipeline de ingestão de dados | [seção 7](#7-pipeline-de-ingestão) |
| Documentação | este documento, o [`README.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/README.md) e o [`DESENVOLVIMENTO.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/docs/DESENVOLVIMENTO.md) |

## 1. O que o sistema faz

A pessoa descreve a refeição em texto livre ("2 conchas de feijão, 4 colheres de sopa de arroz e 1 filé de frango grelhado"). O Mira devolve os alimentos identificados, as gramas, as calorias e os macronutrientes, e uma orientação qualitativa de até duas frases, cada uma com a fonte citada.

O sistema usa **duas bases de conhecimento** com papéis diferentes:

| Base | O que contém | Para que serve | Como é usada |
| --- | --- | --- | --- |
| **Alimentos** (dados estruturados) | 192 alimentos da TACO, 337 medidas caseiras do IBGE, 45 sinônimos regionais | números: calorias e macros | a LLM **escolhe** um alimento entre os candidatos recuperados; o **código** calcula gramas × valor por 100 g |
| **Documentos** (texto) | 2.394 trechos de 19 publicações do Ministério da Saúde | orientação qualitativa | a LLM **escreve** a orientação usando só os trechos recuperados e cita o `trecho_id` de cada frase |

A regra central é que **nenhum número sai da LLM**. Ela interpreta o texto e escolhe entre opções; os valores vêm das tabelas. A Etapa 1 do projeto mediu o que acontece quando a LLM estima sozinha: o erro médio de kcal por refeição foi de 34 %. Com o RAG, caiu para 12,5 %.

## 2. Base de conhecimento curada

### 2.1 As 21 fontes

Todas são públicas e oficiais. Cada arquivo tem URL de origem, data de obtenção e SHA-256 registrados em [`data/raw/FONTES.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/raw/FONTES.md), e o `scripts/baixar_fontes.sh` baixa e confere todas.

| # | Fonte | Tipo | Ano | Uso no Mira |
| --- | --- | --- | --- | --- |
| 1 | TACO — Tabela Brasileira de Composição de Alimentos, 4ª ed. (NEPA/Unicamp) | tabela | 2011 | composição por 100 g |
| 2 | IBGE — Tabela de medidas referidas para os alimentos consumidos no Brasil (POF 2008-2009) | tabela | POF 2008-09 | medida caseira → gramas |
| 3 | Guia Alimentar para a População Brasileira, 2ª ed. | documento | 2014 | orientação (147 trechos) |
| 4–8 | Protocolos de uso do Guia Alimentar, fascículos 1 a 5 (adulto, idoso, gestante, crianças de 2 a 10 anos, adolescente) | documento | 2021–22 | orientação por público |
| 9 | Alimentos Regionais Brasileiros, 2ª ed. | documento | 2015 | alimentos regionais |
| 10 | Guia Alimentar para Crianças Brasileiras Menores de 2 Anos (versão resumida) | documento | 2021 | infância |
| 11–14 | Cadernos de Atenção Básica nº 35 (doença crônica), 36 (diabetes), 37 (hipertensão), 38 (obesidade) | documento | 2013–14 | condições crônicas |
| 15 | Alimentação Cardioprotetora | documento | s.d. | saúde cardiovascular |
| 16 | Guia de Atividade Física para a População Brasileira | documento | 2021 | complemento do Guia |
| 17 | Orientações para Avaliação de Marcadores de Consumo Alimentar na Atenção Básica | documento | 2016 | marcadores de consumo |
| 18 | Marco de Referência da Vigilância Alimentar e Nutricional na Atenção Básica | documento | 2015 | institucional |
| 19 | Instrutivo: metodologia de trabalho em grupos para ações de alimentação e nutrição | documento | 2016 | educação alimentar |
| 20 | Política Nacional de Alimentação e Nutrição | documento | 2013 | institucional |
| 21 | Manual de Terapia Nutricional na Atenção Especializada Hospitalar | documento | 2016 | hospitalar |

As publicações 4 a 21 estão no acervo da Biblioteca Virtual em Saúde (`bvsms.saude.gov.br/bvs/publicacoes/`), o mesmo do Guia. A equipe aprovou a inclusão em 2026-11-05 (ADR-028). O catálogo [`data/curadoria/documentos.csv`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/data/curadoria/documentos.csv) registra, para cada uma, `documento_id`, título, ano, URL, SHA-256, tema e relevância para o Mira (alta, média ou baixa).

### 2.2 O que é "curado"

Cada decisão humana fica num arquivo próprio em [`data/curadoria/`](https://github.com/residencia-ia-Challenge-2/ia/tree/9012fd18d2a9d32295a513081a087c0206da7ab4/data/curadoria), versionado no Git e separado dos dados gerados (ADR-010). O ETL **lê** a curadoria e **nunca** escreve nela.

| Arquivo | Decisão | Exemplo |
| --- | --- | --- |
| `alimentos_mvp.csv` | quais alimentos da TACO o MVP precisa cobrir (29) | "Feijão, carioca, cozido" é exigido pela refeição "2 conchas de feijão" |
| `ligacoes_taco_ibge.csv` | qual alimento do IBGE corresponde a cada alimento da TACO (a sugestão automática errou 7 de 29) | "Feijão, carioca, cozido" ↔ "FEIJAO (PRETO, MULATINHO, ...)" |
| `sinonimos.csv` | nomes regionais | macaxeira e aipim → mandioca |
| `grupos_guia.csv` | grupo do Guia e nível de processamento de cada alimento | a TACO põe mandioca em "verduras", e o Guia, em "raízes e tubérculos" |
| `documentos.csv` | quais publicações entram na base de documentos | 19 documentos, com URL e hash |

Outras regras da curadoria:
- **Valores sem dado não viram zero.** "Tr" (traço) vira 0; "NA", "*" e vazio viram nulo, e um total com algum nulo aparece como parcial (ADR-002 e ADR-011).
- **A base inclui distratores.** Além dos 29 alimentos exigidos, entram os 163 da mesma família na TACO (todos os "Feijão, ..."), para que a busca tenha de escolher de verdade (ADR-007).
- **O que não está na base vira "não encontrado".** Tapioca, queijo coalho e granola não estão na TACO, e o sistema diz isso em vez de estimar.

## 3. Estratégia de chunking

As duas bases são divididas de formas diferentes, porque guardam coisas diferentes.

### 3.1 Alimentos: um registro, um documento

Cada alimento é um documento indexado. O texto indexado descreve só o que identifica o alimento, **sem nenhum número**:

```
Mandioca, cozida. Grupo: Verduras, hortaliças e derivados. Preparo: cozida. Também conhecido como: aipim, macaxeira, mandioca.
```

Os números ficam em colunas da tabela e são lidos depois que a LLM escolhe o alimento. Isso impede que a busca ou a LLM "vejam" valores nutricionais e os misturem na resposta (regra 1).

### 3.2 Documentos: por seção, com 300 a 500 tokens

| Decisão | Valor | Por quê |
| --- | --- | --- |
| Unidade de divisão | a **seção** do documento; um trecho nunca cruza seções | cada trecho trata de um assunto só ("Grupo dos feijões") e pode ser citado com capítulo, seção e página |
| Tamanho-alvo | 160 a 265 palavras (**≈ 300 a 500 tokens** do Qwen 2.5) | cabe 5 trechos no prompt da orientação com folga; medido: 1,9 token por palavra neste português técnico |
| Junção | parágrafos da mesma seção são somados até o alvo; um parágrafo maior que o máximo é cortado em fim de frase | não corta no meio de uma ideia |
| Sobras | menos de 60 palavras no fim de uma seção vão para o trecho anterior; menos de 10 palavras são descartadas | evita trechos sem conteúdo |
| Sobreposição | nenhuma | as seções já delimitam o assunto; sobreposição só duplicaria texto nos 5 trechos do prompt |
| Metadados de cada trecho | `trecho_id`, documento, capítulo, seção, página inicial e final, palavras, tokens estimados | a citação mostra de onde veio cada frase |

**Como a estrutura sai dos PDFs.** Nenhum dos PDFs tem sumário embutido, então a estrutura vem da tipografia, lida com PyMuPDF:
- **Guia Alimentar** (ETL próprio, `guia.py`): títulos de capítulo em fonte de 24 pt ou mais, seções em GothamMedium, cabeçalhos corridos e números de página removidos pelo estilo. No Capítulo 3, os títulos usam a fonte do corpo ("Grupo dos feijões"), e são reconhecidos como blocos de uma linha curta sem pontuação final.
- **As outras 18 publicações** (ETL genérico, `documentos.py`), com regras relativas a cada documento:
  - **corpo:** o tamanho de fonte com mais caracteres;
  - **título:** linha de até 20 palavras com fonte ≥ 1,15 × corpo, ou em negrito; é capítulo se a fonte for ≥ 1,5 × corpo;
  - **removido:** cabeçalhos e rodapés (a mesma linha em 25 % ou mais das páginas), números de página, linhas de sumário, ficha catalográfica e texto com menos de 6 pt;
  - **ignorado até o próximo título grande:** "Referências", "Bibliografia", "Sumário", "Lista de…", "Equipe", "Elaboração", "Anexos".

**Resultado:** 2.394 trechos, com mediana de 332 tokens e percentil 90 de 466.

| Documento | Trechos | Documento | Trechos |
| --- | --- | --- | --- |
| Alimentos Regionais | 661 | Política Nacional (PNAN) | 65 |
| CAB 38 — obesidade | 221 | Marco de Vigilância | 64 |
| CAB 35 — doença crônica | 218 | Protocolos, fascículo 1 | 51 |
| Instrutivo de grupos | 193 | Manual hospitalar | 51 |
| CAB 36 — diabetes | 176 | Protocolos, fascículo 4 | 41 |
| **Guia Alimentar** | **147** | Protocolos, fascículo 5 | 38 |
| Crianças menores de 2 anos | 132 | Marcadores de consumo | 30 |
| CAB 37 — hipertensão | 123 | Protocolos, fascículo 2 | 27 |
| Atividade física | 115 | Protocolos, fascículo 3 | 25 |
| | | Alimentação Cardioprotetora | 16 |

**Conferências** (`tests/test_documentos.py`):
- nenhum trecho contém ficha catalográfica nem ISBN;
- nenhum trecho está sob "Sumário" ou "Referências";
- menos de 1 % tem marcas de lista bibliográfica (sobraram 5, num quadro do Instrutivo);
- nenhum passa de 650 tokens estimados.

## 4. Estratégia de embeddings

| Decisão | Valor |
| --- | --- |
| Modelo | **`granite-embedding:278m`** (IBM, multilíngue, 278 M parâmetros), rodando localmente no Ollama |
| Dimensão | 768, vetores normalizados (norma 1) |
| Similaridade | cosseno (`<=>` no pgvector, com `vector_cosine_ops`) |
| Texto embutido (alimentos) | o texto indexado da seção 3.1, sem números |
| Texto embutido (documentos) | `título do documento. capítulo. seção. texto do trecho`; o contexto ajuda a busca ("Cadernos de Atenção Básica nº 36 … diabetes") |
| Consultas | o mesmo modelo, sem prefixo (o granite não usa prefixo de consulta) |
| Cache | os vetores dos documentos ficam em `cache/embeddings/`, com o hash dos textos no nome; uma recarga sem mudança não recalcula |

**Por que este modelo.** Comparamos três modelos multilíngues, e também o BM25 sozinho e a fusão, nos 33 itens anotados do conjunto de avaliação, com extração perfeita (Etapa 2, ADR-018):

| Recuperador | R@1 | R@3 | R@5 | MRR |
| --- | --- | --- | --- | --- |
| BM25 (texto) | 0,82 | 0,94 | 1,00 | 0,89 |
| Embeddings bge-m3 (568 M) | 0,73 | 0,85 | 0,94 | 0,81 |
| Embeddings snowflake-arctic-embed2 (568 M) | 0,85 | 0,91 | 0,91 | 0,88 |
| Embeddings granite-embedding (278 M) | **0,97** | 0,97 | 1,00 | **0,98** |
| **Híbrido texto + granite (RRF), escolhido** | 0,91 | **1,00** | **1,00** | 0,95 |

O menor dos três modelos foi o melhor. O híbrido é a única configuração com R@3 = 1,00, ou seja, com o alimento certo sempre entre os candidatos que a LLM vê; por isso a busca usa a fusão, e não o vetorial sozinho.

**Por que híbrido.** Os dois recuperadores erram em coisas diferentes:
- o vetorial acha "macaxeira" ≈ "mandioca", mas põe "Feijão, carioca, **cru**" a 0,943 do feijão cozido;
- o texto respeita a palavra "cozido", mas não sabe que macaxeira é mandioca sem o sinônimo.

A fusão **RRF** (Reciprocal Rank Fusion) combina as posições: `nota(d) = Σ 1 / (60 + posição de d em cada lista)`.

**Limitação medida.** O contexto do granite é de 512 tokens do próprio tokenizador dele. **30 dos 2.394 trechos (1,3 %)** passam disso, quase todos dos Cadernos de Atenção Básica 36 e 37 (tabelas densas). Nesses casos, o Ollama corta o final do trecho antes de gerar o vetor. A busca por texto continua vendo o trecho inteiro, e a fusão compensa em parte.

## 5. Banco vetorial: PostgreSQL + pgvector

**Por que PostgreSQL + pgvector, e não um banco só de vetores.** A busca híbrida inteira (texto, vetor e fusão) cabe numa única consulta SQL, ao lado dos dados relacionais (alimento → medidas → sinônimos → grupo do Guia). É também o banco que o aplicativo usará, e dispensa um serviço a mais (ADR-021).

| Item | Valor |
| --- | --- |
| Servidor | PostgreSQL 17 com pgvector 0.8.7, em Docker (`docker-compose.yml`, imagem `pgvector/pgvector:pg17`) |
| Driver | `psycopg` 3, com SQL escrito à mão; os vetores vão como texto (`'[0.1,0.2,…]'::vector`) |
| Schema | `mira` |
| Carga | `python -m mira.repositorios.postgres carregar`: recria o schema a partir de `data/processed/` em cerca de 1 min (2.394 embeddings; a recarga com cache leva menos de 5 s) |
| Integridade | a carga grava o hash dos Parquets em `metadados`; o repositório recusa um banco carregado de outra versão da base |

### 5.1 Tabelas

| Tabela | Linhas | Colunas principais |
| --- | --- | --- |
| `alimentos` | 192 | `alimento_id`, nome, grupo, preparo, kcal, proteína, lipídios, carboidrato, fibra (por 100 g), `texto_indexado`, `tsv_tokens`, `tsv_portugues`, `embedding vector(768)` |
| `medidas` | 337 | `alimento_id`, medida, gramas, código e preparação do IBGE |
| `sinonimos` | 45 | `alimento_id`, termo, fonte |
| `grupos_guia` | 192 | `alimento_id`, grupo do Guia, processamento |
| `documentos` | 19 | `documento_id`, título, ano, URL, SHA-256, tema, relevância |
| `trechos` | 147 | trechos só do Guia (Etapa 5, preservada para comparação) |
| `trechos_ampliados` | 2.394 | `trecho_id`, `documento_id`, capítulo, seção, páginas, texto, `tsv_tokens`, `tsv_portugues`, `embedding vector(768)` |
| `metadados` | 4 | hash da base, modelo de embeddings, dimensão, data da carga |

**Índices:**
- **HNSW** (`vector_cosine_ops`) nos embeddings, para a busca vetorial aproximada;
- **GIN** nos `tsvector`, para a busca por texto;
- B-tree nas chaves.

Com esse volume (192 alimentos e 2.394 trechos), o planejador ainda prefere a varredura exata ao HNSW (conferido com `EXPLAIN`): a busca vetorial é exata. O índice fica pronto para quando a base crescer para dezenas de milhares de trechos, e aí a busca passa a ser aproximada.

### 5.2 A busca híbrida numa consulta

```sql
WITH textual AS (                         -- full-text: ts_rank sobre o tsvector (GIN)
  SELECT trecho_id, row_number() OVER (ORDER BY nota DESC, trecho_id) AS pos
  FROM (SELECT trecho_id, ts_rank(tsv_tokens, q) AS nota
        FROM mira.trechos_ampliados, to_tsquery('simple', :consulta_com_ou) q
        WHERE tsv_tokens @@ q) t
  ORDER BY pos LIMIT 20),
vetorial AS (                             -- vetorial: distância de cosseno (HNSW)
  SELECT trecho_id, row_number() OVER (ORDER BY dist, trecho_id) AS pos
  FROM (SELECT trecho_id, embedding <=> :vetor_da_consulta AS dist
        FROM mira.trechos_ampliados ORDER BY embedding <=> :vetor_da_consulta LIMIT 20) v)
SELECT trecho_id, sum(1.0 / (60 + pos)) AS nota  -- fusão RRF
FROM (SELECT trecho_id, pos FROM textual UNION ALL SELECT trecho_id, pos FROM vetorial) r
GROUP BY trecho_id ORDER BY nota DESC, trecho_id LIMIT :k;
```

A mesma classe (`BuscaHibrida`) serve aos alimentos e aos trechos. Um teste confere que a fusão feita em SQL dá exatamente o ranking da implementação manual da Etapa 2. A consulta de texto usa **OU** entre os termos: o padrão `plainto_tsquery` exige todos e não acharia nada.

### 5.3 Como acessar

```bash
docker exec -it mira-postgres psql -U mira -d mira       # host localhost, porta 5432, usuário e senha mira (desenvolvimento)
```

```sql
SELECT documento_id, count(*) FROM mira.trechos_ampliados GROUP BY 1 ORDER BY 2 DESC;      -- trechos por documento
SELECT b.nome, round((1 - (b.embedding <=> a.embedding))::numeric, 3) AS cosseno           -- vizinhos vetoriais
FROM mira.alimentos a, mira.alimentos b
WHERE a.alimento_id = 'taco_561' AND b.alimento_id <> a.alimento_id
ORDER BY b.embedding <=> a.embedding LIMIT 5;
```

## 6. Arquitetura

```mermaid
flowchart LR
    U([Pessoa]) -->|texto da refeição| UI[Interface Streamlit<br/>app/streamlit_app.py]
    UI -->|POST /v1/analisar-refeicao<br/>/v1/orientar · /v1/recalcular| API[API FastAPI<br/>src/mira/api]
    API --> P[Pipeline v5<br/>src/mira/pipelines]
    subgraph RAG [Pipeline RAG]
      direction TB
      P --> E[1. Extração<br/>LLM]
      E --> S[2. Sinônimos]
      S --> B1[3. Busca híbrida<br/>de alimentos]
      B1 --> C[4. Escolha entre candidatos<br/>LLM, id validado]
      C --> K[5. Gramas × TACO<br/>código, sem LLM]
      K --> G[6. Grupos do Guia]
      G --> B2[7. Busca híbrida<br/>de trechos]
      B2 --> O[8. Orientação citada<br/>LLM, validada]
    end
    B1 <-->|SQL: ts_rank + pgvector + RRF| DB[(PostgreSQL 17 + pgvector<br/>alimentos · medidas · trechos_ampliados)]
    B2 <--> DB
    K <-->|medidas e valores por 100 g| DB
    E & C & O <-->|JSON Schema| LLM[[Ollama<br/>qwen2.5:7b, t = 0]]
    B1 & B2 -->|vetor da consulta| EMB[[Ollama<br/>granite-embedding:278m]]
```

**Garantias em cada fronteira:**
- **saídas da LLM:** toda saída é validada por um modelo Pydantic (regra 3);
- **escolha do alimento:** o esquema só aceita ids da lista de candidatos (`Literal`), e um id fora dela rejeita a resposta (regra 2);
- **orientação:** cada frase precisa citar ao menos um trecho recuperado e não pode conter números;
- **cálculo:** os números vêm só do banco, multiplicados em código (regra 1).

## 7. Pipeline de ingestão

```mermaid
flowchart LR
    subgraph RAW [data/raw — DVC, com SHA-256 em FONTES.md]
      T[TACO .xls]
      I[IBGE medidas .zip]
      GA[Guia Alimentar .pdf]
      PM[18 publicações MS .pdf]
    end
    subgraph CUR [data/curadoria — Git, decisão humana]
      AM[alimentos_mvp.csv]
      LI[ligacoes_taco_ibge.csv]
      SI[sinonimos.csv]
      GG[grupos_guia.csv]
      DC[documentos.csv]
    end
    T -->|taco| TI[interim/taco.parquet]
    I -->|medidas_ibge| MI[interim/ibge_medidas.parquet]
    TI & MI -->|sugerir_ligacoes| SL[interim/ligacoes_sugeridas.csv] -.->|revisão humana| LI
    TI & MI & AM & LI & SI -->|base_mvp| AL[processed/alimentos<br/>medidas · sinonimos]
    GA -->|guia| GT[processed/guia_trechos]
    AL & GG -->|grupos_guia| GP[processed/grupos_guia]
    PM & DC & GT -->|documentos| DT[processed/documentos_trechos]
    AL & GT & GP & DT -->|carregar: embeddings + tsvector| DB[(PostgreSQL + pgvector)]
```

**Os passos:**
1. `bash scripts/baixar_fontes.sh` baixa as 21 fontes e confere o SHA-256 de cada uma.
2. `dvc repro` roda os seis estágios do `dvc.yaml`, e cada linha produzida é validada por um modelo Pydantic. O DVC só refaz o que mudou, e uma segunda execução não altera nada.
3. `python -m mira.repositorios.postgres carregar` gera os embeddings (com cache) e os `tsvector`, recria o schema e grava o hash da base.

A sugestão automática de ligações TACO ↔ IBGE (fuzzy matching) **não** vai direto para a base: ela passa por revisão humana e vira `ligacoes_taco_ibge.csv`.

## 8. Demonstração

O comando `python -m eval.demonstracao` submete cinco refeições ao sistema completo (`v5_rag_ampliado`) e grava toda a evidência em [`docs/entrega/demonstracao.md`](demonstracao-entrega.md) e em `demonstracao.json`. Para cada consulta, o registro mostra:

1. os itens extraídos pela LLM;
2. a **recuperação de alimentos**: as três listas (só texto, só vetorial e a fusão RRF que a LLM vê), com as notas, e o alimento escolhido;
3. o **cálculo**, com a fonte de cada número: medida caseira do IBGE (código e preparação) → gramas → kcal por 100 g da TACO (número do alimento);
4. os **documentos recuperados**: `trecho_id`, documento, capítulo, seção e página;
5. a **resposta fundamentada**, em que cada frase traz o trecho que a apoia, transcrito.

**Resultado das cinco consultas** (`docs/entrega/demonstracao.md`):

| Consulta | Total | Itens | Trechos recuperados (documentos) | Resposta |
| --- | --- | --- | --- | --- |
| 2 conchas de feijão, 4 colheres de sopa de arroz e 1 filé de frango grelhado | 501 kcal | feijão → Feijão, carioca, cozido; arroz → Arroz, tipo 1, cozido; filé de frango → Frango, peito, sem pele, grelhado | 5 (cab38, crianca2, guia) | 2 frase(s), citando guia_023, guia_067 |
| macaxeira cozida 150g e carne de sol | 188 kcal | macaxeira → Mandioca, cozida; carne de sol → Carne, bovina, fraldinha, com gordura, cozida (sem medida) | 5 (cab38, crianca2, guia) | 2 frase(s), citando crianca2_0041, guia_023, guia_074, guia_082 |
| duas fatias de pão integral com requeijão | 242 kcal | pão → Pão, trigo, forma, integral; requeijão → Queijo, requeijão, cremoso | 5 (cab38, guia) | 2 frase(s), citando guia_036, guia_081 |
| almocei arroz integral, lentilha e uma maçã de sobremesa | 372 kcal | arroz integral → Arroz, integral, cozido; lentilha → Lentilha, cozida; maçã → Maçã, Fuji, com casca, crua | 5 (cab38, guia) | 2 frase(s), citando guia_023, guia_067 |
| uma fatia de pizza de calabresa | — | pizza → não encontrado (fora da base) | 0 (—) | sem orientação (nenhum alimento identificado) |

**Exemplo de resposta com evidência** (consulta 4, "almocei arroz integral, lentilha e uma maçã de sobremesa", fora do conjunto de avaliação):

> Seu almoço com arroz integral, lentilha e maçã está muito bem equilibrado! Esses alimentos são excelentes fontes de nutrientes e ajudam a manter uma alimentação saudável.

- `guia_067` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos feijões, p. 66–67: “Este grupo inclui vários tipos de feijão e outros alimentos do grupo das leguminosas, como ervilhas, lentilhas e grão-de-bico. Há muitas variedades de feijão no Brasil: preto, branco, mulatinho, carioca, fradinho, feijão-fava, feijão-de-corda, entre muitos out…”
- `guia_023` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28: “Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moagem e fermentação são exemplos de processos mínimos que transformam alimentos in natura em minimamente processados. Note-se que, como em todo processa…”

> Continue escolhendo alimentos in natura ou minimamente processados, como o arroz integral e as lentilhas, que são ricos em fibras e nutrientes essenciais.

- `guia_023` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28: “Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moagem e fermentação são exemplos de processos mínimos que transformam alimentos in natura em minimamente processados. Note-se que, como em todo processa…”

A consulta 5 ("uma fatia de pizza de calabresa") mostra o comportamento diante de algo que a base não tem: o item vira "não encontrado", o total fica vazio e o sistema não escreve orientação, em vez de inventar números ou conselhos.

## 9. Avaliação

Todas as etapas foram avaliadas no mesmo conjunto: 15 refeições anotadas, 39 itens, com 3 repetições a temperatura 0. Os resultados estão em [`eval/resultados/`](https://github.com/residencia-ia-Challenge-2/ia/tree/9012fd18d2a9d32295a513081a087c0206da7ab4/eval/resultados).

| Etapa | O que mudou | F1 extração | Mapeamento correto | Recall@3 | Erro médio de kcal por refeição | Latência p95 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | LLM sozinha | 0,98 | — | — | 34 % | 21,2 s |
| 2 | RAG feito à mão (BM25 + embeddings + RRF) | 1,00 | 88 % | 1,00 | 15 % | 17,6 s |
| 3 | RAG com LangChain | 1,00 | 85 % | 1,00 | 16 % | 17,5 s |
| 4 | RAG com PostgreSQL + pgvector | 1,00 | 85 % | 1,00 | 13 % | 19,2 s |
| 5 | + orientação do Guia | 1,00 | 85 % | 1,00 | 13 % | 45,1 s |
| 5 | base ampliada (21 fontes) | 1,00 | 85 % | 1,00 | 13 % | 28.6 s |

**Orientação: só o Guia × base ampliada** (mesmas 15 refeições, mesmo juiz qwen2.5:7b; ainda **não validado** pela equipe):

| Métrica | Só o Guia (147 trechos) | Base ampliada (2.394 trechos) |
| --- | --- | --- |
| Refeições com orientação | 14 de 15 | 15 de 15 |
| Precisão de contexto (trechos relevantes / recuperados) | 0.67 | 0.62 |
| Fidelidade estrita (frases "apoiadas") | 50 % | 54 % |
| Fidelidade contando "parcial" | 81 % | 93 % |
| Latência p50 / p95 | 22,9 s / 45,1 s | 24.3 s / 28.6 s |
| Tokens por refeição | 4.309 | 4583 |

**Leitura dos resultados:**
- 32 % dos trechos recuperados (23 de 71) vêm das publicações novas, principalmente do Caderno de Atenção Básica 38 (obesidade), com 14; o juiz considerou relevantes 52 % deles, contra 67 % dos trechos do Guia;
- as frases citam o Guia 42 vezes e as outras publicações 7 vezes;
- a fidelidade melhorou um pouco, e todas as refeições passaram a ter orientação;
- a precisão de contexto caiu, porque as consultas por grupo ("Grupo dos feijões") também trazem trechos de públicos específicos, como o Guia para crianças menores de 2 anos, numa refeição de adulto.

O p95 da base ampliada saiu menor que o da Etapa 5. Não há motivo para ela ser mais rápida, e a diferença provavelmente é variação entre as rodadas na mesma máquina. A mediana (+1,4 s) é coerente com os 274 tokens a mais por refeição.

## 10. Limitações conhecidas

- **O juiz não foi validado.** A orientação é avaliada por uma LLM-juiz do mesmo porte que o gerador (qwen2.5:7b), e a validação humana em amostra está pendente (`docs/revisao/etapa5_juiz*.csv`).
- **O gerador vai além dos trechos.** Às vezes ele sugere alimentos que não aparecem nos trechos recuperados, ou contradiz a classificação que recebe (ver Etapa 5 no diário).
- **O conjunto de avaliação é pequeno:** 15 refeições, e os sinônimos foram curados a partir dele, o que superestima o ganho deles.
- **Os embeddings cortam trechos longos:** 1,3 % dos trechos passam do contexto do modelo.
- **A estrutura dos PDFs sai de heurísticas.** Algumas seções da base ampliada ficaram com títulos imperfeitos (fragmentos de título de várias linhas). O texto está correto; o rótulo nem sempre.
- **Latência:** com um modelo de 7B local, são 15 a 20 s até os números.

## 11. Como reproduzir

```bash
pip install -e ".[dev]"
ollama pull qwen2.5:7b && ollama pull granite-embedding:278m
cp .env.example .env
bash scripts/baixar_fontes.sh                      # 21 fontes, com conferência do SHA-256
dvc repro                                          # ingestão: data/raw → data/processed
docker compose up -d
python -m mira.repositorios.postgres carregar      # banco vetorial
python -m eval.demonstracao                        # demonstração com evidências
python eval/run_eval.py --pipeline v5_rag_ampliado --repeticoes 3
python -m eval.avaliar_orientacao --pipeline v5_rag_ampliado
uvicorn mira.api.app:app --port 8000 & streamlit run app/streamlit_app.py
```
