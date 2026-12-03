# Demonstração do Mira — consultas, recuperação, resposta e fontes

!!! info "Documento migrado"
    Demonstração gerada por `eval/demonstracao.py` para a entrega de 2026-11-05: consultas reais com a evidência do RAG. Migrada do repositório `ia` em 2026-12-03 sem mudança de conteúdo. Os dados brutos estão em [demonstracao.json](../assets/entrega/demonstracao.json).

Gerado por `python -m eval.demonstracao` em 2026-11-05T16:53:37 (commit `315794e`), pipeline `v5_rag_ampliado`, LLM `ollama:qwen2.5:7b` (t = 0). Os números vêm da TACO e do IBGE; a orientação, só dos trechos recuperados. Cada frase da resposta aponta para o trecho que a apoia.

## 1. "2 conchas de feijão, 4 colheres de sopa de arroz e 1 filé de frango grelhado"

Tempo total: 24.6 s · chamadas à LLM: 5 · tokens: 4749

### 1–2. Itens extraídos e alimentos recuperados

**feijão** (2 concha) — consulta à base: `feijão`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Feijão, carioca, cozido (0.076) | Feijão, carioca, cozido (0.7801) | Feijão, carioca, cozido (0.0328) |
| 2 | Feijão, broto, cru (0.0608) | Feijão, carioca, cru (0.7196) | Feijão, carioca, cru (0.032) |
| 3 | Feijão, carioca, cru (0.0608) | Feijão, jalo, cru (0.7109) | Feijão, broto, cru (0.0311) |
| 4 | Feijão, fradinho, cozido (0.0608) | Feijão, jalo, cozido (0.7108) | Feijão, fradinho, cozido (0.031) |
| 5 | Feijão, fradinho, cru (0.0608) | Feijão, fradinho, cozido (0.7059) | Feijão, jalo, cru (0.0308) |

Escolha da LLM: **Feijão, carioca, cozido** (`taco_561`). Medida: 2 × concha = 2 × 140 g (IBGE POF 2008-2009, cód. 6303102, "NAO SE APLICA") → **280 g** × 76.4 kcal/100 g (TACO nº 561) = **214 kcal**.

**arroz** (4 colher de sopa) — consulta à base: `arroz`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Arroz, integral, cozido (0.076) | Arroz, tipo 1, cozido (0.75) | Arroz, integral, cozido (0.0325) |
| 2 | Arroz, tipo 1, cozido (0.076) | Arroz, integral, cozido (0.7488) | Arroz, tipo 1, cozido (0.0325) |
| 3 | Arroz, integral, cru (0.0608) | Arroz, integral, cru (0.6856) | Arroz, integral, cru (0.0317) |
| 4 | Arroz, tipo 1, cru (0.0608) | Arroz, tipo 1, cru (0.6823) | Arroz, tipo 1, cru (0.0312) |
| 5 | Arroz, tipo 2, cozido (0.0608) | Arroz, tipo 2, cozido (0.6705) | Arroz, tipo 2, cozido (0.0308) |

Escolha da LLM: **Arroz, tipo 1, cozido** (`taco_3`). Medida: 4 × colher de sopa = 4 × 25 g (IBGE POF 2008-2009, cód. 6300101, "NAO SE APLICA") → **100 g** × 128.3 kcal/100 g (TACO nº 3) = **128 kcal**.

**filé de frango** (1 unidade) — consulta à base: `filé de frango grelhado (Frango, peito, sem pele, grelhado)`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Frango, peito, sem pele, grelhado (0.0713) | Frango, peito, sem pele, grelhado (0.896) | Frango, peito, sem pele, grelhado (0.0328) |
| 2 | Frango, peito, sem pele, cozido (0.0405) | Frango, peito, sem pele, cozido (0.8568) | Frango, peito, sem pele, cozido (0.0323) |
| 3 | Frango, peito, sem pele, cru (0.0405) | Frango, peito, sem pele, cru (0.8513) | Frango, peito, sem pele, cru (0.0317) |
| 4 | Carne, bovina, contra-filé, sem gordura, grelhado (0.0329) | Frango, coxa, sem pele, cozida (0.8477) | Frango, coxa, sem pele, cozida (0.0306) |
| 5 | Carne, bovina, filé mingnon, sem gordura, grelhado (0.0329) | Frango, inteiro, sem pele, cozido (0.8426) | Frango, caipira, inteiro, sem pele, cozido (0.0301) |

Escolha da LLM: **Frango, peito, sem pele, grelhado** (`taco_410`). Medida: 1 × unidade = 1 × 100 g (IBGE POF 2008-2009, cód. 7800402, "GRELHADO(A)/BRASA/CHURRASCO") → **100 g** × 159.2 kcal/100 g (TACO nº 410) = **159 kcal**.

**Totais (só da base):** 501 kcal · proteína 47.9 g · carboidrato 66.1 g · lipídios 4.2 g · fibra — g

### 3. Documentos recuperados

Consultas à base de documentos (uma por grupo do prato): `Grupo dos feijões | Grupo dos cereais | Grupo das carnes e ovos | alimento in natura ou minimamente processado`

| # | Trecho | Documento e localização | Início do texto |
| --- | --- | --- | --- |
| 1 | `guia_067` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos feijões, p. 66–67 | Este grupo inclui vários tipos de feijão e outros alimentos do grupo das leguminosas, como ervilhas, lentilhas… |
| 2 | `cab38_0105` | Cadernos de Atenção Básica nº 38 — Estratégias para o cuidado da pessoa com doença crônica: obesidade (2014), saudável — Grupo, p. 86 | 4.4.2 Diretriz 2 – Cereais, tubérculos e raízes Grupo dos alimentos ricos em amido, fonte de energia, que deve… |
| 3 | `guia_082` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo das carnes e ovos, p. 81 | Este grupo inclui carnes de gado, porco, cabrito e cordeiro (as chamadas carnes vermelhas), carnes de aves e d… |
| 4 | `guia_023` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28 | Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moa… |
| 5 | `crianca2_0035` | Guia Alimentar para Crianças Brasileiras Menores de 2 Anos — versão resumida (2021), Aditivos e adoçantes — Grupo dos feijões (leguminosas), p. 26 | Feijão (branco, carioca, feijão-de-corda, feijão-fava, fradinho, jalo-roxo, mulatinho, preto, rajado, roxinho,… |

### 4. Resposta fundamentada e evidência das fontes

> **1.** Você está fazendo uma refeição equilibrada com feijão, arroz e frango grelhado, todos alimentos in natura ou minimamente processados recomendados pelo Guia.

- `guia_023` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28
  > Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moagem e fermentação são exemplos de processos mínimos que transformam alimentos in natura em minimamente processados. Note-se que, como em todo processamento mínimo, não há agregação de sal, açúcar, óleos, gorduras ou outras substâncias ao alimento. Alimentos in natura tendem a se deteriorar muito rapidamente e esta é a principal razão para que sejam minimamente processados antes de sua aquisição. Processos mínimos aumentam a duração dos alimentos in natura , preservando-os e tornando-os…
- `guia_067` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos feijões, p. 66–67
  > Este grupo inclui vários tipos de feijão e outros alimentos do grupo das leguminosas, como ervilhas, lentilhas e grão-de-bico. Há muitas variedades de feijão no Brasil: preto, branco, mulatinho, carioca, fradinho, feijão-fava, feijão-de-corda, entre muitos outros. Entre os alimentos que fazem parte do grupo das leguminosas e compartilham propriedades nutricionais e usos culinários com o feijão, os mais consumidos são as ervilhas, as lentilhas e o grão-de-bico. A alternância entre diferentes tipos de feijão e de outras leguminosas amplifica o aporte de nutrientes e, mais importante, traz novos …

> **2.** Tente variar os tipos de feijão para aproveitar diferentes nutrientes e sabores, como sugerido no Guia.

- `guia_067` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos feijões, p. 66–67
  > Este grupo inclui vários tipos de feijão e outros alimentos do grupo das leguminosas, como ervilhas, lentilhas e grão-de-bico. Há muitas variedades de feijão no Brasil: preto, branco, mulatinho, carioca, fradinho, feijão-fava, feijão-de-corda, entre muitos outros. Entre os alimentos que fazem parte do grupo das leguminosas e compartilham propriedades nutricionais e usos culinários com o feijão, os mais consumidos são as ervilhas, as lentilhas e o grão-de-bico. A alternância entre diferentes tipos de feijão e de outras leguminosas amplifica o aporte de nutrientes e, mais importante, traz novos …

## 2. "macaxeira cozida 150g e carne de sol"

Tempo total: 20.0 s · chamadas à LLM: 4 · tokens: 4413

### 1–2. Itens extraídos e alimentos recuperados

**macaxeira** (150 g) — consulta à base: `macaxeira cozida (Mandioca, cozida; Mandioca, frita)`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Mandioca, frita (0.0587) | Mandioca, cozida (0.855) | Mandioca, cozida (0.0325) |
| 2 | Mandioca, cozida (0.0532) | Mandioca, frita (0.8471) | Mandioca, frita (0.0325) |
| 3 | Carne, bovina, fraldinha, com gordura, cozida (0.019) | Mandioca, crua (0.7916) | Carne, bovina, fraldinha, com gordura, cozida (0.0302) |
| 4 | Carne, bovina, língua, cozida (0.019) | Mandioca, farofa, temperada (0.7747) | Frango, coxa, sem pele, cozida (0.0294) |
| 5 | Carne, bovina, paleta, sem gordura, cozida (0.019) | Frango, caipira, inteiro, com pele, cozido (0.7535) | Mandioca, crua (0.0294) |

Escolha da LLM: **Mandioca, cozida** (`taco_129`). Medida: 150 g informados pela pessoa → **150 g** × 125.4 kcal/100 g (TACO nº 129) = **188 kcal**.

**carne de sol**  — consulta à base: `carne de sol (Carne, bovina, seca, cozida)`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Carne, bovina, seca, cozida (0.072) | Carne, bovina, seca, cozida (0.8865) | Carne, bovina, seca, cozida (0.0328) |
| 2 | Carne, bovina, fraldinha, com gordura, cozida (0.0426) | Carne, bovina, seca, crua (0.8313) | Carne, bovina, seca, crua (0.0315) |
| 3 | Carne, bovina, língua, cozida (0.0426) | Carne, bovina, acém, moído, cozido (0.8302) | Carne, bovina, fraldinha, com gordura, cozida (0.0313) |
| 4 | Carne, bovina, paleta, sem gordura, cozida (0.0426) | Carne, bovina, coxão mole, sem gordura, cozido (0.8252) | Carne, bovina, acém, moído, cozido (0.0308) |
| 5 | Carne, bovina, seca, crua (0.0395) | Carne, bovina, acém, sem gordura, cozido (0.8232) | Carne, bovina, acém, sem gordura, cozido (0.0299) |

Escolha da LLM: **Carne, bovina, fraldinha, com gordura, cozida** (`taco_361`). Medida: sem medida caseira correspondente na tabela do IBGE → sem gramas: o item fica fora do total (o sistema não estima).

**Totais (só da base):** 188 kcal · proteína 0.9 g · carboidrato 45.1 g · lipídios 0.4 g · fibra 2.3 g

### 3. Documentos recuperados

Consultas à base de documentos (uma por grupo do prato): `Grupo das raízes e tubérculos | Grupo das carnes e ovos | alimento in natura ou minimamente processado`

| # | Trecho | Documento e localização | Início do texto |
| --- | --- | --- | --- |
| 1 | `guia_074` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo das raízes e tubérculos, p. 71–72 | Este grupo inclui a mandioca, também conhecida como macaxeira ou aipim, batata ou batata-inglesa, batata-doce,… |
| 2 | `guia_082` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo das carnes e ovos, p. 81 | Este grupo inclui carnes de gado, porco, cabrito e cordeiro (as chamadas carnes vermelhas), carnes de aves e d… |
| 3 | `guia_023` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28 | Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moa… |
| 4 | `cab38_0105` | Cadernos de Atenção Básica nº 38 — Estratégias para o cuidado da pessoa com doença crônica: obesidade (2014), saudável — Grupo, p. 86 | 4.4.2 Diretriz 2 – Cereais, tubérculos e raízes Grupo dos alimentos ricos em amido, fonte de energia, que deve… |
| 5 | `crianca2_0041` | Guia Alimentar para Crianças Brasileiras Menores de 2 Anos — versão resumida (2021), Aditivos e adoçantes — Grupo das carnes, p. 28 | Carnes bovina, de suíno (porco), cabrito, cordeiro, búfalo, aves, coelho, pescados, frutos do mar, ovos de gal… |

### 4. Resposta fundamentada e evidência das fontes

> **1.** A macaxeira cozida é um ótimo escolha, pois é rica em carboidratos e fibras, contribuindo para sua energia diária.

- `guia_023` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28
  > Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moagem e fermentação são exemplos de processos mínimos que transformam alimentos in natura em minimamente processados. Note-se que, como em todo processamento mínimo, não há agregação de sal, açúcar, óleos, gorduras ou outras substâncias ao alimento. Alimentos in natura tendem a se deteriorar muito rapidamente e esta é a principal razão para que sejam minimamente processados antes de sua aquisição. Processos mínimos aumentam a duração dos alimentos in natura , preservando-os e tornando-os…
- `guia_074` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo das raízes e tubérculos, p. 71–72
  > Este grupo inclui a mandioca, também conhecida como macaxeira ou aipim, batata ou batata-inglesa, batata-doce, batata-baroa ou mandioquinha, cará e inhame. Raízes e tubérculos são alimentos muito versáteis, podendo ser feitos cozidos, assados, ensopados ou na forma de purês. São frequentemente consumidos pelos brasileiros no almoço e no jantar, junto com feijão e arroz, legumes e carnes. Em algumas regiões do Brasil, a mandioca e a batata-doce são consumidas no café da manhã como substitutos do pão. A mandioca, em particular, também é usada no preparo de doces caseiros como pudins e bolos. A m…

> **2.** A carne de sol pode ser substituída por opções de carnes mais magras, como frango ou peixe, que também são boas fontes de proteína.

- `guia_082` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo das carnes e ovos, p. 81
  > Este grupo inclui carnes de gado, porco, cabrito e cordeiro (as chamadas carnes vermelhas), carnes de aves e de pescados e ovos de galinha e de outras aves. Carnes de vários tipos e ovos são frequentemente consumidos no Brasil como acompanhamento do feijão com arroz ou de outros alimentos de origem vegetal, sendo muito valorizados em face do sabor que agregam à refeição. Possuem também em comum o fato de serem ricos em proteína e em vitaminas e minerais. Entretanto, diferenças quanto ao tipo gordura, relação com a saúde, preço e disponibilidade recomendam que carnes vermelhas, de aves, pescado…
- `crianca2_0041` — Guia Alimentar para Crianças Brasileiras Menores de 2 Anos — versão resumida (2021), Aditivos e adoçantes — Grupo das carnes, p. 28
  > Carnes bovina, de suíno (porco), cabrito, cordeiro, búfalo, aves, coelho, pescados, frutos do mar, ovos de galinha e de outras aves. Também inclui vísceras ou miúdos de animais (fígado bovino e de aves, estômago ou bucho, tripa, moela de frango) e outras partes internas de animais. Nutrientes principais Proteína, gordura, ferro, zinco e vitamina B12. O fígado contém muito ferro As carnes podem ser preparadas de diversas formas, mas não devem ser oferecidas cruas ou mal passadas. Se forem cozidas, refogadas ou ensopadas, são mais bem aceitas pela criança por ficarem mais úmidas e fáceis de cort…

## 3. "duas fatias de pão integral com requeijão"

Tempo total: 20.0 s · chamadas à LLM: 4 · tokens: 4303

### 1–2. Itens extraídos e alimentos recuperados

**pão** (2 fatia) — consulta à base: `pão`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Pão, trigo, francês (0.0827) | Pão, trigo, francês (0.7054) | Pão, trigo, francês (0.0328) |
| 2 | Pão, trigo, forma, integral (0.076) | Pão, trigo, forma, integral (0.7053) | Pão, trigo, forma, integral (0.0323) |
| 3 | Pão, de queijo, assado (0.0608) | Pão, de queijo, assado (0.6794) | Pão, de queijo, assado (0.0317) |
| 4 | Pão, de queijo, cru (0.0608) | Pão, de queijo, cru (0.6772) | Pão, de queijo, cru (0.0312) |
| 5 | Pão, aveia, forma (0.0608) | Carne, bovina, seca, cozida (0.6751) | Pão, de soja (0.0301) |

Escolha da LLM: **Pão, trigo, forma, integral** (`taco_52`). Medida: 2 × fatia = 2 × 25 g (IBGE POF 2008-2009, cód. 8001401, "NAO SE APLICA") → **50 g** × 253.2 kcal/100 g (TACO nº 52) = **127 kcal**.

**requeijão**  — consulta à base: `requeijão (Queijo, requeijão, cremoso)`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Queijo, requeijão, cremoso (0.0659) | Queijo, requeijão, cremoso (0.8774) | Queijo, requeijão, cremoso (0.0328) |
| 2 | Pão, de queijo, assado (0.0203) | Pão, de queijo, cru (0.7911) | Pão, de queijo, cru (0.032) |
| 3 | Pão, de queijo, cru (0.0203) | Queijo, ricota (0.7881) | Pão, de queijo, assado (0.0315) |
| 4 | Queijo, minas, frescal (0.0203) | Queijo, parmesão (0.7866) | Queijo, minas, frescal (0.0308) |
| 5 | Queijo, minas, meia cura (0.0203) | Pão, de queijo, assado (0.7857) | Queijo, parmesão (0.0306) |

Escolha da LLM: **Queijo, requeijão, cremoso** (`taco_468`). Medida: 1 × porcao = 1 × 45 g (IBGE POF 2008-2009, cód. 7902901, "NAO SE APLICA") → **45 g** × 256.6 kcal/100 g (TACO nº 468) = **115 kcal**.

**Totais (só da base):** 242 kcal · proteína 9.0 g · carboidrato 26.1 g · lipídios 12.4 g · fibra — g

### 3. Documentos recuperados

Consultas à base de documentos (uma por grupo do prato): `Grupo dos cereais | Grupo do leite e queijos | alimento ultraprocessado | alimento processado`

| # | Trecho | Documento e localização | Início do texto |
| --- | --- | --- | --- |
| 1 | `cab38_0105` | Cadernos de Atenção Básica nº 38 — Estratégias para o cuidado da pessoa com doença crônica: obesidade (2014), saudável — Grupo, p. 86 | 4.4.2 Diretriz 2 – Cereais, tubérculos e raízes Grupo dos alimentos ricos em amido, fonte de energia, que deve… |
| 2 | `guia_081` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo do leite e queijos, p. 79–80 | Este grupo inclui alimentos minimamente processados, como leite de vaca, coalhadas e iogurtes naturais; e alim… |
| 3 | `guia_036` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Evite alimentos ultraprocessados, p. 39–40 | Devido a seus ingredientes, alimentos ultraprocessados – como biscoitos recheados, salgadinhos “de pacote”, re… |
| 4 | `guia_033` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos processados, p. 36–37 | Limite o uso de alimentos processados, consumindo-os, em pequenas quantidades, como ingredientes de preparaçõe… |
| 5 | `guia_069` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos cereais, p. 68 | Este grupo abrange arroz, milho (incluindo grãos e farinha) e trigo (incluindo grãos, farinha, macarrão e pães… |

### 4. Resposta fundamentada e evidência das fontes

> **1.** O pão integral é um bom escolha, pois é um alimento minimamente processado que fornece energia e fibras. No entanto, o requeijão adicionado pode ser reduzido para menosar a ingestão de gorduras.

- `guia_081` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo do leite e queijos, p. 79–80
  > Este grupo inclui alimentos minimamente processados, como leite de vaca, coalhadas e iogurtes naturais; e alimentos processados, como queijos. No Brasil, o leite de vaca é consumido frequentemente na primeira refeição do dia, puro, com frutas ou com café. É também usado como ingrediente de cremes, tortas e bolos e outras preparações culinárias doces ou salgadas. O consumo de iogurtes naturais, alimentos resultantes da fermentação do leite, embora ainda reduzido, é crescente no País. Queijos são consumidos, sobretudo, como parte de preparações culinárias feitas com base em alimentos minimamente…
- `guia_036` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Evite alimentos ultraprocessados, p. 39–40
  > Devido a seus ingredientes, alimentos ultraprocessados – como biscoitos recheados, salgadinhos “de pacote”, refrigerantes e macarrão “instantâneo” – são nutricionalmente desbalanceados. Por conta de sua formulação e apresentação, tendem a ser consumidos em excesso e a substituir alimentos in natura ou minimamente processados. As formas de produção, distribuição, comercialização e consumo afetam de modo desfavorável a cultura, a vida social e o meio ambiente Alimentos ultraprocessados incluem biscoitos recheados e salgadinhos “de pacote”, refrigerantes e macarrão “instantâneo” A fabricação de a…

> **2.** Tente incluir mais alimentos in natura ou minimamente processados em suas refeições, como legumes e frutas, que são ricos em nutrientes essenciais.

- `guia_036` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Evite alimentos ultraprocessados, p. 39–40
  > Devido a seus ingredientes, alimentos ultraprocessados – como biscoitos recheados, salgadinhos “de pacote”, refrigerantes e macarrão “instantâneo” – são nutricionalmente desbalanceados. Por conta de sua formulação e apresentação, tendem a ser consumidos em excesso e a substituir alimentos in natura ou minimamente processados. As formas de produção, distribuição, comercialização e consumo afetam de modo desfavorável a cultura, a vida social e o meio ambiente Alimentos ultraprocessados incluem biscoitos recheados e salgadinhos “de pacote”, refrigerantes e macarrão “instantâneo” A fabricação de a…

## 4. "almocei arroz integral, lentilha e uma maçã de sobremesa"

Tempo total: 43.2 s · chamadas à LLM: 5 · tokens: 4761

### 1–2. Itens extraídos e alimentos recuperados

**arroz integral**  — consulta à base: `arroz integral (Arroz, integral, cozido)`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Arroz, integral, cozido (0.076) | Arroz, integral, cozido (0.8922) | Arroz, integral, cozido (0.0328) |
| 2 | Arroz, tipo 1, cozido (0.0507) | Arroz, integral, cru (0.8454) | Arroz, tipo 1, cozido (0.032) |
| 3 | Arroz, tipo 2, cozido (0.0456) | Arroz, tipo 1, cozido (0.8045) | Arroz, integral, cru (0.0318) |
| 4 | Arroz, integral, cru (0.0405) | Pão, trigo, forma, integral (0.7876) | Brócolis, cozido (0.0289) |
| 5 | Brócolis, cozido (0.0253) | Ovo, de galinha, inteiro, frito (0.7609) | Arroz, tipo 2, cozido (0.0287) |

Escolha da LLM: **Arroz, integral, cozido** (`taco_1`). Medida: 1 × porcao = 1 × 198 g (IBGE POF 2008-2009, cód. 6300201, "NAO SE APLICA") → **198 g** × 123.5 kcal/100 g (TACO nº 1) = **245 kcal**.

**lentilha**  — consulta à base: `lentilha (Lentilha, cozida)`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Lentilha, cozida (0.076) | Lentilha, cozida (0.8454) | Lentilha, cozida (0.0328) |
| 2 | Mandioca, cozida (0.038) | Lentilha, crua (0.7619) | Lentilha, crua (0.03) |
| 3 | Carne, bovina, fraldinha, com gordura, cozida (0.038) | Feijão, rajado, cozido (0.7418) | Carne, bovina, fraldinha, com gordura, cozida (0.0298) |
| 4 | Carne, bovina, língua, cozida (0.038) | Feijão, fradinho, cozido (0.7396) | Carne, bovina, seca, cozida (0.0296) |
| 5 | Carne, bovina, paleta, sem gordura, cozida (0.038) | Feijão, rosinha, cozido (0.7362) | Mandioca, cozida (0.0295) |

Escolha da LLM: **Lentilha, cozida** (`taco_577`). Medida: 1 × porcao = 1 × 48 g (IBGE POF 2008-2009, cód. 6302901, "NAO SE APLICA") → **48 g** × 92.6 kcal/100 g (TACO nº 577) = **44 kcal**.

**maçã** (1 unidade) — consulta à base: `maçã (Maçã, Fuji, com casca, crua)`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 | Maçã, Fuji, com casca, crua (0.0684) | Maçã, Fuji, com casca, crua (0.9173) | Maçã, Fuji, com casca, crua (0.0328) |
| 2 | Maçã, Argentina, com casca, crua (0.0494) | Maçã, Argentina, com casca, crua (0.7855) | Maçã, Argentina, com casca, crua (0.0323) |
| 3 | Banana, maçã, crua (0.0342) | Banana, maçã, crua (0.7649) | Banana, maçã, crua (0.0317) |
| 4 | Mandioca, crua (0.019) | Mandioca, farofa, temperada (0.7372) | Banana, figo, crua (0.0305) |
| 5 | Banana, da terra, crua (0.019) | Banana, figo, crua (0.736) | Mandioca, crua (0.0295) |

Escolha da LLM: **Maçã, Fuji, com casca, crua** (`taco_222`). Medida: 1 × unidade = 1 × 150 g (IBGE POF 2008-2009, cód. 6803001, "NAO SE APLICA") → **150 g** × 55.5 kcal/100 g (TACO nº 222) = **83 kcal**.

**Totais (só da base):** 372 kcal · proteína 8.6 g · carboidrato 81.7 g · lipídios 2.2 g · fibra 11.2 g

### 3. Documentos recuperados

Consultas à base de documentos (uma por grupo do prato): `Grupo dos cereais | Grupo dos feijões | Grupo das frutas | alimento in natura ou minimamente processado`

| # | Trecho | Documento e localização | Início do texto |
| --- | --- | --- | --- |
| 1 | `cab38_0105` | Cadernos de Atenção Básica nº 38 — Estratégias para o cuidado da pessoa com doença crônica: obesidade (2014), saudável — Grupo, p. 86 | 4.4.2 Diretriz 2 – Cereais, tubérculos e raízes Grupo dos alimentos ricos em amido, fonte de energia, que deve… |
| 2 | `guia_067` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos feijões, p. 66–67 | Este grupo inclui vários tipos de feijão e outros alimentos do grupo das leguminosas, como ervilhas, lentilhas… |
| 3 | `guia_078` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo das frutas, p. 76–77 | O Brasil possui enorme variedade de frutas: abacate, abacaxi, abiu, açaí, acerola, ameixa, amora, araçá, arati… |
| 4 | `guia_023` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28 | Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moa… |
| 5 | `guia_069` | Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos cereais, p. 68 | Este grupo abrange arroz, milho (incluindo grãos e farinha) e trigo (incluindo grãos, farinha, macarrão e pães… |

### 4. Resposta fundamentada e evidência das fontes

> **1.** Seu almoço com arroz integral, lentilha e maçã está muito bem equilibrado! Esses alimentos são excelentes fontes de nutrientes e ajudam a manter uma alimentação saudável.

- `guia_067` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 3. Dos alimentos à refeição — Grupo dos feijões, p. 66–67
  > Este grupo inclui vários tipos de feijão e outros alimentos do grupo das leguminosas, como ervilhas, lentilhas e grão-de-bico. Há muitas variedades de feijão no Brasil: preto, branco, mulatinho, carioca, fradinho, feijão-fava, feijão-de-corda, entre muitos outros. Entre os alimentos que fazem parte do grupo das leguminosas e compartilham propriedades nutricionais e usos culinários com o feijão, os mais consumidos são as ervilhas, as lentilhas e o grão-de-bico. A alternância entre diferentes tipos de feijão e de outras leguminosas amplifica o aporte de nutrientes e, mais importante, traz novos …
- `guia_023` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28
  > Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moagem e fermentação são exemplos de processos mínimos que transformam alimentos in natura em minimamente processados. Note-se que, como em todo processamento mínimo, não há agregação de sal, açúcar, óleos, gorduras ou outras substâncias ao alimento. Alimentos in natura tendem a se deteriorar muito rapidamente e esta é a principal razão para que sejam minimamente processados antes de sua aquisição. Processos mínimos aumentam a duração dos alimentos in natura , preservando-os e tornando-os…

> **2.** Continue escolhendo alimentos in natura ou minimamente processados, como o arroz integral e as lentilhas, que são ricos em fibras e nutrientes essenciais.

- `guia_023` — Guia Alimentar para a População Brasileira, 2ª edição (2014), Capítulo 2. A escolha dos alimentos — Alimentos in natura ou minimamente processados, p. 28
  > Limpeza, remoção de partes não comestíveis, secagem, embalagem, pasteurização, resfriamento, congelamento, moagem e fermentação são exemplos de processos mínimos que transformam alimentos in natura em minimamente processados. Note-se que, como em todo processamento mínimo, não há agregação de sal, açúcar, óleos, gorduras ou outras substâncias ao alimento. Alimentos in natura tendem a se deteriorar muito rapidamente e esta é a principal razão para que sejam minimamente processados antes de sua aquisição. Processos mínimos aumentam a duração dos alimentos in natura , preservando-os e tornando-os…

## 5. "uma fatia de pizza de calabresa"

Tempo total: 5.8 s · chamadas à LLM: 2 · tokens: 1098

### 1–2. Itens extraídos e alimentos recuperados

**pizza** (1 fatia) — consulta à base: `pizza`

| # | Só texto (ts_rank) | Só vetorial (cosseno) | Fusão RRF (o que a LLM vê) |
| --- | --- | --- | --- |
| 1 |  | Abobrinha, italiana, cozida (0.6577) | Abobrinha, italiana, cozida (0.0164) |
| 2 |  | Abobrinha, italiana, refogada (0.6473) | Abobrinha, italiana, refogada (0.0161) |
| 3 |  | Abobrinha, italiana, crua (0.6405) | Abobrinha, italiana, crua (0.0159) |
| 4 |  | Pão, trigo, forma, integral (0.6368) | Pão, trigo, forma, integral (0.0156) |
| 5 |  | Feijão, carioca, cozido (0.6348) | Feijão, carioca, cozido (0.0154) |

Escolha da LLM: **nenhum candidato** — o alimento não está na base e fica como "não encontrado" (nenhum número inventado).

**Totais (só da base):** — kcal · proteína — g · carboidrato — g · lipídios — g · fibra — g

### 4. Resposta fundamentada e evidência das fontes

Sem orientação (sem_grupos).

