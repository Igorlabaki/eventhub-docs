# Tarefas · Fundação financeira e Despesas

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04` → `T-05`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Fundar escopo, trilha e migração

- objetivo: Vincular organização e espaço em todas as operações, com registro de intenção e auditoria.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-004 FIN-005.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Bill, Due, Operation, Audit, relationMode, C13, C48.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Trocar espaço no path, corpo ou cursor provoca negação consistente. Duas passagens preservam a contagem de proposta, pagamento, proprietário, vínculo e permissão. Nenhuma linha de `expense` vira baixa.
- definition of done: Expandir tabelas aditivas da agenda, sem importar `expense` e sem escrever em proposta, pagamento, proprietário ou permissão. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Duas passagens preservam a contagem de proposta, pagamento, proprietário, vínculo e permissão. Nenhuma linha de `expense` vira baixa.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Séries novas, parciais na interface, rateios e fiscal.
- prova minima desta task: ISO e REPLAY em banco de teste, com as contagens preservadas.
- criterio de escalada: Bloquear a entrega se a contagem de proposta, pagamento, proprietário, vínculo ou permissão mudar.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Fundar escopo, trilha e migração`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 1](../../../../../eventhub-financial-feature/16-implementacao/fase-01-despesas.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/pagamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md).
- caminhos candidatos: art56_server_v3/prisma/schema.prisma e src/repositories/in-prisma/expense-in-prisma-repository.ts.
- palavras-chave ou simbolos de busca: Bill, Due, Operation, Audit, relationMode, C13, C48.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Cadastrar e corrigir obrigações

- objetivo: Separar previsto, reconhecido, vencimento e categoria. Publicidade nova exige canal.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-006 FIN-007.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Expense, FinCategory, report-ads, C01–C05, C09, C12.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Duas despesas de mesmo nome são aceitas com origens distintas. Publicidade nova exige canal e o relatório deixa de somar `expense` antigo.
- definition of done: Exigir canal na publicidade nova e excluir cancelados dos saldos quando não houver baixa. Não reler as linhas antigas de `expense`. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Publicidade nova exige canal e o relatório deixa de somar `expense` antigo.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Séries novas, parciais na interface, rateios e fiscal.
- prova minima desta task: CRUD autorizado, cifra exata, regressão ADS e arquivo de categoria.
- criterio de escalada: Bloquear a entrega se a contagem de proposta, pagamento, proprietário, vínculo ou permissão mudar.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Cadastrar e corrigir obrigações`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 1](../../../../../eventhub-financial-feature/16-implementacao/fase-01-despesas.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/pagamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md).
- caminhos candidatos: art56_server_v3/src/router/expense.ts e src/functions/report-ads.ts.
- palavras-chave ou simbolos de busca: Expense, FinCategory, report-ads, C01–C05, C09, C12.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Registrar baixa integral e estorno

- objetivo: Gravar movimento, baixa e auditoria sob o mesmo controle de versão.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-008.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Settlement, Movement, Account, Adjustment, C06–C08, C10.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Duas quitações concorrentes aceitam apenas uma e o retry idêntico retorna a mesma baixa. Estorno restaurado recompõe o aberto e respeita período protegido.
- definition of done: Expor exigível, saldo, ajustes e situação até a data de corte. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Estorno restaurado recompõe o aberto e respeita período protegido.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Séries novas, parciais na interface, rateios e fiscal.
- prova minima desta task: Integração MySQL com RACE, estorno, replay e data civil.
- criterio de escalada: Bloquear a entrega se a contagem de proposta, pagamento, proprietário, vínculo ou permissão mudar.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Registrar baixa integral e estorno`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 1](../../../../../eventhub-financial-feature/16-implementacao/fase-01-despesas.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/pagamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md).
- caminhos candidatos: art56_server_v3/src/use-cases/expense/ e src/zod/expense/.
- palavras-chave ou simbolos de busca: Settlement, Movement, Account, Adjustment, C06–C08, C10.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Entregar agenda e ações de despesas

- objetivo: Manter rota e layout atuais, incluir filtros, totais e atalho de baixa.
- cobre requisitos: `R-08`, `R-09`. Backlog FIN-009.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: VenueExpenses.tsx, expenseStore.ts, C11, GET reports/expenses.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Cards e lista retornam valores do mesmo recorte e mostram atraso e parcial quando aplicável. Troca rápida de espaço refaz o cache sem exibir consultas do espaço anterior.
- definition of done: Usar Query para dados remotos e escopo completo, com simulação de lote. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Troca rápida de espaço refaz o cache sem exibir consultas do espaço anterior.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Séries novas, parciais na interface, rateios e fiscal.
- prova minima desta task: Vitest de estados, permissão e jornada do cadastro à correção.
- criterio de escalada: Bloquear a entrega se a contagem de proposta, pagamento, proprietário, vínculo ou permissão mudar.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Entregar agenda e ações de despesas`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 1](../../../../../eventhub-financial-feature/16-implementacao/fase-01-despesas.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/pagamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md).
- caminhos candidatos: eventhub-vista-dashboard/src/pages/VenueExpenses.tsx, src/store/expenseStore.ts e src/services/expenseService.ts.
- palavras-chave ou simbolos de busca: VenueExpenses.tsx, expenseStore.ts, C11, GET reports/expenses.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-05 — Conferir comparação e retorno

- objetivo: Homologar um espaço com a agenda vazia.
- cobre requisitos: `R-10`, `R-11`, `R-12`. Backlog FIN-005 FIN-009.
- depende de: `T-04`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: VIEW_VENUE_EXPENSES, EDIT_VENUE_EXPENSES, report-ads.
- prompt recomendado: `smart`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: A agenda nova explica o próprio saldo pelas baixas nela cadastradas. Desligar a escrita no piloto mantém essas baixas em leitura segura, sem alterar as tabelas preservadas.
- definition of done: Conferir publicidade na agenda nova e a igualdade das contagens preservadas. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend e frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Desligar a escrita no piloto mantém as baixas da agenda nova em leitura segura.
- repos tocados: `backend`, `frontend` e `docs`.
- fora de escopo desta task: Séries novas, parciais na interface, rateios e fiscal. Importar `expense`.
- prova minima desta task: Ensaio com agenda vazia, ADS lendo a agenda nova e restauração.
- criterio de escalada: Bloquear a entrega se a contagem de proposta, pagamento, proprietário, vínculo ou permissão mudar, ou se o relatório ainda ler `expense`.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-05 · Conferir comparação e retorno`.
- libs obrigatorias: architecture, node, react e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 1](../../../../../eventhub-financial-feature/16-implementacao/fase-01-despesas.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/pagamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md).
- caminhos candidatos: eventhub-vista-dashboard/src/components/reports/FinancialBalanceReport.tsx e art56_server_v3/src/functions/report-ads.ts.
- palavras-chave ou simbolos de busca: VIEW_VENUE_EXPENSES, EDIT_VENUE_EXPENSES, report-ads.
- testes provaveis: Homologação integrada, regressão e prova de isolamento.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
