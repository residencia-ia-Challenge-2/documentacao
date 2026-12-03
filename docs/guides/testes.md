# Rodar testes e lint

```bash
ruff check src tests eval && pytest
```

- No `ia`, a suíte tem **239 testes** (2026-12-03), em `tests/unidade/`, `produto/`, `servico/`, `etapas/` e `integracao/`. Sem banco, os 13 testes de banco são pulados; com `DATABASE_URL` apontando para o banco descartável `mira_dados_teste`, todos rodam. Ver [Operação do `ia`](../ia/operacao.md#testes).
- Os testes rodam **sem rede** e com **LLM falsa** — não é preciso ter o Ollama nem o PostgreSQL ativos.
- O cálculo nutricional (`nutricao/`) é testado com valores conhecidos da TACO.

## No CI

O pipeline de CI ainda **não existe**. O planejado (GitHub Actions) é:

- [ ] `ruff`
- [ ] `pytest`
- [ ] `dvc status`
- [ ] build da imagem Docker
- [ ] `main` protegida

!!! warning "TODO"
    Documentar como ativar a LLM falsa fora dos testes, como rodar testes de integração (com Ollama e PostgreSQL reais), se existem marcadores do pytest e a meta de cobertura.

**Fonte:** [Estrutura do Mira](../assets/pdfs/estrutura-mira.pdf), seções 3, 6 e 7.
