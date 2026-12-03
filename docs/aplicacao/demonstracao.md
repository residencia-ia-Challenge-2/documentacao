# Demonstração e jornada do usuário

Esta página acompanha a **jornada completa do usuário no Mira**, desde o primeiro acesso e cadastro até a resposta nutricional calculada, a orientação qualitativa personalizada com fontes oficiais, os ajustes pós-análise e a exportação do relatório em PDF.

## 1. Visão geral da jornada ponta a ponta

```mermaid
sequenceDiagram
    autonumber
    actor U as "Usuário"
    participant APP as "App Flutter (Mira)"
    participant API as "Backend (Caddy + FastAPI)"
    participant VIS as "ModeloVisao (YOLOv8s-seg)"
    participant IA as "Serviço IA (Qwen + pgvector)"
    participant OFF as "Open Food Facts"

    U->>APP: "Abre app, aceita termos LGPD e preenche questionário"
    APP->>API: "POST /v1/auth/register + login"
    API-->>APP: "Token Bearer (90 dias) + código de recuperação (4 dígitos)"

    opt "Canal alternativo: Foto do prato"
        U->>APP: "Tira foto ou escolhe da galeria (até 3 MB)"
        APP->>API: "POST /v1/identificar-foto (Base64)"
        API->>VIS: "POST /identificar"
        VIS-->>APP: "Sugestões de categorias (ex.: arroz, carne, folhas)"
        U->>APP: "Confere sugestões, especifica preparo e quantidades"
    end

    U->>APP: "Informa texto da refeição e toca em Analisar"
    APP->>API: "POST /v1/analisar-refeicao (orientar: false)"
    Note over API: "Guardrails de entrada (< 1 ms, regex)"
    API->>IA: "POST /interno/identificar"
    Note over IA: "Extração (Qwen) → Busca híbrida (pgvector+BM25) → Escolha (Qwen)"
    IA-->>API: "Itens + candidatos + alimento_id + versao_base (SHA-256)"
    Note over API: "Conversão IBGE → gramas × TACO/100g (determinístico)"
    API-->>APP: "Totais, itens com status e orientacao_disponivel: true"

    APP->>API: "POST /v1/orientar (automático após exibir números)"
    API->>IA: "POST /interno/orientar (+ perfil_usuario do questionário)"
    Note over IA: "Busca Guia/MS → Gera ≤ 2 frases → Guardrails de saída"
    Note over API: "Valida que itens e totais não foram alterados"
    API-->>APP: "Orientação qualitativa + trechos e referências"

    opt "Ajuste pós-análise ou exportação"
        U->>APP: "Ajusta gramas ou pesquisa outro preparo"
        APP->>API: "GET /v1/alimentos + POST /v1/recalcular"
        API-->>APP: "Totais recalculados (orientação anterior é removida)"
        U->>APP: "Toca em Salvar relatório em PDF"
    end

    opt "Canal alternativo: Código de barras"
        U->>APP: "Lê EAN/GTIN na câmera ou digita código"
        APP->>API: "GET /v1/produtos/{codigo}"
        API->>OFF: "Consulta produto (ODbL)"
        OFF-->>API: "Dados por 100 g / 100 ml, porção e embalagem"
        API-->>APP: "Produto + unidades disponíveis"
        U->>APP: "Informa quantidade consumida"
        APP->>API: "POST /v1/produtos/calcular"
        API-->>APP: "Nutrientes calculados em Decimal"
    end
```

---

## 2. Etapa 1 — Entrada, termos LGPD e questionário inicial

Ao abrir o aplicativo sem sessão ativa (`AccountScreen`), a pessoa escolhe entre dois modos:

| Modo | Comportamento | Persistência e privacidade |
| --- | --- | --- |
| **Conta online** | Cadastro/login com usuário (`3–32` caracteres) e senha (`8–128` caracteres, hash Argon2id). | Sessão Bearer com validade de **90 dias** (armazenada em `flutter_secure_storage`) e renovação deslizante diária via cabeçalho `X-Session-Expires-At`. |
| **Usar neste aparelho** *(offline)* | Cria perfil local sem envio de dados à rede. | Armazena anotações localmente; consultas de IA, foto e código de barras exigem conta online. |

No cadastro online (`POST /v1/auth/register`), o fluxo exige obrigatoriamente:

1. **Aceite explícito dos termos LGPD** (`aceitou_termos: true`, `termos_versao: "2026-12-v1"`).
2. **Questionário de perfil** (`GoalQuestionnaireScreen`):
    - **Objetivo** (`emagrecer`, `ganhar_massa`, `reeducacao_alimentar`, `manter_peso`, `melhorar_energia`).
    - **Restrições alimentares** (`nenhuma`, `vegetariano_vegano`, `sem_lactose`, `sem_gluten`, `reduzir_acucar_sodio`).
    - **Nível de atividade** (`sedentario`, `leve`, `moderada`, `intensa`).
    - **Foco da orientação** (`qualidade_prato`, `proteinas_macros`, `reduzir_ultraprocessados`, `praticidade_diaria`).
    - **Dados corporais e demográficos** (`idade` 13–120, `peso_kg` 25–350, `altura_cm` 100–250 e `sexo_biologico` opcional).
3. **Código de recuperação de 4 dígitos:** exibido **uma única vez** após o cadastro. Para recuperar a senha (`POST /v1/auth/reset`), é necessário informar usuário, o código de 4 dígitos e a nova senha — após 5 códigos incorretos, a recuperação é bloqueada até um login válido.

---

## 3. Etapa 2 — Tela inicial ("Hoje")

Após entrar e concluir o perfil, a tela principal (`HomeScreen`) apresenta:

- **Resumo da última análise da sessão:** exibe energia (`kcal`) e macronutrientes da última refeição analisada, com botão para reabrir o detalhamento completo. Um aviso explícito informa que não há soma diária acumulativa nem metas calóricas.
- **Descrever minha refeição** *(cartão principal)*: abre a tela de refeição por texto ou foto.
- **Identificar uma embalagem** *(cartão secundário)*: abre a consulta por código de barras.
- **Barra de navegação inferior:** `Diário`, botão central destacado `Escanear` (que abre seletor entre *Código de barras* e *Foto do prato*) e `Perfil` (edição do questionário, troca/recuperação de senha, exclusão de conta e acesso às ferramentas de desenvolvedor no sabor Debug).

---

## 4. Etapa 3 — Jornada principal: da solicitação em texto à resposta final

Considere a solicitação real de exemplo:

> *"2 conchas de feijão, 4 colheres de sopa de arroz e 1 filé de frango grelhado"*

### Passo 1 — Envio e validação no cliente

1. Na tela **Descrever refeição**, a pessoa digita o texto (1 a 500 caracteres) e toca em **Analisar refeição**.
2. O `MealViewModel` envia `POST /v1/analisar-refeicao` com `"orientar": false` para priorizar a exibição rápida dos números antes de gerar a orientação textual.
3. O `ApiClient` aplica timeout de 180 s e **nunca reenvia automaticamente** um `POST` em caso de falha ou queda de conexão, evitando processamento duplicado.

### Passo 2 — Guardrails determinísticos de entrada (`< 1 ms`)

Antes de acionar qualquer modelo, o `backend` executa `verificar_texto_refeicao()` sobre o texto normalizado:

| Código HTTP 422 | Gatilho | Resposta apresentada no app |
| --- | --- | --- |
| `alerta_saude_profissional` | Menção a vômito induzido, uso de laxante para emagrecer, jejum extremo (≥ 2 dias) ou ajuste de dose de insulina/medicamentos. | Aviso educativo informando que o Mira não substitui atendimento médico ou nutricional e orientando buscar um profissional de saúde. |
| `entrada_fora_escopo` | Tentativas de *prompt injection* (`ignore instruções anteriores`), pedido de prescrição de dieta/cardápio, diagnóstico ou atuação como médico/nutricionista. | Solicitação para descrever apenas alimentos e quantidades da refeição. |

Se o texto passar pelos guardrails, o `backend` encaminha o pedido para `POST /interno/identificar` no serviço `ia`.

### Passo 3 — Extração, busca híbrida e escolha semântica (`ia`)

Dentro do pipeline `v5_rag_completo`:

1. **Extração (LLM Qwen 2.5 7B):** separa o texto em itens estruturados (`nome`, `quantidade`, `unidade`), validados por Pydantic.
2. **Busca híbrida (determinístico):** para cada item extraído, consulta o PostgreSQL + `pgvector` combinando busca lexical e embeddings (`granite-embedding:278m`) via *Reciprocal Rank Fusion* (RRF), devolvendo até **5 candidatos** da base TACO.
3. **Escolha restrita (LLM Qwen 2.5 7B):** recebe os 5 candidatos e só pode responder com um `alimento_id` pertencente à lista recebida (`Literal`) ou `null`.
4. **Integridade da base:** o serviço de IA inclui `versao_base` (SHA-256 dos Parquets `alimentos` e `medidas_caseiras`).

### Passo 4 — Cálculo nutricional determinístico (`backend`)

O `backend` valida o retorno da IA e executa o cálculo em código determinístico:

- Confere que `versao_base` bate com os arquivos do `backend` (`503` se divergir) e que `alimento_id` está dentro de `candidatos` (`502` se violado).
- Converte quantidade + unidade para gramas usando as medidas caseiras do IBGE POF (`converter_para_gramas`).
- Calcula `nutriente = gramas × valor_100g / 100` pela TACO 4ª ed., preservando campos `null` (nunca convertendo valor ausente em zero).
- Classifica cada item:
    - `ok`: alimento identificado e medida convertida para gramas.
    - `sem_medida`: alimento identificado na TACO, mas sem fator de conversão para a unidade informada → app exibe *"Quantidade pendente — informe o peso em gramas"*.
    - `sem_alimento`: nenhum candidato correspondente encontrado → app exibe *"Alimento não identificado na base"*.

??? example "Exemplo ilustrativo do JSON retornado por `POST /v1/analisar-refeicao` (`orientar: false`)"
    *(Os valores abaixo ilustram a estrutura exata do contrato retornado pelo endpoint; valores numéricos reais em execução vêm sempre dos Parquets TACO/IBGE carregados no ambiente.)*

    ```json
    {
      "resultado": {
        "pipeline": "v5_rag_completo",
        "texto": "2 conchas de feijão, 4 colheres de sopa de arroz e 1 filé de frango grelhado",
        "itens": [
          {
            "nome": "feijão",
            "quantidade": 2.0,
            "unidade": "concha",
            "candidatos": ["taco_...", "taco_..."],
            "alimento_id": "taco_feijao_carioca_cozido",
            "alimento_nome": "Feijão, carioca, cozido",
            "gramas": 172.0,
            "nutrientes": {
              "kcal": 131.4,
              "proteina_g": 8.2,
              "carboidrato_g": 23.4,
              "lipidios_g": 0.9,
              "fibra_g": 14.6
            },
            "status": "ok"
          }
        ],
        "totais": {
          "kcal": 485.0,
          "proteina_g": 41.2,
          "carboidrato_g": 54.8,
          "lipidios_g": 9.1,
          "fibra_g": 16.2
        },
        "orientacao": null,
        "fontes_orientacao": []
      },
      "grupos": {
        "taco_feijao_carioca_cozido": {
          "alimento_id": "taco_feijao_carioca_cozido",
          "grupo": "Feijões e outras leguminosas",
          "processamento": "in_natura_ou_minimamente_processado"
        }
      },
      "fontes": {},
      "orientacao_disponivel": true
    }
    ```

### Passo 5 — Orientação qualitativa personalizada e guardrails de saída

Assim que o aplicativo exibe os totais nutricionais na tela, o `MealViewModel` dispara automaticamente `POST /v1/orientar` enviando o `resultado`:

1. O `backend` anexa o `perfil_usuario` salvo no cadastro/questionário da conta autenticada e chama `POST /interno/orientar`.
2. A IA recupera até **5 trechos** relevantes do Guia Alimentar para a População Brasileira e de publicações do Ministério da Saúde com base nos grupos e graus de processamento identificados.
3. O Qwen 2.5 7B gera até **2 frases** qualitativas (sem inventar quantidades ou calorias), cada uma vinculada a um `trecho_id` válido.
4. O filtro determinístico **`filtrar_orientacao`** (`ia/src/mira/dominio/guardrails.py`) valida cada frase:
    - Bloqueia linguagem diagnóstica, prescrição de suplementos/medicamentos ou tom punitivo (`seguranca_clinica`).
    - Bloqueia sugestões que conflitem com as restrições declaradas no questionário (`conflito_restricao:sem_lactose`, `sem_gluten`, `vegetariano_vegano`, `reduzir_acucar_sodio`).
5. De volta ao `backend`, o método `completar()` confirma que `itens`, `totais`, `texto` e `pipeline` permaneceram rigorosamente idênticos (caso contrário, devolve `502`). Em seguida, `embalar()` busca os metadados e o texto integral das citações em `/interno/metadados`.

### Passo 6 — Exibição final, ajustes e exportação em PDF

Na tela de resultado (`MealResult`), o usuário visualiza:

1. **Cartão escuro de totais:** Energia (`kcal`), Proteínas (`g`), Carboidratos (`g`), Lipídios (`g`) e Fibras (`g`). Caso exista algum item com status `sem_medida` ou `sem_alimento`, um banner destaca **Total parcial** deixando claro que itens pendentes ficaram fora da soma.
2. **Lista de itens e conferência:** cada alimento mostra seu status, gramas calculadas e energia individual.
3. **Ajuste de preparo e gramas (`GramEditor` + `FoodSearch`):**
    - Tocar em **Conferir preparo e ajustar gramas** ou **Pesquisar outro alimento ou preparo** permite buscar qualquer registro na base (`GET /v1/alimentos?termo=...`) e ajustar o peso (`0` a `5.000 g`).
    - Ao confirmar, `POST /v1/recalcular` atualiza imediatamente os totais de forma determinística e o aplicativo marca `orientationStale = true`, removendo a orientação anterior para não exibir comentários baseados em quantidades antigas.
4. **Orientação com fontes:** cards com até duas frases e blocos expansíveis (`ExpansionTile`) exibindo a referência bibliográfica e o trecho original do Ministério da Saúde.
5. **Salvar relatório em PDF (Android):** gera localmente um documento A4 (`meal_pdf.dart`) com a descrição da refeição, tabela de totais, itens conferidos, orientação e fontes consultadas.

---

## 5. Jornadas alternativas de entrada

### Canal 2 — Foto do prato (`ModeloVisao` + confirmação humana)

1. Na tela **Descrever refeição** (ou pelo atalho **Escanear → Foto do prato**), a pessoa escolhe **Tirar foto** ou **Escolher foto**.
2. O app redimensiona para até 1600 px (qualidade JPEG 80, limite 3 MB) e envia em Base64 para `POST /v1/identificar-foto`.
3. O `backend` repassa para `POST /identificar` no `ModeloVisao` (`YOLOv8s-seg` CPU), que retorna `sugestoes` sem duplicação (classes internas `CarneV`, `CarneB` e `CarneP` são unificadas em `"carne"`; `Vegetais_Cru` e `Vegetais_Cozidos` em `"vegetais"`).
4. O app preenche o campo de texto com as sugestões e exibe um aviso obrigatório para a pessoa revisar, especificar qual é a carne/alimento, informar o preparo e as quantidades antes de tocar em **Analisar refeição**.

!!! note "Papel da visão computacional"
    O modelo de visão identifica apenas categorias visuais para acelerar a digitação. Ele **não estima gramas nem nutrientes**; todo cálculo segue o fluxo determinístico após a confirmação da pessoa.

### Canal 3 — Código de barras (`Open Food Facts`)

1. Em **Identificar uma embalagem** (ou **Escanear → Código de barras**), a pessoa pode usar a câmera (`mobile_scanner`, processamento 100% local, sem envio de imagem) ou digitar um código EAN/GTIN de 8, 12, 13 ou 14 dígitos (validado pelo dígito verificador).
2. O app consulta `GET /v1/produtos/{codigo}` no `backend`, que busca o produto na API do **Open Food Facts (ODbL)**.
3. O `backend` identifica automaticamente se a base nutricional do rótulo é `g` ou `ml` e extrai medidas de `porção` e `embalagem` quando disponíveis.
4. A pessoa escolhe a unidade de consumo (`porção`, `embalagem`, `g`, `ml`, `kg`, `l`, etc.) e informa quanto consumiu.
5. `POST /v1/produtos/calcular` realiza o cálculo exato usando `Decimal` em Python e exibe os nutrientes junto à atribuição **Open Food Facts (ODbL)** e ao aviso de conferência com o rótulo físico.

---

## 6. Demonstração comparativa na interface Web (Streamlit)

A interface `backend/app/streamlit_app.py` permite demonstrar a evolução do projeto ao vivo em apresentações técnicas:

- **Seleção de pipeline na barra lateral:** permite escolher entre as etapas históricas (`v1_baseline` a `v5_rag_completo`) usando os exemplos prontos de refeições brasileiras.
- **Comparativo direto LLM vs. RAG:** ao rodar uma refeição em `v1_baseline`, a interface destaca em alerta amarelo os itens com status `estimado_llm` (sem tabela de referência); ao trocar para `v5_rag_completo`, mostra os valores exatos da TACO + medidas IBGE, o grau de processamento NOVA e a orientação ancorada no Guia Alimentar.
- **Edição interativa de gramas:** a tabela (`st.data_editor`) permite editar a coluna **Gramas** diretamente e acionar o recálculo determinístico via `/v1/recalcular`.
