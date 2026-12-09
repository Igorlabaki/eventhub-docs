# Tarefas · Titulares, participações e reembolsos

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Versionar participação e vínculo de acesso

- objetivo: Manter propriedade, distribuição, responsabilidade e consulta como papéis distintos.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-017.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Owner, OwnerVenue, Participation, OwnerGrant, C27–C28.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Mudança de 50/50 para 70/30 altera apenas o segmento vigente. Titular vizinho ou revogado não obtém extrato ou dados bancários.
- definition of done: Validar intervalos e cobertura por segmento e vincular usuário a titular autorizado. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Titular vizinho ou revogado não obtém extrato ou dados bancários.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Extrato publicado, selo e distribuição definitiva.
- prova minima desta task: CT3, CT16, intervalos invertidos, revogação e ISO.
- criterio de escalada: Sem partição de direitos ou comprovante aprovado, manter valor pendente.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Versionar participação e vínculo de acesso`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 4](../../../../../eventhub-financial-feature/16-implementacao/fase-04-proprietarios.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/proprietarios.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/reembolsos.md).
- caminhos candidatos: art56_server_v3/prisma/schema.prisma e src/repositories/in-prisma/.
- palavras-chave ou simbolos de busca: Owner, OwnerVenue, Participation, OwnerGrant, C27–C28.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Registrar crédito, capital e ressarcimento

- objetivo: Criar crédito quando titular pagar fornecedor em conta externa.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-018.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: OwnerEntry, Movement, Account, C06, C29–C30.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Despesa de 600 paga pelo titular e reembolso de 250 deixam crédito de 350. O custo é reconhecido uma vez e o banco só registra o ressarcimento próprio.
- definition of done: Consumir crédito com reembolso total ou parcial e compensar estorno de forma atômica. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: O custo é reconhecido uma vez e o banco só registra o ressarcimento próprio.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Extrato publicado, selo e distribuição definitiva.
- prova minima desta task: CT8, CT19, reembolso concorrente, prova ausente e replay.
- criterio de escalada: Sem partição de direitos ou comprovante aprovado, manter valor pendente.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Registrar crédito, capital e ressarcimento`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 4](../../../../../eventhub-financial-feature/16-implementacao/fase-04-proprietarios.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/proprietarios.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/reembolsos.md).
- caminhos candidatos: art56_server_v3/src/repositories/in-prisma/ e prisma/schema.prisma.
- palavras-chave ou simbolos de busca: OwnerEntry, Movement, Account, C06, C29–C30.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Exibir perfil e extrato preliminar

- objetivo: Adicionar vigência e papéis ao perfil, mostrar direitos por rubrica.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-017 FIN-018.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: OrganizationOwners.tsx, OwnerForm.tsx, OwnerEntry.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Operador vê a diferença entre ressarcimento, capital e adiantamento. Configuração retroativa exige nova revisão e explica seu alcance.
- definition of done: Abrir reembolso no crédito existente e mascarar dados de pagamento. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Configuração retroativa exige nova revisão e explica seu alcance.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Extrato publicado, selo e distribuição definitiva.
- prova minima desta task: Vitest e jornada PF/PJ com revisão de acesso e máscara.
- criterio de escalada: Sem partição de direitos ou comprovante aprovado, manter valor pendente.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Exibir perfil e extrato preliminar`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 4](../../../../../eventhub-financial-feature/16-implementacao/fase-04-proprietarios.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/proprietarios.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/reembolsos.md).
- caminhos candidatos: eventhub-vista-dashboard/src/pages/OrganizationOwners.tsx e src/components/owner/OwnerForm.tsx.
- palavras-chave ou simbolos de busca: OrganizationOwners.tsx, OwnerForm.tsx, OwnerEntry.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Conferir trilha individual

- objetivo: Homologar mudança de vigência e desembolso com titular de teste.
- cobre requisitos: `R-08`, `R-09`, `R-10`. Backlog FIN-017 FIN-018.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: OwnerGrant, Participation, Statement.
- prompt recomendado: `smart`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Abertura, créditos, liquidações e saldo final fecham por rubrica. Revogação mantém histórico e impede novas consultas pelo titular.
- definition of done: Conferir acesso por vínculo e totais do extrato antes do fechamento publicado. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend e frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Revogação mantém histórico e impede novas consultas pelo titular.
- repos tocados: `backend`, `frontend` e `docs`.
- fora de escopo desta task: Extrato publicado, selo e distribuição definitiva.
- prova minima desta task: Jornada integrada com duas organizações e dois titulares.
- criterio de escalada: Sem partição de direitos ou comprovante aprovado, manter valor pendente.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Conferir trilha individual`.
- libs obrigatorias: architecture, node, react e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 4](../../../../../eventhub-financial-feature/16-implementacao/fase-04-proprietarios.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/proprietarios.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/reembolsos.md).
- caminhos candidatos: eventhub-vista-dashboard/src/services/owner.service.ts e art56_server_v3/prisma/schema.prisma.
- palavras-chave ou simbolos de busca: OwnerGrant, Participation, Statement.
- testes provaveis: Homologação integrada, regressão e prova de isolamento.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
