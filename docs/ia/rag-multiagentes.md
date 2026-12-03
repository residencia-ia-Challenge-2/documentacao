# RAG e multiagentes

## Regras que valem para todo pipeline

1. A partir da Etapa 2, os números vêm só da base: a LLM extrai e escolhe, e calorias e macros são calculados em código.
2. A LLM só escolhe entre os candidatos recuperados. Um `alimento_id` fora da lista faz a resposta ser rejeitada.
3. Toda saída de LLM é validada por um modelo Pydantic.
4. Só modelos locais e gratuitos, via Ollama (ADR-032): `qwen2.5:7b`, temperatura 0, e `granite-embedding:278m`.

## A busca (RAG)

A busca é híbrida e roda numa consulta SQL no PostgreSQL publicado pelo `mira-dados`: texto completo (`ts_rank`) e vetores (pgvector), fundidos por RRF. Sinônimos regionais entram na consulta e no texto indexado. No conjunto de desenvolvimento, o alimento certo está entre os 3 primeiros candidatos em todos os itens (recall@3 = 1,00): os erros que sobram vêm da extração e da escolha, não da busca.

## Os pipelines de produto

| Pipeline | Extração | Escolha do alimento | LLM por refeição |
| --- | --- | --- | --- |
| `rag_sem_llm` (T2) | regras | 1º colocado da busca, sempre aceito | nenhuma |
| `rag_llm_confirma` (T5) | LLM | 1º colocado; a LLM só aceita ou recusa ("não encontrado") | 1 + 1 por item |
| `v8_multiagentes` | LLM | como o T5, e um item recusado ganha nova busca | 5,6 a 6,5 medidas (com a orientação) |
| `v9_produtos` | LLM | o v8, com o Open Food Facts primeiro para itens com marca | como o v8, + 1 por item com marca (não medido) |

## Os grafos do `v8_multiagentes`

Os agentes do v8 são nós de dois grafos LangGraph com ordem fixa (ADR-037). Não há agentes livres nem supervisor: a LLM decide só onde agrega valor.

```mermaid
flowchart LR
    T["texto"] --> EX["extrator<br/>(LLM)"]
    EX --> ID["identificação<br/>busca + LLM confirma o 1º"]
    ID -->|"item recusado,<br/>com tentativa"| RC["recuperação<br/>(LLM reescreve a consulta)"]
    RC --> ID
    ID -->|nada pendente| VF["verificador<br/>(código: regra 2)"]
```

```mermaid
flowchart LR
    P["prato calculado"] --> OR["orientador<br/>Guia + regra oficial (LLM)"]
    OR -->|ok| FIM["orientação com fontes"]
    OR -->|"saída inválida, vazia<br/>ou barrada pelo guardrail"| RF["regras fixas<br/>(texto literal, sem LLM)"]
    RF --> FIM
```

**Limites da recuperação** (ADR-040):

- até 2 novas buscas por item e 4 por refeição;
- no serviço, nenhuma nova busca começa depois de `MIRA_PRAZO_RECUPERACAO_S` (padrão sugerido: 15 s);
- um item já coberto pelo alimento de outro item não é recuperado. Exemplo: o "queijo" separado da "Omelete, de queijo".

**Orientação:**

- os trechos do Guia são filtrados pelo perfil da pessoa (faixa e condições, ADR-035), e cada frase aplica uma regra oficial (ADR-036);
- o questionário do usuário (`perfil_usuario`, ADR-042) define a faixa quando não há perfil explícito e alimenta os guardrails;
- os guardrails (ADR-043) barram linguagem clínica e frases que contrariam uma restrição declarada (lactose, glúten, vegetariano, açúcar e sódio).

## Resultados

Apple M4, `qwen2.5:7b`, t = 0, base `0002` do `mira-dados`, 3 repetições idênticas item a item.

"Erro silencioso" é um número calculado com o alimento errado, sem aviso: é o pior erro para o produto. "Erro visível" é um "não encontrado" para um alimento que existe na base.

| Conjunto | Métrica | T5 | `v5_rag_regras` | v8 |
| --- | --- | ---: | ---: | ---: |
| Desenvolvimento (15 refeições) | certo / visível / silencioso | 72 / 15 / 13 % | 77 / 3 / 21 % | 79 / 5 / 15 % |
| | MAPE kcal por refeição | 18,6 % | 18,6 % | 7,5 % |
| | latência p50 / p95 | 12,7 / 21,3 s | 26,9 / 44,2 s | 27,3 / 45,5 s |
| Parcela cega (25 refeições novas) | certo / visível / silencioso | 73 / 10 / 17 % | 73 / 3 / 23 % | 77 / 5 / 18 % |
| | MAPE kcal por refeição | 20,1 % | 17,5 % | 18,7 %¹ |
| | refeições com orientação | — | 11 de 25 | 11 de 25 |

¹ Depois dos limites do ADR-040 (2026-12-03). Antes, 24,7 %, por causa do queijo contado duas vezes na q35. A regra foi desenhada olhando a q35, então essa refeição deixou de ser cega para esta mudança.

**Leitura:**

- o v8 reduz o erro visível e o erro de calorias por refeição;
- o erro silencioso por item não cai, então o critério do ADR-037 não é atendido à risca;
- na parcela cega, 14 de 25 refeições ficam sem orientação por regra, porque a classificação de processamento só cobre os alimentos originais do MVP (curadoria no `mira-dados`);
- o juiz da orientação (fidelidade e precisão de contexto) ainda não foi validado por pessoas.

## Questões em aberto

- Escolha final entre T5 e v8 e validação em refeições novas.
- Estender a classificação de processamento aos alimentos da base ampliada (`mira-dados`).
- Validar o LLM-juiz com pessoas (kappa ≥ 0,6).
- Levar o questionário ao prompt do v8, o que exige uma versão nova do prompt e uma medição nova.
- Medir a Etapa 9 (`v9_produtos`) no gabarito de produtos.

O histórico completo da comparação está no [Relatório LLM × RAG](relatorio-llm-x-rag.md).

**Fontes:** `docs/DESENVOLVIMENTO.md` do `ia` (seções da sprint e da Etapa 8; ADR-031, 035 a 040, 042 e 043) e `eval/resultados/`.
