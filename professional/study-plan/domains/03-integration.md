# D3 — Integração (19%)

Responsabilidade: integrar Claude a dados, ferramentas e sistemas com retrieval adequado, identidade
preservada, menor privilégio e observabilidade.

## Checklist dos objetivos oficiais

| Estado | Objetivo | Explico | Decido | Pratico | Evidência |
|---|---|---|---|---|---|
| `[ ]` | Detectar capability bloat em tools e agentes | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Analisar autenticação/autorização e lacunas | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Avaliar trade-offs de precisão e latência | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Selecionar observabilidade em escala | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Projetar RAG com chunking e indexação | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Adequar retrieval ao dado e à consulta | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Selecionar MCP, API/CLI ou agent-to-agent | `[ ]` | `[ ]` | `[ ]` | — |
| `[ ]` | Comparar progressive discovery e contexto monolítico | `[ ]` | `[ ]` | `[ ]` | — |

## Ferramentas, identidade e protocolos

- [ ] Removo capacidades desnecessárias em vez de apenas monitorá-las.
- [ ] Diferencio identidade de usuário, serviço, ferramenta e recurso final.
- [ ] Preservo autorização ponta a ponta sem transformar o agente em superusuário.
- [ ] Valido inputs, outputs, escopos, confirmações e ações irreversíveis.
- [ ] Sei quando usar API direta para contrato específico e controlado.
- [ ] Sei quando MCP agrega descoberta e acesso padronizado.
- [ ] Reconheço usos adequados de CLI/headless em automação e pipelines.
- [ ] Uso agent-to-agent somente quando autonomia e fronteiras independentes justificam.

## RAG

- [ ] Projeto ingestão, limpeza, chunking, metadados, embeddings, índice e retrieval.
- [ ] Escolho chunks por estrutura semântica, tamanho, sobreposição e unidade de resposta.
- [ ] Comparo busca lexical, vetorial e híbrida.
- [ ] Uso filtros, reranking e expansão de consulta quando há evidência de benefício.
- [ ] Defino freshness, reindexação, versionamento e exclusão.
- [ ] Meço retrieval separadamente da geração.
- [ ] Diagnostico refresh quebrado antes de culpar modelo ou temperatura.
- [ ] Preservo autorização documental e isolamento entre tenants.

## Observabilidade e contexto

- [ ] Correlaciono prompt, retrieval, tools, modelo, resposta, custo e latência.
- [ ] Defino logs, traces, métricas, alertas, retenção e redação de dados.
- [ ] Evito carregar ferramentas e documentos sem necessidade.
- [ ] Uso descoberta progressiva quando o espaço de capacidades é grande ou dinâmico.

## Prática obrigatória

- [ ] Construir RAG com métricas de retrieval e resposta. Evidência: —
- [ ] Criar threat model de integração com tools. Evidência: —
- [ ] Comparar MCP, API, CLI e agent-to-agent. Evidência: —
- [ ] Produzir trace de uma requisição completa. Evidência: —
- [ ] Testar isolamento entre dois usuários ou tenants. Evidência: —
- [ ] Resolver 20 questões novas do domínio e revisar todos os erros. Resultado: —

## Perguntas de auditoria

- O agente possui capacidade que o usuário não precisa?
- A identidade e a permissão chegam ao recurso final?
- A falha nasceu em ingestão, retrieval, contexto, prompt, modelo ou ferramenta?
- Contexto progressivo reduziria custo e capability bloat sem prejudicar descoberta?

## Gate do domínio

- [ ] Todos os 8 objetivos têm explicação, decisão, prática e evidência.
- [ ] Consigo diagnosticar RAG por camada e por métrica.
- [ ] Consigo defender protocolo, identidade e escopo de ferramentas.
- [ ] Atingi pelo menos 80% em dois quizzes novos deste domínio.
