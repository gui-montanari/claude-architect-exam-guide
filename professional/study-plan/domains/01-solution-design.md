# D1 — Design de solução e arquitetura (17%)

Responsabilidade: transformar problemas de negócio em arquiteturas Claude justificáveis, operáveis e
alinhadas a valor.

## Checklist dos objetivos oficiais

| Estado | Objetivo | Explico | Decido | Pratico | Evidência |
|---|---|---|---|---|---|
| `[ ]` | Traduzir problemas de negócio em soluções Claude | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Projetar entrada → processamento → saída → feedback | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Selecionar workflow, agentic ou augmented LLM | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Projetar multiagentes e orquestração | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Decompor problemas complexos | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Alinhar eficiência, transformação, produtividade, custo, desempenho e SLAs | `[ ]` | `[ ]` | `[ ]` | — |

O estado do objetivo só vira `[x]` quando as três colunas de domínio estiverem marcadas e houver
evidência verificável.

## Conceitos e decisões

- [ ] Defino problema, usuários, resultado, baseline, restrições e sucesso mensurável.
- [ ] Reconheço quando automação determinística é superior a um agente.
- [ ] Defino responsabilidades do modelo, aplicação, ferramentas, dados e humanos.
- [ ] Comparo prompt simples, augmented LLM, workflow e agente autônomo.
- [ ] Conheço roteamento, paralelização, orquestrador-workers e evaluator-optimizer.
- [ ] Justifico quando multiagentes trazem especialização e quando trazem apenas overhead.
- [ ] Projeto estados, retries, idempotência, timeout, fallback e compensação.
- [ ] Explicito custo, latência, disponibilidade, segurança, auditabilidade e SLA.
- [ ] Incluo feedback loops, observabilidade e melhoria contínua na arquitetura inicial.

## Prática obrigatória

- [ ] Criar diagrama ponta a ponta de uma solução Claude. Evidência: —
- [ ] Escrever ADR sobre workflow versus agente. Evidência: —
- [ ] Comparar três arquiteturas em uma matriz de trade-offs. Evidência: —
- [ ] Defender a mesma solução para público técnico e executivo. Evidência: —
- [ ] Resolver 15 questões novas do domínio e revisar todos os erros. Resultado: —

## Perguntas de auditoria

- Por que um agente é necessário e qual autonomia ele realmente precisa?
- Qual é a alternativa mais simples que atende o resultado e o SLA?
- Onde estão os limites de confiança e quais falhas exigem intervenção humana?
- Qual componente deve mudar se custo, latência ou precisão sair do SLA?

## Gate do domínio

- [ ] Todos os 6 objetivos têm explicação, decisão, prática e evidência.
- [ ] Consigo comparar padrões sem depender de definições decoradas.
- [ ] Consigo justificar a arquitetura por valor e restrições de negócio.
- [ ] Atingi pelo menos 80% em dois quizzes novos deste domínio.
