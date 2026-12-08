# Mira — o que falta para finalizar (com um prompt por repositório)

Levantamento de 8/12/2026, feito a partir do código atual de cada repositório:

| Repositório | Commit lido |
| --- | --- |
| app-celular | `827d38b` (v1.2.0) |
| backend | `8ae9f81` |
| ia | `b132b56` |
| data | `3eebd5c` |
| ModeloVisao | `c49f064` |

Referência de produto: olhonoprato.app. O fluxo deles é registrar (foto ou texto), conferir em segundos e corrigir em dois toques, com um diário do dia no centro. O diferencial do Mira: números rastreáveis (TACO/IBGE) e orientação com a fonte do Guia Alimentar.

---

## 1. Decisões antes de começar (da equipe)

Os prompts abaixo já trazem a opção recomendada. Se a equipe decidir diferente, troque o trecho marcado com **[DECISÃO]**.

| # | Decisão | Recomendação | Afeta |
| --- | --- | --- | --- |
| D1 | **Porção padrão na foto.** Cada categoria da visão vira um alimento e uma medida caseira IBGE, editáveis e marcados como "porção estimada". | Sim. Categorias sem um padrão seguro (ex.: `carne`) continuam pedindo que a pessoa diga o que é. | data, backend, app, ia (ADR) |
| D2 | **Diário.** | Fica só no aparelho, como na v1.2.0 (LGPD). | app |
| D3 | **Metas.** | (a) Só a soma do dia. A meta calculada (b) exige ADR e cuidado com os guardrails de transtorno alimentar. | app |
| D5 | **Água, peso, sequência de dias e lembretes.** | **Decidido em 8/12: entram na entrega.** Tudo fica só no aparelho, sem metas numéricas inventadas pelo app (a meta de água é a pessoa quem define). | app |
| D4 | **Modelo de LLM do produto.** | Manter `qwen2.5:7b` e só aquecer o modelo. Trocar por um modelo menor exige ADR e nova medição (regra 6). | ia |

## 2. O que falta, por prioridade

| Prioridade | Item | Repositório | Depende de |
| --- | --- | --- | --- |
| P0 | Montar a base completa (com o Guia) e confirmar a orientação com fontes | backend, data (máquina da equipe) | — |
| P0 | Manter o modelo carregado e aquecê-lo ao subir (o modelo frio levou 216,7 s, acima dos 180 s do app) | ia, backend | — |
| P0 | Início com o **resumo do dia** (hoje mostra só a última refeição) | app-celular | — |
| P0 | Diário: **excluir uma refeição** e **reabrir para ajustar gramas** | app-celular | — |
| P0 | Gerar o APK de release apontando para o backend em HTTPS e testar num celular | app-celular, backend | publicação |
| P1 | **Foto em um toque** com porção padrão | data → backend → app-celular | D1 |
| P1 | Progresso visível durante a análise | app-celular | — |
| P1 | **Água**: registro do dia em copos ou ml | app-celular | D5 |
| P1 | **Peso**: registros com data e evolução | app-celular | D5 |
| P1 | **Sequência de dias** com registro | app-celular | D5 |
| P1 | **Lembretes** locais (refeições e água) | app-celular | D5 |
| P1 | Imagem inválida devolve 422, e não erro 500 (falta `pi-heif`) | ModeloVisao | — |
| P1 | "arroz" sem tipo vira arroz integral; definir o padrão | data, ia (avaliação) | — |
| P2 | Metas calculadas | app-celular, ia (ADR) | D3 = (b) |
| P2 | Atualizar o roteiro, as evidências e o relatório final | documentacao | tudo acima |

**Ordem sugerida:**
1. **Em paralelo:** ModeloVisao, ia (aquecimento) e app (P0).
2. **Depois:** data (curadoria da foto), backend (contrato da foto) e app (foto em um toque).
3. **Na máquina da equipe:** base completa, smoke e evidências.
4. **Por último:** documentacao.

**Fora da entrega**, como combinado: grupos com amigos, integração com apps de saúde e assinatura. Água, peso, sequência de dias e lembretes **entram** (D5).

---

## 2a. Roadmap por fases

Cada prompt da seção 3 está dividido em tarefas numeradas. Em cada fase, entregue à sessão (ou à pessoa) **só as tarefas daquela fase**, por exemplo: "Do prompt abaixo, faça apenas as tarefas 1 e 2".

**Caminho crítico:** curadoria (data) → contrato da foto (backend) → foto em um toque (app) → APK → rodada final → documentação.

O `app-celular` é a trilha mais longa. Se houver duas pessoas nela, divida-as:
- **App-A:** Início, Diário, progresso e foto;
- **App-B:** água, peso, sequência e lembretes.

Assim cada uma mexe em arquivos diferentes.

### Fase 0 — Decisões (antes de tudo)
| Repositório | O que fazer |
| --- | --- |
| Equipe | Confirmar D1 (porção padrão), D3 (metas) e D4 (modelo). D2 e D5 já estão decididas. |

**Para avançar:** decisões anotadas na seção 1.

### Fase 1 — Trilhas independentes (em paralelo)
| Repositório | Tarefas | Observação |
| --- | --- | --- |
| ModeloVisao | 3.5 completo (pi-heif → 422) | Pequeno, pode fechar no primeiro dia |
| ia | 3.3, tarefa 1 (keep_alive + aquecimento) | Libera a tarefa 2 do backend |
| data | 3.4, tarefa 4 (ETL completo com o Guia, na máquina da equipe) e tarefa 1 (curadoria `porcoes_foto.csv`, com aprovação da equipe) | A curadoria é o início do caminho crítico |
| app-celular (App-A) | 3.1, tarefas 1, 2 e 3 (Início, Diário editável, progresso) | Não dependem do backend |
| app-celular (App-B) | 3.1, tarefa 6 (água, peso, sequência, lembretes) | Só no aparelho, sem dependências |

**Para avançar:**
- base completa publicada, com o índice do Guia preenchido;
- `porcoes_foto.csv` aprovado;
- testes verdes em cada repositório.

### Fase 2 — Contratos que dependem da Fase 1
| Repositório | Tarefas | Depende de |
| --- | --- | --- |
| data | 3.4, tarefas 2 e 3 (publicar `porcoes_foto` no Gold; sinônimo de "arroz") | curadoria aprovada |
| ia | 3.3, tarefas 2 e 3 (ADR da porção; "arroz" na avaliação), com a base nova sincronizada | data, tarefa 2 |
| backend | 3.2, tarefas 1 e 2 (`rascunho` na foto; aquecimento no `demo.sh`) | data, tarefa 2; ia, tarefa 1 |
| app-celular (App-B) | Continua a tarefa 6, se ainda não terminou | — |

**Para avançar:**
- `/v1/identificar-foto` devolve `rascunho`, `itens_estimados` e `pendentes`, e o contrato antigo continua válido;
- `demo.sh subir` só diz "pronto" com o modelo aquecido.

### Fase 3 — Integração no app e publicação
| Repositório | Tarefas | Depende de |
| --- | --- | --- |
| app-celular (App-A) | 3.1, tarefa 4 (foto em um toque) e tarefa 5 (metas, conforme D3) | backend, tarefa 1 |
| backend | 3.2, tarefa 3 (HTTPS estável para o APK) | — |
| app-celular | 3.1, tarefa 7 (APK de release e teste no celular) | backend, tarefa 3; tarefas 1 a 6 do app |

**Para avançar:** APK instalado num celular, fazendo a jornada completa contra o backend em HTTPS.

### Fase 4 — Rodada final na máquina da equipe
| Repositório | Tarefas |
| --- | --- |
| backend | 3.2, tarefa 4 (smoke sem `--sem-orientacao`; guardar a saída e os `request_id`) |
| Equipe | Ensaio da apresentação no celular, seguindo o checklist da seção 4; medir latências reais |

**Para avançar:**
- orientação citando o Guia;
- primeira análise abaixo de 180 s;
- checklist da seção 4 completo.

### Fase 5 — Registro e fechamento
| Repositório | Tarefas |
| --- | --- |
| ia | 3.3, tarefa 5 (`DESENVOLVIMENTO.md`, ADRs, questões em aberto, suíte completa) |
| documentacao | 3.6 completo (roteiro, evidências finais, situação das metas, `mkdocs build --strict`) |

### Opcional, depois da entrega
| Repositório | Tarefa |
| --- | --- |
| ia | 3.3, tarefa 4 (medir um modelo menor, D4) |
| app-celular + ia | Metas calculadas, se D3 = (b) |
| ModeloVisao | Plano para subir o mAP50 em direção ao RNF03 |

---

## 3. Prompts por repositório

Cada prompt pode ser colado numa sessão nova do Claude Code aberta no repositório correspondente, ou entregue a quem vai desenvolver.

### 3.1 `app-celular`

```text
Contexto: Mira (Grupo 13, Residência em IA). O app Flutter deste repositório é a
interface entregue na apresentação final. A referência de experiência é o
olhonoprato.app: registrar (foto ou texto), conferir em segundos, corrigir em
dois toques e acompanhar o diário do dia. O diferencial do Mira é que os números
vêm da base (TACO/IBGE), não estimados pela IA, e a orientação cita o Guia Alimentar.

Estado atual (v1.2.0): análise por texto, foto (só devolve categorias), código de
barras, ajuste de gramas logo após a análise, orientação com fontes, diário salvo
no aparelho (lib/features/history/history.dart, MealHistory em
flutter_secure_storage) com resumo de dia/semana/30 dias e PDF.

Tarefas, nesta ordem (um commit por tarefa, com testes):

APP-1. Início = resumo do dia. Em lib/features/home/home_screen.dart, troque o cartão
   "Última refeição" pelo total de HOJE (kcal, carboidratos, proteínas, gorduras,
   fibra), reaproveitando HistorySummary(HistoryPeriod.day, ...). Liste as
   refeições de hoje (hora + texto curto) e toque para abrir. Mantenha a regra de
   "parcial"/"Indisponível": nunca some um valor ausente como zero. Sem refeições:
   convite para registrar a primeira.

APP-2. Diário editável.
   a) Adicione MealHistory.remove(id) e "Excluir refeição" no detalhe
      (_HistoryDetail), com confirmação. Mantenha "apagar histórico" para LGPD.
   b) "Ajustar gramas" no detalhe: reabra a refeição no mesmo fluxo de correção da
      tela de resultado (POST /v1/recalcular) e salve com o mesmo id
      (history.save(value, id: ...)), sem criar registro novo.

APP-3. Progresso durante a análise. Enquanto POST /v1/analisar-refeicao responde,
   mostre etapas legíveis ("Identificando alimentos…", "Calculando nutrientes…")
   e, depois de 20 s, um aviso de que a primeira análise pode demorar. Não mude o
   timeout de 180 s nem invente etapas que o backend não informa: é só texto de espera.

APP-4. [DECISÃO D1, depende de BE-1] Foto em um toque. Quando a resposta de
   POST /v1/identificar-foto trouxer o campo novo `rascunho` (texto com alimento e
   medida caseira, ex.: "1 escumadeira de arroz branco cozido") e `itens_estimados`
   (categorias com porção padrão), preencha o campo de descrição com o rascunho,
   mostre o selo "Porção estimada — ajuste se precisar" e deixe "Analisar" em
   destaque. Categorias sem padrão (ex.: carne) continuam pedindo qual é, o preparo
   e a quantidade. Se o campo não vier (backend antigo), mantenha o fluxo atual.
   Na tela de resultado, mantenha o selo nos itens que vieram da porção padrão até
   a pessoa ajustar.

APP-5. [DECISÃO D3] Metas: opção (a). Nada além da soma do dia. Se a equipe escolher
   (b), pare e peça o ADR com a fórmula e os textos aprovados antes de codificar.

APP-6. [DECISÃO D5] Água, peso, sequência e lembretes (tudo só no aparelho, no
   mesmo armazenamento seguro do diário, e apagado junto com ele no
   "apagar histórico"/exclusão de conta):
   a) Água: botões "+1 copo" (250 ml, editável) e "-1"; total do dia no Início e
      no Diário. Meta de água só se a pessoa definir; o app não sugere número.
   b) Peso: registrar peso com data; lista e gráfico simples da evolução no
      Perfil. O primeiro ponto pode vir do pesoKg do questionário. Ao registrar,
      ofereça atualizar o peso do perfil pelo fluxo já existente. Sem IMC, sem
      classificação e sem frases de cobrança (guardrails de transtorno
      alimentar e linguagem não punitiva).
   c) Sequência: dias seguidos com ao menos uma refeição registrada, no Início.
      Texto neutro: perder a sequência não gera mensagem negativa.
   d) Lembretes: notificações locais configuráveis (horários das refeições e
      lembrete de água), desligadas por padrão, pedindo a permissão de
      notificação só quando a pessoa ativar. Exige dependência nova
      (ex.: flutter_local_notifications + timezone): justifique no README e
      configure Android (POST_NOTIFICATIONS, Android 13+) e iOS. O texto do
      lembrete não leva dados da refeição nem do peso.
   e) Atualize a tela de privacidade (privacy_screen.dart / terms_content.dart)
      para citar água, peso e lembretes como dados guardados só no aparelho.

APP-7. Release (depende de BE-3 e de APP-1 a APP-6): gere o APK com
   flutter build apk --release --dart-define=API_BASE_URL=https://<backend publicado>
   (o release só aceita HTTPS) e teste num celular: login, texto, foto, código de
   barras, diário, água, peso, sequência, lembretes (notificação chegando com
   o app fechado), PDF.

Regras:
- Nenhum número nutricional calculado ou estimado no app; tudo vem da API.
- Não mostre vocabulário de laboratório (etapa, pipeline, v8) na interface.
- LGPD: o diário fica só no aparelho; não envie refeições para outro lugar.
- Rode flutter analyze e flutter test; acrescente testes de widget em
  test/home e test/history para cada mudança.
- Atualize o README (versão, novidades) e o pubspec (version) no fim.
```

### 3.2 `backend`

```text
Contexto: Mira. Este repositório é a API pública (/v1/*) usada pelo app Flutter.
Ele chama o serviço de IA (/interno/*, repo ia) e o de visão (ModeloVisao), e faz
o cálculo determinístico com a base publicada pelo mira-dados
(alimentos.parquet, medidas_caseiras.parquet, conferidos por hash). Leia o README
e o compose.demo.yaml/scripts/demo.sh antes de começar.

Tarefas:

BE-1. [DECISÃO D1, depende de DAT-2] Foto em um toque. Em
   POST /v1/identificar-foto (src/mira_backend/app.py, identificar_foto), mantenha
   `sugestoes` como está e ACRESCENTE, sem quebrar clientes antigos:
   - `rascunho`: texto pronto para análise, montado a partir da tabela publicada de
     porção padrão por categoria (ex.: "1 escumadeira de arroz branco cozido e
     1 concha de feijão carioca cozido");
   - `itens_estimados`: lista das categorias que receberam porção padrão;
   - `pendentes`: categorias sem padrão (ex.: "carne"), que o app pede para confirmar.
   O rascunho passa pelo fluxo normal de análise, e os números continuam saindo de
   gramas × valor por 100 g. Se a tabela não estiver na base, devolva só `sugestoes`
   (sem erro). Teste com valores conhecidos e confira se o contrato antigo continua
   válido.

BE-2. Aquecimento ao subir. Em scripts/demo.sh subir, depois que os serviços ficarem
   saudáveis, faça uma análise de aquecimento (ou chame o aquecimento criado em
   IA-1) e só então mostre "pronto". O objetivo é que a primeira análise da
   apresentação não estoure os 180 s do app. Documente no README.

BE-3. Publicação para o APK. Revise compose.production.yaml/deploy para o backend
   ficar acessível em HTTPS estável (Caddy + Tailscale Funnel, como já previsto) e
   documente a URL que vai no --dart-define do app. Só o backend fica exposto;
   ia, visão e bancos continuam na rede interna.

BE-4. Rodada final na máquina da equipe (sem código):
   scripts/demo.sh preparar && scripts/demo.sh subir
   python scripts/smoke_e2e.py            # SEM --sem-orientacao
   Confirme que a orientação traz trechos_citados do Guia e guarde a saída e os
   request_id para o repo documentacao.

Regras: erros sempre no formato {codigo, mensagem} (ADR-047); logs sem texto da
refeição, imagem ou dados pessoais (ADR-045); segredos só no .env; testes com
cliente falso, sem rede. Rode a suíte inteira (hoje 43 testes) antes do commit.
```

### 3.3 `ia`

```text
Contexto: Mira. Este repositório guarda as etapas comparáveis e o serviço interno
de IA (/interno/*), com o pipeline de produto v8_multiagentes (LangGraph) sobre
PostgreSQL + pgvector e Ollama (qwen2.5:7b, granite-embedding:278m). Antes de
qualquer tarefa, leia CLAUDE.md e docs/DESENVOLVIMENTO.md (etapa atual, ADRs,
questões em aberto).

Tarefas:

IA-1. Modelo sempre carregado. O Ollama descarrega o modelo após 5 minutos parado
   (keep_alive padrão). Numa rodada, a primeira análise com o modelo frio levou
   216,7 s, acima dos 180 s do app. Torne o keep_alive configurável por variável
   de ambiente no cliente de LLM (src/mira/llm/), com o padrão atual preservado nos
   testes, e ofereça um aquecimento ao iniciar o serviço (/interno), configurável
   e desligado nos testes. Nenhuma mudança no contrato /interno/*; o teste de
   contrato em docs/contrato deve continuar passando. Registre como ADR.

IA-2. [DECISÃO D1] ADR da porção padrão na foto (junto com DAT-1): a curadoria categoria → alimento →
   medida caseira IBGE vem do mira-dados; a LLM não estima porção; categorias
   ambíguas (carne) ficam pendentes. Explique por que isso respeita a regra 4
   ("não invente dados"): o número vem da base e aparece marcado como estimado.

IA-3. "arroz" sem tipo. Na rodada de 8/12, "arroz" foi mapeado para arroz integral
   (taco_1). Confira como "arroz" está anotado em eval/queries.jsonl e, junto com
   a curadoria de sinônimos do mira-dados, defina o padrão. Rode a avaliação do
   v8 antes e depois e registre o efeito em MRR/acurácia de mapeamento.

IA-4. [DECISÃO D4] Se a equipe quiser testar um modelo menor para baixar a latência,
   isso é uma etapa nova de medição, não uma troca silenciosa: mesmo conjunto,
   mesma base, ADR com a comparação.

IA-5. Ao fim: atualize docs/DESENVOLVIMENTO.md (log, ADRs, questões em aberto: Guia
   confirmado na máquina da equipe, RNF01, RNF03) e rode a suíte completa
   (hoje 214 passando, 12 pulados).
```

### 3.4 `data` (mira-dados)

```text
Contexto: Mira. Este repositório faz o ETL e a curadoria (Bronze → Silver → Gold)
e publica a base que o ia e o backend copiam e conferem por hash (ADR-044 do ia).
A curadoria fica em data/curadoria/nutricional (alimentos, sinonimos,
ligacoes_ibge, fontes_tabelas).

Tarefas:

DAT-1. [DECISÃO D1] Tabela de porção padrão para a foto. Crie
   data/curadoria/nutricional/porcoes_foto.csv com uma linha por categoria que o
   modelo de visão devolve (arroz, massa, tubérculo, carne, ovo, peixe ou frutos
   do mar, grão, folhas, vegetais), contendo: categoria, taco_id, medida caseira
   IBGE existente em medidas_caseiras, quantidade, status (aprovado_equipe |
   sem_padrao) e observação. Categorias sem um alimento óbvio (carne; talvez grão
   e vegetais) ficam sem_padrao. NÃO invente medida: use só medidas que já existem
   na base IBGE. A equipe aprova cada linha.

DAT-2. Publique a tabela no Gold, como porcoes_foto.parquet, junto da base
   nutricional. Valide que todo taco_id e toda medida existem, com teste. Faça a
   tabela entrar no relatório e no hash da publicação, para o backend e o ia a
   receberem por sincronização.

DAT-3. "arroz" sem tipo: proponha em sinonimos.csv o alimento padrão para "arroz"
   (hoje cai no integral) e combine com o ia (IA-3), que mede o efeito na avaliação.

DAT-4. Na máquina da equipe: rode o ETL completo, com os PDFs do Guia Alimentar e das
   publicações do Ministério da Saúde, para o índice de documentos não ficar vazio.
   Confira as contagens no relatório da base.

Regras: dvc/params versionados, testes em tests/, nada de dado de usuário.
```

### 3.5 `ModeloVisao`

```text
Contexto: Mira. Este repositório tem o checkpoint YOLOv8s-seg e o serviço
service/app.py (POST /identificar), que devolve categorias visuais. O backend
trata qualquer resposta diferente de 200/422 como "visão indisponível" (503).

VIS-1. Imagem inválida deve dar 422, não 500. Hoje, bytes que não são imagem
fazem o Ultralytics (que substitui Image.open do Pillow) tentar importar pi_heif,
que não está na imagem Docker, e a exceção vira 500. Corrija instalando
pi-heif no service/Dockerfile (com versão fixada) e tratando a falha de abertura
como 422. Acrescente um teste em service/tests com bytes que não são imagem e
outro com uma imagem válida pequena. Não mude limiar, classes nem o checkpoint.

VIS-2 (opcional, só se a equipe pedir): documentar no README o mAP50 de máscara (0,46)
contra a meta RNF03 (85%) e o que seria preciso para melhorar.
```

### 3.6 `documentacao`

```text
Contexto: Mira. Este repositório é o site de documentação da equipe (mkdocs).
Já tem as páginas de docs/aplicacao, o pacote de evidências
docs/assets/entrega/semana6/ e o relatório Mira_Entrega_Semana_6.pdf.

Tarefas, depois que app, backend, ia, data e ModeloVisao terminarem (Fase 5):

DOC-1. Atualize o roteiro de demonstração (docs/aplicacao) para o fluxo final do app:
   resumo do dia no Início, foto em um toque com porção estimada, diário com
   excluir/ajustar, água, peso, sequência de dias, lembretes, orientação
   citando o Guia. Na página de privacidade, liste água, peso e lembretes como
   dados guardados só no aparelho.
DOC-2. Monte o pacote de evidências final, na mesma estrutura do semana6: telas do APK
   no celular, saída do smoke COM orientação, logs por request_id (só campos da
   lista fechada, sem texto da refeição) e latências da máquina da equipe.
DOC-3. Atualize as tabelas de "situação das evidências": o que foi validado, o que
   ficou pendente e as metas não atingidas (RNF01 3 s, RNF03 85%), com números reais.
DOC-4. Inclua as ADRs novas (aquecimento/keep_alive, porção padrão) nos links e
   verifique com mkdocs build --strict.

Regras: só dados sintéticos ou de foto pública com crédito; nenhum número sem
evidência registrada.
```

---

## 4. Checklist da apresentação

- [ ] Base completa com o Guia; smoke sem `--sem-orientacao` passando.
- [ ] Modelo aquecido; primeira análise abaixo de 180 s.
- [ ] APK instalado no celular, apontando para o backend em HTTPS.
- [ ] Jornada no celular:
  - [ ] login;
  - [ ] refeição por texto;
  - [ ] foto em um toque;
  - [ ] código de barras;
  - [ ] Início com a soma do dia;
  - [ ] diário (ajustar e excluir);
  - [ ] água, peso e sequência de dias;
  - [ ] lembrete chegando com o app fechado;
  - [ ] PDF.
- [ ] Guardrail (pedido fora do escopo) e falha controlada (IA parada) mostrados no app.
- [ ] Logs com `request_id` mostrados ao vivo.
- [ ] Evidências e relatório final no `documentacao`.
