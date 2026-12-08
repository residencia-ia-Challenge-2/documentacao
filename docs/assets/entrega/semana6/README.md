# Evidências da Semana 6: aplicação funcional ponta a ponta

Registros da rodada de 7 e 8 de dezembro de 2026, citados no relatório `Mira_Entrega_Semana_6.pdf` desta pasta.

Ambiente: contêiner Linux com `backend/compose.demo.yaml` (contas, rag, ia, visao e backend) e Ollama local com o LLM em CPU (`qwen2.5:7b`, `granite-embedding:278m`). O pipeline foi o `v8_multiagentes`. O app (`app-celular` na revisão `827d38b`, sem alteração) foi compilado para Linux em modo profile, com `API_BASE_URL=http://127.0.0.1:8000`. Base: núcleo nutricional do `mira-dados` (TACO + IBGE, 597 alimentos), sem os trechos do Guia, porque os PDFs do Ministério da Saúde não eram alcançáveis daquela rede.

Conta sintética e refeições escritas pela equipe: nenhum dado real de usuário (LGPD).

| Arquivo | O que mostra |
| --- | --- |
| `telas/01_login.png` a `telas/05_orientacao.png` | Jornada no app: login, início, análise, itens e orientação sem fonte |
| `telas/06_guardrail.png` | Entrada fora do escopo barrada (`422 entrada_fora_escopo`) |
| `telas/07_ia_indisponivel.png` | IA parada de propósito (`503 ia_indisponivel`) |
| `telas/08_tempo_esgotado.png` | Primeira análise depois de religar a IA (modelo frio): o app desiste aos 180 s |
| `telas/09_total_parcial.png` | Nova tentativa: total parcial, com o feijão sem medida |
| `logs/<request_id>.jsonl` | Eventos de backend e ia de cada requisição citada, filtrados pelo `request_id` |
| `smoke_e2e_saida.txt` | Saída de `backend/scripts/smoke_e2e.py --sem-orientacao` |
| `prato_feito_recorte.jpg` | Foto usada no teste do modelo de visão (ver crédito abaixo) |

Requisições citadas:

| `request_id` | Caso |
| --- | --- |
| `smoke-analise-808bdc94` | Análise pelo smoke: 3 itens, 472 kcal, 68,2 s |
| `7f444ae789b44b04` | Análise pelo app: "2 conchas de feijão, 4 colheres de sopa de arroz branco e 1 filé de frango grelhado", 501,4 kcal, 90,5 s |
| `1410962f3c9c4bea` | IA fora do ar: 503 em 17 ms |
| `d0a0dbb4788d4f70` | Primeira análise com o modelo frio: 200 no backend após 216,7 s |
| `21b64515a72645f5` | Mesma análise com o modelo carregado: 53,0 s |
| `20db63ab762543bc` | Guardrail de entrada: 422 em 9 ms |
| `relatorio-foto-0001` | Foto real de prato: `["arroz"]` em 6,3 s |
| `smoke-foto-6ae97a29` | Foto sintética: nenhuma sugestão |

Crédito da foto: recorte (só o prato, sem pessoas) de "Prato Feito em Belém", de Los viajes del Cangrejo, Wikimedia Commons, licença CC BY 2.0 (https://commons.wikimedia.org/wiki/File:Prato_Feito_em_Bel%C3%A9m.jpg).
