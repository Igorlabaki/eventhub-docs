# Tarefas · Séries, parcelas e fornecedores

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Gerar ocorrências por janela

- objetivo: Implementar série com âncora civil e exceções na janela móvel.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-010.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Series, recurringAmounts, C14–C16.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Série de dia 31 usa dia válido e retorna ao dia 31 no mês seguinte. Dois workers geram uma ocorrência por data nominal e respeitam exceção anterior.
- definition of done: Materializar por chave nominal e preservar baixas ao alterar, pausar ou encerrar. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Dois workers geram uma ocorrência por data nominal e respeitam exceção anterior.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Tributação, rateio de evento e portal.
- prova minima desta task: Propriedades de calendário, ano bissexto e parada de worker.
- criterio de escalada: Impedir geração retroativa automática e manter documentos em quarentena até inspeção.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Gerar ocorrências por janela`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 2](../../../../../eventhub-financial-feature/16-implementacao/fase-02-recorrencias.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/recorrencias.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/parcelamentos.md).
- caminhos candidatos: art56_server_v3/src/functions/expense-recurrence.ts e prisma/schema.prisma.
- palavras-chave ou simbolos de busca: Series, recurringAmounts, C14–C16.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Parcelar, pagar parcialmente e cadastrar fornecedor

- objetivo: Dividir principal com soma exata e manter centralização de fornecedores na organização.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-011 FIN-012.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Due, Settlement, Supplier, C06, C17–C18.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Em 100 reais divididos em três, o cronograma fecha 33,34 + 33,33 + 33,33. Fornecedor compartilhado expõe histórico somente dos espaços permitidos.
- definition of done: Migrar a baixa integral para integral ou parcial com limite no servidor. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Fornecedor compartilhado expõe histórico somente dos espaços permitidos.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Tributação, rateio de evento e portal.
- prova minima desta task: CT10, CT12, ISO, juros e estorno parcial.
- criterio de escalada: Impedir geração retroativa automática e manter documentos em quarentena até inspeção.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Parcelar, pagar parcialmente e cadastrar fornecedor`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 2](../../../../../eventhub-financial-feature/16-implementacao/fase-02-recorrencias.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/recorrencias.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/parcelamentos.md).
- caminhos candidatos: art56_server_v3/prisma/schema.prisma e src/repositories/in-prisma/expense-in-prisma-repository.ts.
- palavras-chave ou simbolos de busca: Due, Settlement, Supplier, C06, C17–C18.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Controlar comprovantes privados

- objetivo: Reservar objeto, verificar tipo e digest, inspecionar e autorizar download.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-013.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Evidence, S3, C19–C21.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Arquivo rejeitado fica indisponível para consulta. Revogação do acesso impede novo link mesmo após uma prévia válida.
- definition of done: Registrar quarentena, expiração de link e auditoria. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Revogação do acesso impede novo link mesmo após uma prévia válida.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Tributação, rateio de evento e portal.
- prova minima desta task: Integração autorizada de storage, arquivo incompatível e limite de tamanho.
- criterio de escalada: Impedir geração retroativa automática e manter documentos em quarentena até inspeção.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Controlar comprovantes privados`.
- libs obrigatorias: node, patterns, database, security e observability, aws.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 2](../../../../../eventhub-financial-feature/16-implementacao/fase-02-recorrencias.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/recorrencias.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/parcelamentos.md).
- caminhos candidatos: art56_server_v3/src/router/document.ts e src/services/.
- palavras-chave ou simbolos de busca: Evidence, S3, C19–C21.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Apresentar série, parcelas e comprovantes

- objetivo: Ampliar formulário com opções condicionais, alcance da mudança e prévia.
- cobre requisitos: `R-08`, `R-09`, `R-10`. Backlog FIN-010 FIN-011 FIN-012 FIN-013.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: expense-form.tsx, Series, Due, Evidence.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Gestor consegue editar uma ocorrência sem mudar as demais. Erro de comprovante mantém parcela e baixa existentes e oferece retry.
- definition of done: Exibir saldo por parcela, fornecedor e estado de inspeção. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Erro de comprovante mantém parcela e baixa existentes e oferece retry.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Tributação, rateio de evento e portal.
- prova minima desta task: Componente e jornada responsiva com status da API.
- criterio de escalada: Impedir geração retroativa automática e manter documentos em quarentena até inspeção.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Apresentar série, parcelas e comprovantes`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 2](../../../../../eventhub-financial-feature/16-implementacao/fase-02-recorrencias.md) e [regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/recorrencias.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/parcelamentos.md).
- caminhos candidatos: eventhub-vista-dashboard/src/components/expense/expense-form.tsx e src/pages/VenueExpenses.tsx.
- palavras-chave ou simbolos de busca: expense-form.tsx, Series, Due, Evidence.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
