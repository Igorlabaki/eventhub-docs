# Tarefas · Resultado financeiro por evento

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Vincular custos realizados ao previsto

- objetivo: Ratear Bill entre eventos e centros, por valor ou pesos explícitos.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-014 FIN-015.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Allocation, Center, CostPlan, ProposalCost, C22–C24.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Uma compra de 1000 dividida em três mantém soma exata com empate estável. Custo previsto vinculado entra no real via despesa reconhecida uma única vez.
- definition of done: Conservar revisão dos destinos e reconciliar a fração de CostPlan consumida. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Custo previsto vinculado entra no real via despesa reconhecida uma única vez.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Repasses, reconhecimento fiscal definitivo e emissão de cobrança.
- prova minima desta task: CT9, base zero e duas compras consumindo o mesmo plano.
- criterio de escalada: Decidir agrupamento antes de homologar propostas com vários eventos independentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Vincular custos realizados ao previsto`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 3](../../../../../eventhub-financial-feature/16-implementacao/fase-03-eventos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/eventos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/rateios.md).
- caminhos candidatos: art56_server_v3/prisma/schema.prisma e src/repositories/in-prisma/.
- palavras-chave ou simbolos de busca: Allocation, Center, CostPlan, ProposalCost, C22–C24.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Registrar entrega, recebimentos e devoluções

- objetivo: Espelhar Payment por origem, versionar entrega e prever saldo por vencimento.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-016.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Proposal, DateEvent, Payment, Operation, C25–C26, C49.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Proposta com duas datas mantém um contratado e um saldo a receber. Reembolso confirmado reduz recebimentos e preserva custo já incorrido.
- definition of done: Reverter ou compensar fatos no cancelamento e manter marcos na remarcação. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Reembolso confirmado reduz recebimentos e preserva custo já incorrido.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Repasses, reconhecimento fiscal definitivo e emissão de cobrança.
- prova minima desta task: CT13, alteração de Payment, valor bruto e líquido, replay.
- criterio de escalada: Decidir agrupamento antes de homologar propostas com vários eventos independentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Registrar entrega, recebimentos e devoluções`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 3](../../../../../eventhub-financial-feature/16-implementacao/fase-03-eventos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/eventos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/rateios.md).
- caminhos candidatos: art56_server_v3/src/use-cases/payment/create-payment/use-case-create-payment.ts e prisma/schema.prisma.
- palavras-chave ou simbolos de busca: Proposal, DateEvent, Payment, Operation, C25–C26, C49.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Explicar o financeiro da proposta

- objetivo: Mostrar previsão e realizado com ponte entre receitas, despesas e margem.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-014 FIN-015 FIN-016.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: ProposalDetails.tsx, VenueEvents.tsx, GET reports/events.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Usuário autorizado chega à origem de cada valor. Se houver recebimento parcial ou informação ausente, a interface explica saldo e cobertura.
- definition of done: Abrir fontes e corrigir vínculos sem reproduzir o cálculo no navegador. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Se houver recebimento parcial ou informação ausente, a interface explica saldo e cobertura.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Repasses, reconhecimento fiscal definitivo e emissão de cobrança.
- prova minima desta task: Vitest e jornada com uma remarcação e duas datas.
- criterio de escalada: Decidir agrupamento antes de homologar propostas com vários eventos independentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Explicar o financeiro da proposta`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 3](../../../../../eventhub-financial-feature/16-implementacao/fase-03-eventos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/eventos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/rateios.md).
- caminhos candidatos: eventhub-vista-dashboard/src/pages/ProposalDetails.tsx e src/pages/VenueEvents.tsx.
- palavras-chave ou simbolos de busca: ProposalDetails.tsx, VenueEvents.tsx, GET reports/events.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Reconciliar proposta de teste

- objetivo: Comparar contrato aprovado, baixas, devoluções, custos e datas.
- cobre requisitos: `R-08`, `R-09`, `R-10`. Backlog FIN-016.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: ProposalService, amountPaid, ReportAuthorizer.
- prompt recomendado: `smart`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: A proposta de homologação mantém contratado e recebido separados. Usuário sem acesso a uma origem privada não a lê pelo novo relatório.
- definition of done: Provar a fronteira de coexistência do pagamento legado. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend e frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Usuário sem acesso a uma origem privada não a lê pelo novo relatório.
- repos tocados: `backend`, `frontend` e `docs`.
- fora de escopo desta task: Repasses, reconhecimento fiscal definitivo e emissão de cobrança.
- prova minima desta task: Integração API/painel, ISO e regressão de proposta.
- criterio de escalada: Decidir agrupamento antes de homologar propostas com vários eventos independentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Reconciliar proposta de teste`.
- libs obrigatorias: architecture, node, react e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 3](../../../../../eventhub-financial-feature/16-implementacao/fase-03-eventos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/eventos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/rateios.md).
- caminhos candidatos: art56_server_v3/src/use-cases/payment/ e eventhub-vista-dashboard/src/pages/ProposalDetails.tsx.
- palavras-chave ou simbolos de busca: ProposalService, amountPaid, ReportAuthorizer.
- testes provaveis: Homologação integrada, regressão e prova de isolamento.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
