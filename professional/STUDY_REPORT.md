# CCAR-P — Dashboard mestre de preparação

Este é o ponto de entrada do plano modular para a certificação **Claude Certified Architect –
Professional (CCAR-P)**. Cada arquivo abaixo possui uma única responsabilidade: fundamentos,
um domínio da prova, capstone, acompanhamento ou prontidão final.

> Base: Exam Guide CCAR-P v1.0, vigente em julho de 2026. Confira o guia oficial novamente antes
> de agendar, pois conteúdo e políticas podem mudar sem aviso.

## Regra para marcar um item como dominado

Use `[ ]` não iniciado, `[-]` em estudo e `[x]` dominado. Marque `[x]` somente quando conseguir:

1. explicar sem consultar material;
2. escolher entre alternativas plausíveis;
3. justificar trade-offs de qualidade, custo, latência, segurança e operação;
4. demonstrar em exercício, implementação, diagrama, ADR ou avaliação;
5. responder corretamente a questões novas sobre o objetivo.

Assistir a uma aula ou reconhecer um termo não é evidência suficiente de domínio.

## Trilha modular

| Ordem | Módulo | Peso | Progresso | Evidência principal |
|---:|---|---:|---|---|
| 0 | [Prova, fundamentos e diagnóstico](study-plan/00-foundations.md) | Base | `[ ]` | Autoavaliação preenchida |
| 1 | [Integração](study-plan/domains/03-integration.md) | 19% | `[ ]` | RAG + segurança + trace |
| 2 | [Design de solução e arquitetura](study-plan/domains/01-solution-design.md) | 17% | `[ ]` | Diagrama + ADRs |
| 3 | [Avaliação, testes e otimização](study-plan/domains/04-evaluation.md) | 16% | `[ ]` | Dataset + eval harness |
| 4 | [Governança, safety e riscos](study-plan/domains/05-governance.md) | 14% | `[ ]` | Threat model + controles |
| 5 | [Stakeholders e ciclo de vida](study-plan/domains/06-lifecycle.md) | 14% | `[ ]` | Discovery + handoff |
| 6 | [Modelos, prompting e contexto](study-plan/domains/02-models-context.md) | 13% | `[ ]` | Matriz de modelos + experimento |
| 7 | [Produtividade e operação](study-plan/domains/07-operations.md) | 7% | `[ ]` | Configuração + runbook |
| 8 | [Capstone ponta a ponta](study-plan/capstone.md) | Integrador | `[ ]` | Solução operável |
| 9 | [Progresso e simulados](study-plan/progress.md) | Medição | `[ ]` | Histórico e lacunas |
| 10 | [Auditoria de prontidão](study-plan/readiness.md) | Gate final | `[ ]` | Todos os gates aprovados |

## Cobertura do blueprint

| Domínio | Peso | Objetivos oficiais | Com evidência | Lacunas críticas |
|---|---:|---:|---:|---|
| D1 — Design de solução e arquitetura | 17% | 6 | 0 | — |
| D2 — Modelos, prompting e contexto | 13% | 5 | 0 | — |
| D3 — Integração | 19% | 8 | 0 | — |
| D4 — Avaliação, testes e otimização | 16% | 6 | 0 | — |
| D5 — Governança, safety e riscos | 14% | 5 | 0 | — |
| D6 — Stakeholders e ciclo de vida | 14% | 5 | 0 | — |
| D7 — Produtividade e operação | 7% | 3 | 0 | — |
| **Total** | **100%** | **38** | **0** | — |

## Ciclo de estudo por objetivo

```text
Aprender → Explicar → Decidir → Construir → Avaliar → Revisar → Marcar como dominado
```

Ao concluir um módulo, atualize este dashboard e registre a evidência no próprio arquivo do domínio.

## Fontes centrais

- [Exam Guide CCAR-P v1.0](study-materials/Claude%20Certified%20Architect%20-%20Professional%20Exam%20Guide.pdf)
- [Curso oficial Professional](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional)
- [Documentação da Claude API](https://docs.claude.com)
- [Documentação do Claude Code](https://code.claude.com/docs/en/overview)
- [Anthropic Partner Certifications](https://anthropic-partners.skilljar.com/page/partner-certifications)
