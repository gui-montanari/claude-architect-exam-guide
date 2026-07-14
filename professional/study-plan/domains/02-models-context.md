# D2 — Modelos, prompting e context engineering (13%)

Responsabilidade: selecionar modelos e estruturar instruções e contexto com qualidade, eficiência e
controle.

## Checklist dos objetivos oficiais

| Estado | Objetivo | Explico | Decido | Pratico | Evidência |
|---|---|---|---|---|---|
| `[ ]` | Selecionar modelos Claude por trade-offs | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Projetar system prompts, templates e guardrails | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Aplicar zero-shot, few-shot e técnicas de raciocínio orientado | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Otimizar contexto e uso de tokens | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Reutilizar com caching, prompts modulares e Skills | `[ ]` | `[ ]` | `[ ]` | — |

## Conceitos e decisões

- [ ] Comparo modelos por capacidade, latência, custo, contexto e risco da tarefa.
- [ ] Valido model fit com avaliações, não apenas reputação ou preço.
- [ ] Estruturo papel, tarefa, restrições, exemplos e formato de saída.
- [ ] Separo instruções estáveis, contexto recuperado, dados do usuário e histórico.
- [ ] Uso exemplos quando regras textuais não especificam o comportamento com precisão.
- [ ] Detecto instruções conflitantes e estabeleço precedência e fronteiras de confiança.
- [ ] Explico como tamanho e qualidade do contexto afetam custo, latência e precisão.
- [ ] Posiciono prefixos estáveis antes do conteúdo variável para caching.
- [ ] Comparo prompt local, template compartilhado e Skill reutilizável.
- [ ] Versiono prompts e associo mudanças a avaliações reproduzíveis.

## Prática obrigatória

- [ ] Criar matriz de seleção de modelo para três classes de tarefa. Evidência: —
- [ ] Versionar um prompt e medir baseline versus nova versão. Evidência: —
- [ ] Executar experimento de caching com custo e latência. Evidência: —
- [ ] Criar template modular ou Skill documentada. Evidência: —
- [ ] Resolver 15 questões novas do domínio e revisar todos os erros. Resultado: —

## Perguntas de auditoria

- Estou escolhendo um modelo menor por evidência ou apenas por preço?
- Qual conteúdo é estável, recuperado, confiável ou controlado pelo usuário?
- Como provo que uma mudança de prompt melhorou sem criar regressões?
- O problema exige mais contexto ou contexto melhor selecionado?

## Gate do domínio

- [ ] Todos os 5 objetivos têm explicação, decisão, prática e evidência.
- [ ] Consigo selecionar modelo e estratégia de contexto a partir de restrições reais.
- [ ] Sei otimizar estruturalmente antes de truncar conteúdo ou reduzir o modelo.
- [ ] Atingi pelo menos 80% em dois quizzes novos deste domínio.
