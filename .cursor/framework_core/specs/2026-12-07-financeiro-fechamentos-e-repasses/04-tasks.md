# Tarefas · Fechamentos, extratos e repasses

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Prévia, selo e reabertura

- objetivo: Compor corte com fontes, saldos conciliados, reservas, vigência e bloqueios.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-022.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Closing, Operation, C37–C39, C50.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Mês negativo bloqueia distribuição mesmo com saldo bancário positivo. O selo concorrente com edição retorna uma revisão íntegra ou conflito.
- definition of done: Recalcular digest sob lock, validar segundo ator e preservar revisão anterior. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: O selo concorrente com edição retorna uma revisão íntegra ou conflito.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Iniciação de transferências no banco e escrituração oficial.
- prova minima desta task: SEAL, CT17, CT20, revisão posterior dependente.
- criterio de escalada: Manter repasse bloqueado onde a política aplicável não estiver aprovada.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Prévia, selo e reabertura`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 6](../../../../../eventhub-financial-feature/16-implementacao/fase-06-fechamentos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/fechamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/repasses.md).
- caminhos candidatos: art56_server_v3/src/use-cases/venue/reports/report-authorizer.ts e prisma/schema.prisma.
- palavras-chave ou simbolos de busca: Closing, Operation, C37–C39, C50.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Constituir direito e liquidar repasse

- objetivo: Gerar extrato por titular e registrar crédito de distribuição uma vez.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-023.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Statement, OwnerEntry, C40, GET mine.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Direito de 2000 e repasse de 750 deixam 1250 em aberto. Pagamento não reduz resultado operacional e tentativa de excedente é rejeitada.
- definition of done: Aplicar saldo remanescente, teto de caixa e aprovação no momento da transferência confirmada. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Pagamento não reduz resultado operacional e tentativa de excedente é rejeitada.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Iniciação de transferências no banco e escrituração oficial.
- prova minima desta task: CT18, CT19, ISO, concorrência e prova de pagamento.
- criterio de escalada: Manter repasse bloqueado onde a política aplicável não estiver aprovada.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Constituir direito e liquidar repasse`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 6](../../../../../eventhub-financial-feature/16-implementacao/fase-06-fechamentos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/fechamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/repasses.md).
- caminhos candidatos: art56_server_v3/prisma/schema.prisma e src/use-cases/.
- palavras-chave ou simbolos de busca: Statement, OwnerEntry, C40, GET mine.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Publicar jornada de fechamento

- objetivo: Oferecer prévia, revisão, aprovação e selo com explicação dos bloqueios.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-022 FIN-023.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: OrganizationOwners.tsx, Closing, Statement.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Gestor distingue resultado, banco e limite na mesma revisão. Titular abre somente seu extrato e alterações de permissão invalidam acesso.
- definition of done: Devolver extrato autorizado e confirmar pagamentos parciais com prova. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Titular abre somente seu extrato e alterações de permissão invalidam acesso.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Iniciação de transferências no banco e escrituração oficial.
- prova minima desta task: Contratos, navegação por teclado e jornada com duas revisões.
- criterio de escalada: Manter repasse bloqueado onde a política aplicável não estiver aprovada.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Publicar jornada de fechamento`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 6](../../../../../eventhub-financial-feature/16-implementacao/fase-06-fechamentos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/fechamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/repasses.md).
- caminhos candidatos: eventhub-vista-dashboard/src/pages/OrganizationOwners.tsx e src/App.tsx.
- palavras-chave ou simbolos de busca: OrganizationOwners.tsx, Closing, Statement.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Homologar ciclo e correção

- objetivo: Reproduzir um mês com custos, guia, reserva, reembolso e repasse.
- cobre requisitos: `R-08`, `R-09`, `R-10`. Backlog FIN-022 FIN-023.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Closing, digest, OwnerEntry, Audit.
- prompt recomendado: `smart`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Banco de 5850 após repasse explica 5150 de direitos, 200 de ressarcimento e 500 de reserva. Nova execução não duplica direito e preserva a revisão publicada.
- definition of done: Comparar o selo original e sucessor com diferenças explicadas. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend e frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Nova execução não duplica direito e preserva a revisão publicada.
- repos tocados: `backend`, `frontend` e `docs`.
- fora de escopo desta task: Iniciação de transferências no banco e escrituração oficial.
- prova minima desta task: Cenário integrado do capítulo 14, E2E e ensaio de retorno.
- criterio de escalada: Manter repasse bloqueado onde a política aplicável não estiver aprovada.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Homologar ciclo e correção`.
- libs obrigatorias: architecture, node, react e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 6](../../../../../eventhub-financial-feature/16-implementacao/fase-06-fechamentos.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/fechamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/repasses.md).
- caminhos candidatos: eventhub-financial-feature/14-cenarios/cenarios-financeiros.md e 15-testes/casos-de-teste.md.
- palavras-chave ou simbolos de busca: Closing, digest, OwnerEntry, Audit.
- testes provaveis: Homologação integrada, regressão e prova de isolamento.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
