# Tarefas concluídas localmente

### T-01 - Persistir a escolha

- objetivo: Persistir a escolha.
- cobre requisitos: R-02.
- depende de: contrato da spec.
- pode rodar em paralelo com: documentação.
- reusa: cotação e desconto existentes.
- prompt recomendado: normal.
- estrategia de teste: Vitest.
- cenarios obrigatorios: Preservar e recalcular com 15 convidados, recusar valores vencidos e acesso insuficiente.
- definition of done: cenários cobertos e contrato registrado.

#### Context Pack

- frente principal: backend.
- superficie sensivel: preço negociado.
- risco principal: substituir o total sem autorização.
- repos tocados: backend, docs.
- fora de escopo desta task: criação e pagamentos.
- prova minima desta task: testes direcionados.
- criterio de escalada: alteração de schema ou permissões.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: 03-design.md#contrato.
- libs obrigatorias: node, patterns, security.
- documentos obrigatorios: topics/pricing-and-proposal-calculation.md.
- caminhos candidatos: update-proposal-per-person.
- palavras-chave ou simbolos de busca: priceDecision.
- testes provaveis: update-proposal-per-person.
- nao ler por padrao: integrações externas.

### T-02 - Exigir a escolha no resumo

- objetivo: Exigir a escolha no resumo.
- cobre requisitos: R-01, R-02.
- depende de: T-01 para integração.
- pode rodar em paralelo com: documentação.
- reusa: cotação e desconto existentes.
- prompt recomendado: normal.
- estrategia de teste: Vitest.
- cenarios obrigatorios: Sem seleção inicial, igualdade, ambas as respostas e invalidação.
- definition of done: cenários cobertos e contrato registrado.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: preço negociado.
- risco principal: substituir o total sem autorização.
- repos tocados: frontend, docs.
- fora de escopo desta task: criação e pagamentos.
- prova minima desta task: testes direcionados.
- criterio de escalada: alteração de schema ou permissões.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: 03-design.md#contrato.
- libs obrigatorias: react, design.
- documentos obrigatorios: topics/pricing-and-proposal-calculation.md.
- caminhos candidatos: ProposalEdit, ProposalPriceConfirmation.
- palavras-chave ou simbolos de busca: priceDecision.
- testes provaveis: ProposalEdit, ProposalPriceConfirmation.
- nao ler por padrao: integrações externas.
