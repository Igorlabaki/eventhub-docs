# Tarefas · Descoberta e decisões financeiras

## Ordem macro

`T-01` → `T-02`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Inventariar origem e qualidade

- objetivo: Mapear Expense, Payment, ProposalCost e OwnerVenue por escopo e unidade.
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-04`. Backlog FIN-001 FIN-002.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: coleta de evidências estáticas e preparação do roteiro com o gestor.
- reusa: Expense, Payment, ProposalToProposalCost, OwnerVenue.
- prompt recomendado: `normal`
- estrategia de teste: revisar evidências e percorrer os casos em mesa.
- cenarios obrigatorios: Inventário identifica versões, consumidores, fontes e diferenças de centavos por campo. Uma despesa com data e sem prova permanece pendente de quitação.
- definition of done: Definir chaves de reconciliação e fila de exceções antes de qualquer conversão. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: docs.
- superficie sensivel: documental, usar dados sintéticos ou amostras autorizadas.
- risco principal: Uma despesa com data e sem prova permanece pendente de quitação.
- repos tocados: `docs`.
- fora de escopo desta task: Alteração de runtime, banco e consulta à produção.
- prova minima desta task: Revisão de código e ensaio de reconciliação sintética.
- criterio de escalada: Sem confirmação, adiar o corte e registrar diferenças entre versões.
- nivel de autonomia: `L1`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Inventariar origem e qualidade`.
- libs obrigatorias: architecture.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 0](../../../../../eventhub-financial-feature/16-implementacao/fase-00-descoberta.md) e [regra principal](../../../../../eventhub-financial-feature/01-diagnostico-atual/mapa-de-arquivos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md).
- caminhos candidatos: art56_server_v3/prisma/schema.prisma, art56_server_v3/src/router/expense.ts, eventhub-vista-dashboard/src/pages/VenueExpenses.tsx.
- palavras-chave ou simbolos de busca: Expense, Payment, ProposalToProposalCost, OwnerVenue.
- testes provaveis: Revisão de fontes e execução manual de cenários hipotéticos.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Validar fluxo e decisões

- objetivo: Revisar com o gestor cadastro, agenda, papéis e retorno ao legado.
- cobre requisitos: `R-05`, `R-06`, `R-07`, `R-08`. Backlog FIN-003.
- depende de: `T-01`.
- pode rodar em paralelo com: coleta de evidências estáticas e preparação do roteiro com o gestor.
- reusa: OwnerVenue, VIEW_VENUE_EXPENSES, EDIT_VENUE_EXPENSES.
- prompt recomendado: `smart`
- estrategia de teste: revisar evidências e percorrer os casos em mesa.
- cenarios obrigatorios: Gestor consegue percorrer cadastro, baixa e correção no protótipo. Políticas de distribuição e fiscal sem aprovação permanecem pendentes nas fases pertinentes.
- definition of done: Registrar estado, responsável e critério de desbloqueio de cada decisão. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: docs.
- superficie sensivel: documental, usar dados sintéticos ou amostras autorizadas.
- risco principal: Políticas de distribuição e fiscal sem aprovação permanecem pendentes nas fases pertinentes.
- repos tocados: `docs`.
- fora de escopo desta task: Alteração de runtime, banco e consulta à produção.
- prova minima desta task: Sessão guiada e registro de decisões, com CT8 e CT15 em papel.
- criterio de escalada: Sem confirmação, adiar o corte e registrar diferenças entre versões.
- nivel de autonomia: `L1`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Validar fluxo e decisões`.
- libs obrigatorias: architecture.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 0](../../../../../eventhub-financial-feature/16-implementacao/fase-00-descoberta.md) e [regra principal](../../../../../eventhub-financial-feature/01-diagnostico-atual/mapa-de-arquivos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md).
- caminhos candidatos: eventhub-financial-feature/00-visao-geral/decisoes-pendentes.md e 06-ux-ui/wireframes-desktop.md.
- palavras-chave ou simbolos de busca: OwnerVenue, VIEW_VENUE_EXPENSES, EDIT_VENUE_EXPENSES.
- testes provaveis: Revisão de fontes e execução manual de cenários hipotéticos.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
