# D4 — Avaliação, testes e otimização (16%)

Responsabilidade: transformar qualidade e risco em critérios mensuráveis, diagnosticar a camada correta
e usar evidências como gate de mudança.

## Checklist dos objetivos oficiais

| Estado | Objetivo | Explico | Decido | Pratico | Evidência |
|---|---|---|---|---|---|
| `[ ]` | Definir métricas de precisão, latência, custo, safety e security | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Projetar datasets e frameworks com métodos mistos | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Realizar A/B testing e melhoria iterativa | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Diagnosticar prompt failure, hallucination e model mismatch | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Otimizar tokens, latência e custo-desempenho | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Monitorar com logging e observabilidade | `[ ]` | `[ ]` | `[ ]` | — |

## Conceitos e decisões

- [ ] Transformo requisitos de negócio em critérios de aceitação mensuráveis.
- [ ] Crio datasets representativos, adversariais, de borda e regressão.
- [ ] Separo desenvolvimento, validação e avaliação quando necessário.
- [ ] Combino checks determinísticos, humanos e avaliadores baseados em modelo.
- [ ] Defino rubricas claras e valido a confiabilidade dos avaliadores.
- [ ] Meço qualidade ponta a ponta e componentes como retrieval e tool use.
- [ ] Avalio safety, recusas, permissões e prompt injection, além de precisão.
- [ ] Comparo versões com baseline e análise por segmento.
- [ ] Uso evals como gate antes de trocar modelo, prompt ou arquitetura.
- [ ] Diagnostico a camada responsável antes de aplicar uma correção proxy.
- [ ] Comparo caching, batching, paralelismo, modelo e estrutura do contexto.
- [ ] Monitoro regressões e distribuição de tráfego em produção.

## Prática obrigatória

- [ ] Versionar dataset normal, extremo e adversarial. Evidência: —
- [ ] Criar eval harness com três classes de métricas. Evidência: —
- [ ] Produzir relatório A/B com decisão. Evidência: —
- [ ] Criar dashboard de qualidade, custo e latência. Evidência: —
- [ ] Escrever post-mortem localizando uma falha na camada correta. Evidência: —
- [ ] Resolver 20 questões novas do domínio e revisar todos os erros. Resultado: —

## Perguntas de auditoria

- A métrica representa valor de negócio ou apenas algo fácil de medir?
- O dataset representa usuários, riscos e casos extremos reais?
- Qual evidência promove ou rejeita uma nova versão?
- A otimização preserva qualidade e segurança dentro dos critérios definidos?

## Gate do domínio

- [ ] Todos os 6 objetivos têm explicação, decisão, prática e evidência.
- [ ] Consigo construir e criticar um plano de avaliação.
- [ ] Consigo diagnosticar antes de otimizar.
- [ ] Atingi pelo menos 80% em dois quizzes novos deste domínio.
