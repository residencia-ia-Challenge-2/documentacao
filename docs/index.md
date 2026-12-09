# Mira (FoodScan)

**Grupo 13 · Challenge II · Residência em IA · Saúde, nutrição e bem-estar digital**

O **Mira** (nome técnico do projeto **FoodScan**) automatiza o diário alimentar. Na versão atual (MVP), a pessoa descreve a refeição em texto livre — por exemplo, *"2 conchas de feijão e 1 filé de frango"* — e o Mira devolve itens, gramas, calorias, macronutrientes e uma orientação qualitativa do prato, baseada no Guia Alimentar e em outras publicações do Ministério da Saúde.

A **foto do prato** também é aceita: o modelo de visão sugere as categorias, a base preenche a porção padrão (marcada como estimada) e a pessoa confere antes de analisar. O **código de barras** consulta o Open Food Facts.

## Ideia central

!!! abstract "A LLM entende e escolhe; os números vêm da base"
    A LLM interpreta o texto e **escolhe** entre alimentos candidatos. Os **números** vêm sempre da base de dados (TACO + medidas caseiras do IBGE) e são calculados em código determinístico:

    ```text
    nutriente = gramas × valor por 100 g
    ```

O repositório de código guarda a evolução do projeto em **etapas comparáveis**: cada etapa é um pipeline completo, avaliado no mesmo conjunto de teste. Veja [Etapas e avaliação](architecture/etapas.md).

## Questão central

> Como podemos usar a inteligência artificial para tornar o controle nutricional diário uma experiência simples, precisa e sem atritos, substituindo a digitação manual de alimentos?

## Estado atual

| Item | Situação |
| --- | --- |
| Etapas 0 a 6 (fundação, baseline, RAG, banco, orientação, MVP) | Concluídas |
| Etapa 7 (relatório comparativo) | Pendente |
| Sprint LLM × RAG e Etapas 8 e 9 (multiagentes, produtos) | Comparação concluída; v8 medido nas parcelas de desenvolvimento e cega; v9 implementado, sem medição. Ver [RAG e multiagentes](ia/rag-multiagentes.md) |
| LLM utilizada | Qwen 2.5 7B local, via Ollama (ADR-014) |
| Base de dados (`mira-dados`) | Fases 1 a 3 concluídas: ETL, Data Quality, publicação atômica, Airflow; 597 alimentos e 26.389 produtos |
| Visão computacional | Integrada ao app e ao backend (`ModeloVisao`, YOLO de segmentação): sugestões de categoria + porção padrão da base; sem métricas de avaliação publicadas (ver [model card](architecture/visao-computacional.md)) |
| Pipeline do produto | `v8_multiagentes` (LangGraph), ADR-045 |
| Execução local | `scripts/bootstrap_local.sh` e `compose.dev.yaml` no `backend` ([guia](aplicacao/execucao-implantacao.md)) |
| CI/CD | `ia`: a criar · `mira-dados`: workflow pronto, ainda não executado no GitHub |

!!! warning "Divergências entre documentos"
    Os documentos de origem descrevem duas visões do produto: a de **produto** (foto do prato e código de barras como entrada principal) e a **técnica atual** (texto livre no MVP, com a foto integrada depois como sugestão revisada). As divergências estão listadas em [Fontes e histórico](sobre/fontes.md#divergencias-entre-documentos) e precisam ser resolvidas pela equipe.

## Por onde começar

<div class="grid cards" markdown>

- :material-target: **[Produto](produto/index.md)** — problema, personas, [escopo](produto/escopo.md), requisitos, riscos e métricas.
- :material-rocket-launch: **[Primeiros passos](getting-started/index.md)** — subir o MVP localmente e entender o repositório.
- :material-sitemap: **[Arquitetura](architecture/index.md)** — camadas, pipeline v5, etapas e regras fixas.
- :material-cellphone-link: **[Aplicação](aplicacao/index.md)** — stack tecnológica, execução, implantação e demonstração completa da jornada do usuário.
- :material-database: **[Dados](dados/index.md)** — arquitetura de dados, fontes, ETL, Data Quality e publicação.
- :material-robot: **[IA](ia/index.md)** — organização do `ia`, RAG e multiagentes, serviço interno e operação.
- :material-book-open-variant: **[Guias](guides/index.md)** — contribuir, testar, avaliar e criar etapas.
- :material-code-json: **[Referência](reference/index.md)** — API, contratos Pydantic, banco e glossário.
- :material-account-group: **[Sobre](sobre/index.md)** — equipe, fontes e plano de migração da documentação.

</div>

**Fontes:** [Estrutura do projeto Mira](assets/pdfs/estrutura-mira.pdf) (10/11/2026); [Definições do Projeto v2](assets/pdfs/definicoes-projeto-v2.pdf), seção 10.
