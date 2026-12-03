# Mira — Relatório da Semana 3: LLM × RAG

!!! info "Documento migrado"
    Relatório da sprint de comparação LLM × RAG (2026-11-13). Migrado do repositório `ia` em 2026-12-03 sem mudança de conteúdo; só os links foram ajustados. Os números posteriores (parcela cega, v8, limites da recuperação) estão em [RAG e multiagentes](rag-multiagentes.md).

Grupo 13 (Challenge II, Residência em IA) · 13/11/2026

**Resumo.** Comparamos quatro formas de combinar LLM e RAG para transformar a descrição de uma refeição em calorias e macronutrientes: a LLM sozinha, o RAG sem LLM, o RAG com a LLM só na extração e o RAG em que a LLM apenas confirma o alimento encontrado pela busca. A configuração escolhida para o produto é a última (**T5**): ela tem a menor taxa de número errado sem aviso (15 % dos itens) e erro médio de calorias por refeição de 3,1 %, contra 27,6 % da LLM sozinha. O RAG sem LLM (**T2**) fica como resposta imediata e contingência: responde em 0,1 s, sem custo, com erro de calorias de 3,4 %. Tudo roda com modelos locais e gratuitos (Qwen 2.5 7B via Ollama).

## Links

| O quê | Onde |
| --- | --- |
| Repositório | <https://github.com/residencia-ia-Challenge-2/ia> |
| Este relatório em PDF | [`docs/entrega/Relatorio_LLM_x_RAG_Mira.pdf`](../assets/pdfs/relatorio-llm-x-rag.pdf) |
| Branch desta entrega | [`feat/mvp-rag`](https://github.com/residencia-ia-Challenge-2/ia/tree/feat/mvp-rag) |
| Notebook com gráficos e tabelas por abordagem | [`notebooks/comparativo_llm_x_rag.ipynb`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/notebooks/comparativo_llm_x_rag.ipynb) |
| Notebook de análise exploratória dos dados | [`notebooks/analise_exploratoria_dados.ipynb`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/notebooks/analise_exploratoria_dados.ipynb) |
| Diário de desenvolvimento (etapas, ADRs, métricas) | [`docs/DESENVOLVIMENTO.md`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/docs/DESENVOLVIMENTO.md) |
| Entrega da semana anterior (base, chunking, banco vetorial) | [`docs/ENTREGA_SPRINT.md`](../sobre/entrega-sprint.md) |
| Pipelines dos testes | [`src/mira/pipelines/comparacao_llm.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/pipelines/comparacao_llm.py), [`src/mira/rag/extracao_regras.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/src/mira/rag/extracao_regras.py) |
| Avaliador e análise | [`eval/run_eval.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/eval/run_eval.py), [`eval/comparar_sprint.py`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/eval/comparar_sprint.py) |
| Conjunto de avaliação | [`eval/queries.jsonl`](https://github.com/residencia-ia-Challenge-2/ia/blob/9012fd18d2a9d32295a513081a087c0206da7ab4/eval/queries.jsonl) |
| Resultados brutos | [`eval/resultados/`](https://github.com/residencia-ia-Challenge-2/ia/tree/9012fd18d2a9d32295a513081a087c0206da7ab4/eval/resultados) (arquivos `*_2026-11-13.json`) |

## 1. O problema e a pergunta

A pessoa escreve a refeição em texto livre ("2 conchas de feijão e 1 filé de frango") e o Mira devolve calorias e macronutrientes. O fluxo tem três passos, e em cada um a LLM pode ou não participar:

1. **Extração:** separar o texto em itens (alimento, quantidade, unidade).
2. **Escolha do alimento:** ligar cada item a um alimento da base (TACO).
3. **Números:** calcular calorias e macros.

A pergunta da semana é: **em quais desses passos a LLM ajuda, em quais atrapalha, e por quê?**

## 2. Os quatro testes

| Teste | Pipeline | Extração | Escolha do alimento | Números |
| --- | --- | --- | --- | --- |
| **T1** — só LLM | `v1_baseline` | LLM | não há base | LLM estima |
| **T2** — RAG sem LLM | `rag_sem_llm` | regras (código) | 1º colocado da busca | base + código |
| **T3** — LLM só na extração | `rag_llm_extracao` | LLM | 1º colocado da busca | base + código |
| **T5** — LLM confirma | `rag_llm_confirma` | LLM | 1º da busca; a LLM aceita ou recusa | base + código |
| Referência (semana 2) | `v4_rag_banco` | LLM | LLM escolhe entre 5 candidatos | base + código |

- A **referência** é o RAG entregue na semana passada, medido de novo nas mesmas condições.
- O **T5** foi criado durante a sprint, depois da leitura dos erros dos outros testes (ver [limitações](#7-limitações)).
- O **T4** previsto no plano (o mesmo RAG com um modelo pago, Claude Opus 5.5) **foi cancelado**: a equipe decidiu usar apenas modelos gratuitos e locais via Ollama (ADR-032). A numeração foi mantida para coincidir com o código e o diário.

Em todos os testes com RAG, **nenhum número sai da LLM**: o código calcula `gramas × valor por 100 g` com os dados da TACO.

## 3. Metodologia

**Comparação justa.** Só muda onde a LLM entra. O resto é igual em todos os testes:

| Item | Valor |
| --- | --- |
| Conjunto de avaliação | 15 refeições, 39 itens, escritas e anotadas pela equipe; 6 itens são alimentos que não existem na TACO |
| LLM | `qwen2.5:7b` local via Ollama, temperatura 0 |
| Embeddings | `granite-embedding:278m` via Ollama |
| Busca | híbrida (texto + vetorial, fusão por RRF) em PostgreSQL 17 + pgvector |
| Base | ampliada: 597 alimentos da TACO, 1.580 medidas caseiras do IBGE, 237 sinônimos |
| Máquina | Linux com RTX 3050 de 4 GB (a mesma para todos os testes) |
| Repetições | 3 por teste; a variação entre repetições foi zero |

**Validação.** Toda saída da LLM passa por um modelo Pydantic, e um alimento fora da lista de candidatos rejeita a resposta. A taxa de JSON válido foi de 100 % em todos os testes.

**Rastreabilidade.** Cada arquivo de resultado guarda o commit, o hash do conjunto de avaliação, o hash da base e o hash do prompt usados.

### Métricas

| Métrica | O que mede |
| --- | --- |
| F1 de extração | se os itens da refeição foram encontrados |
| Quantidade / unidade | se "2" e "concha" foram lidos corretamente |
| Mapeamento | se o alimento escolhido é o anotado (só para itens que existem na base) |
| Rejeição de ausentes | de cada 100 itens que **não** existem na TACO, quantos o sistema recusa em vez de calcular |
| Gramas ±10 % | se a conversão da medida caseira ficou a até 10 % do anotado |
| MAPE kcal por item | erro percentual médio das calorias de cada item |
| MAPE kcal por refeição | erro percentual médio do total da refeição, nas 9 refeições sem item ausente da TACO |
| Latência p50 / p95 | tempo de resposta mediano e no pior caso típico |
| Tokens por refeição | custo de LLM |

### Classificação dos erros pelo efeito para a pessoa

Uma média não diz se o erro é perigoso. Por isso cada item foi classificado em:

- **Certo:** alimento certo, ou recusa correta de um alimento que não está na base.
- **Erro visível:** o sistema diz "não encontrado" para um alimento que está na base. Incomoda, mas a pessoa vê e pode corrigir.
- **Erro silencioso:** o sistema mostra um número calculado com o alimento errado, ou para um alimento que não existe na base. A pessoa não tem como saber. **É o pior erro para o produto e foi o critério principal da escolha.**
- **Sem fonte:** número estimado pela LLM, sem tabela por trás (só o T1).

## 4. Resultados

### 4.1 Métricas

| Métrica | T1 só LLM | T2 RAG sem LLM | T3 LLM só na extração | T5 LLM confirma | Ref. v4 |
| --- | --- | --- | --- | --- | --- |
| F1 extração | 0,97 | 0,99 | 1,00 | 1,00 | 1,00 |
| Quantidade | 56 % | 95 % | 95 % | 95 % | 95 % |
| Unidade | 49 % | **95 %** | 90 % | 90 % | 90 % |
| Mapeamento | — | **85 %** | **85 %** | 79 % | 82 % |
| Rejeição de ausentes | — | 0 % | 0 % | **67 %** | 33 % |
| Gramas ±10 % | 25 % | **88 %** | 84 % | 78 % | **88 %** |
| MAPE kcal por item | 91,7 % | 5,9 % | 6,1 % | **4,6 %** | 5,9 % |
| MAPE kcal por refeição | 27,6 % | 3,4 % | **2,6 %** | 3,1 % | 18,7 % |
| Latência p50 | 15,0 s | **0,1 s** | 7,3 s | 9,8 s | 10,4 s |
| Latência p95 | 30,5 s | **0,1 s** | 12,5 s | 19,9 s | 19,1 s |
| Tokens por refeição | 857 | **0** | 748 | 1.611 | 1.880 |

### 4.2 Efeito para a pessoa

| Teste | Certo | Erro visível | Erro silencioso | Sem fonte |
| --- | --- | --- | --- | --- |
| T1 só LLM | — | — | — | 100 % |
| T2 RAG sem LLM | 72 % | — | 28 % | — |
| T3 LLM só na extração | 72 % | — | 28 % | — |
| **T5 LLM confirma** | **77 %** | 8 % | **15 %** | — |
| Ref. v4 | 74 % | 3 % | 23 % | — |

### 4.3 A busca sozinha (base ampliada, 33 itens)

| Recuperador | Recall@1 | Recall@3 | MRR |
| --- | --- | --- | --- |
| Texto (BM25), sem sinônimos | 0,36 | 0,64 | 0,52 |
| Texto (BM25) | 0,76 | 0,85 | 0,83 |
| Vetorial (granite) | **0,94** | 0,97 | **0,95** |
| Híbrido (texto + vetorial) | 0,82 | **1,00** | 0,90 |
| Híbrido, sem sinônimos | 0,52 | 0,67 | 0,63 |

O híbrido sempre traz o alimento certo entre os 3 primeiros, mas o vetorial puro acerta mais vezes o 1º lugar. Os sinônimos curados ("macaxeira", "aipim") são o que mais pesa: sem eles o Recall@3 cai de 1,00 para 0,67.

## 5. O que muda com e sem LLM, e por quê

**1. A LLM sozinha erra os números (T1 × todos os outros).** O erro por refeição (27,6 %) parece moderado porque erros para cima e para baixo se compensam na soma; por item ele é de 91,7 %. A LLM também erra a leitura do texto quando faz tudo numa chamada só (56 % das quantidades). Com o RAG, o número vem da TACO e o cálculo é feito em código, auditável.

**2. A extração não precisa de LLM neste conjunto (T2 × T3).** As regras acertam tanto quanto a LLM (F1 0,99 contra 1,00) e leem melhor as unidades (95 % contra 90 %), em 0,1 s em vez de 7 s. A ressalva é que as frases do conjunto são curtas e regulares; texto mais livre tende a favorecer a LLM.

**3. A LLM escolhendo entre 5 candidatos piora o resultado (referência × T3).** Ela troca candidatos certos que a busca já tinha posto em 1º lugar: farofa → mandioca frita, carne de sol → fraldinha, ovo mexido → ovo cozido. Além disso, alguns itens ficam sem medida caseira (bife, carne de sol) e saem do total da refeição. As duas coisas explicam o MAPE por refeição de 18,7 %, concentrado em 5 das 15 refeições. Em compensação, ela corrige alguns casos em que a busca erra o 1º lugar (arroz → arroz tipo 1, "manteiga" → manteiga em vez de "couve, manteiga").

**4. Sem LLM na escolha, nada é recusado (T2 e T3).** O 1º colocado é sempre aceito, então todo alimento que não existe na base vira um número errado sem aviso: granola → cenoura crua, queijo coalho → mozarela, bolo de cenoura → cenoura cozida. A rejeição de ausentes é 0 % e o erro silencioso, 28 %.

**5. A LLM como filtro junta as duas vantagens (T5).** A busca decide e a LLM só responde "este candidato serve?". Sem lista para reordenar, ela não troca o candidato certo por outro, e ainda consegue dizer "não encontrado". Resultado: maior rejeição de ausentes (67 %) e menor erro silencioso (15 %). O custo é recusar alguns alimentos que existem (alface e tomate), o que aparece como aviso para a pessoa.

**6. A base maior dificulta a busca.** Com a base antiga (192 alimentos), o T2 e o T3 tinham mapeamento de 91 % e erro silencioso de 23 %; com a ampliada (597), 85 % e 28 %. Há mais alimentos parecidos disputando o 1º lugar. A ampliação continua valendo a pena, porque passou de 29 para 160 alimentos com medida caseira, mas o ganho de cobertura tem esse custo.

## 6. Escolha para o produto

**T5 (`rag_llm_confirma`) como configuração principal** e **T2 (`rag_sem_llm`) como resposta imediata e contingência** (ADR-031).

| Critério | T5 | Por que importa |
| --- | --- | --- |
| Erro silencioso | 15 % (o menor) | número errado sem aviso é o que mais prejudica quem usa o app |
| Rejeição de ausentes | 67 % (a maior) | o sistema reconhece o que não sabe |
| MAPE kcal por refeição | 3,1 % | praticamente igual ao melhor (2,6 %) |
| Latência p50 | 9,8 s | igual à do RAG da semana passada |
| Custo | zero | modelo local e gratuito |

O T2 complementa: em 0,1 s a pessoa já vê uma primeira estimativa, que o T5 confirma ou corrige em seguida, e o app continua funcionando se a LLM estiver fora do ar.

## 7. Limitações

- **Conjunto pequeno.** São 15 refeições e 39 itens; cada refeição pesa quase 7 % nas métricas. Diferenças de poucos pontos (77 % contra 74 %) correspondem a um ou dois itens.
- **O T5 foi desenhado depois de ler os erros deste mesmo conjunto.** O resultado dele é otimista até ser medido em refeições novas.
- **As regras do T2** foram escritas por quem já conhecia as frases do conjunto.
- **Sinônimos curados no próprio conjunto de avaliação:** o ganho deles está superestimado.
- **Anotação aproximada em alguns itens:** "ovo mexido" foi anotado como ovo frito, por ser o mais próximo na TACO.
- **Rodada com a base antiga incompleta:** só T2 e T3 foram medidos nas duas bases; T5 e a referência, só na ampliada.
- **Curadoria da ampliação ainda em revisão** pela equipe (24 ligações TACO ↔ IBGE marcadas "a revisar").
- **Latência** medida numa única máquina, com um pedido por vez.

## 8. Próximos passos

1. Validar o T5 em refeições novas (a equipe tem 25 escritas, ainda sem anotação).
2. Testar a ordem vetorial como 1º colocado do T5, já que o vetorial puro tem Recall@1 maior (0,94 contra 0,82).
3. Reduzir as recusas indevidas do T5 (alface, tomate) ajustando o prompt de confirmação.
4. Se houver tempo, repetir o T5 com outro modelo gratuito do Ollama, para medir o efeito do modelo.
5. Revisar a curadoria da base ampliada e buscar fonte para os alimentos ausentes da TACO (tapioca, queijo coalho, granola).

## 9. Como reproduzir

```bash
docker compose up -d
dvc repro && python -m mira.repositorios.postgres carregar
python -m eval.comparar_recuperadores --modelos granite-embedding:278m
for p in v1_baseline rag_sem_llm rag_llm_extracao rag_llm_confirma v4_rag_banco; do
  python eval/run_eval.py --pipeline $p --repeticoes 3; done
python -m eval.comparar_sprint
```

Requisitos: Ollama com `qwen2.5:7b` e `granite-embedding:278m`. Nenhuma chave de API é necessária.
