# D5 — Governança, safety e gestão de riscos (14%)

Responsabilidade: incorporar controles, ownership e evidências desde o design para que o sistema opere
com risco aceitável e falhe de forma segura.

## Checklist dos objetivos oficiais

| Estado | Objetivo | Explico | Decido | Pratico | Evidência |
|---|---|---|---|---|---|
| `[ ]` | Implementar guardrails e controles de safety | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Identificar riscos, limites e modos de falha | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Aplicar estratégias human-in-the-loop | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Considerar GDPR, HIPAA e FedRAMP | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Tratar bias, fairness e transparência | `[ ]` | `[ ]` | `[ ]` | — |

## Conceitos e decisões

- [ ] Modelo ameaças como injection, exfiltração, abuso de tools e dados sensíveis.
- [ ] Posiciono controles na entrada, contexto, ferramentas e saída.
- [ ] Projeto fail-closed quando controle ou dependência crítica falha.
- [ ] Distingo controles preventivos, detectivos e corretivos.
- [ ] Aplico menor privilégio, segregação e aprovação para alto impacto.
- [ ] Defino HITL por confiança, reversibilidade, custo e consequência.
- [ ] Evito aprovação humana decorativa ou inviável na escala real.
- [ ] Mapeio obrigação regulatória para controle, owner e evidência.
- [ ] Trato minimização, retenção, residência, acesso, exclusão e redação.
- [ ] Avalio bias por segmento e documento limitações.
- [ ] Planejo incidente, rollback, comunicação e aprendizado.

> Este checklist é educacional e não substitui análise jurídica, regulatória ou de segurança do caso
> concreto.

## Prática obrigatória

- [ ] Criar threat model e risk register. Evidência: —
- [ ] Diagramar safety stack e comportamento de falha. Evidência: —
- [ ] Montar matriz obrigação → controle → owner → evidência. Evidência: —
- [ ] Definir política HITL baseada em impacto e reversibilidade. Evidência: —
- [ ] Executar testes adversariais e exercício de incidente. Evidência: —
- [ ] Resolver 15 questões novas do domínio e revisar todos os erros. Resultado: —

## Perguntas de auditoria

- O controle previne a ação ou apenas registra o dano depois?
- O sistema falha aberto ou fechado quando um controle fica indisponível?
- Quem aceita o risco residual e qual evidência demonstra o controle?
- O humano possui contexto, tempo e autoridade para revisar de verdade?

## Gate do domínio

- [ ] Todos os 5 objetivos têm explicação, decisão, prática e evidência.
- [ ] Consigo integrar safety, compliance e HITL à arquitetura, não como apêndice.
- [ ] Consigo identificar owner e evidência para cada controle relevante.
- [ ] Atingi pelo menos 80% em dois quizzes novos deste domínio.
