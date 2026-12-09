# Tarefas · Integrações, importação e conciliação

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Importar arquivo por prévia e confirmação

- objetivo: Validar formato, mapeamento, escopo, tamanho e dados em quarentena.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-026.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: BankLine, Operation, C43–C44.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Reimportar o mesmo extrato com nome diferente não duplica linhas confirmadas. Alteração após prévia exige nova revisão e linhas inválidas ficam explicadas.
- definition of done: Congelar digest e deduplicar por conta, origem e chave externa. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Alteração após prévia exige nova revisão e linhas inválidas ficam explicadas.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Lançamento automático sem revisão e obrigação de migrar a arquitetura principal.
- prova minima desta task: Arquivo repetido, formato inválido, falha após commit e retry.
- criterio de escalada: Sem cobertura, evidência ou versão válida, manter conferência manual.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Importar arquivo por prévia e confirmação`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 8](../../../../../eventhub-financial-feature/16-implementacao/fase-08-integracoes.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/receita-federal-github.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: art56_server_v3/src/services/ e prisma/schema.prisma.
- palavras-chave ou simbolos de busca: BankLine, Operation, C43–C44.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Conciliar banco e caixa

- objetivo: Permitir vínculos parciais e desfazer com auditoria.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-027.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: BankLine, MatchLine, Movement, C45–C46.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Duas linhas de 40 e 60 conciliam movimento de 100. Terceiro vínculo excedente é rejeitado e desfazer mantém histórico.
- definition of done: Checar saldos dos dois lados e manter explicação de taxa ou diferença. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Terceiro vínculo excedente é rejeitado e desfazer mantém histórico.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Lançamento automático sem revisão e obrigação de migrar a arquitetura principal.
- prova minima desta task: BANK, concorrência, sinais incompatíveis e ordem de chegada.
- criterio de escalada: Sem cobertura, evidência ou versão válida, manter conferência manual.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Conciliar banco e caixa`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 8](../../../../../eventhub-financial-feature/16-implementacao/fase-08-integracoes.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/receita-federal-github.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: art56_server_v3/src/repositories/in-prisma/ e prisma/schema.prisma.
- palavras-chave ou simbolos de busca: BankLine, MatchLine, Movement, C45–C46.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Entregar fila de revisão

- objetivo: Mostrar colunas, duplicatas, rejeições e saldo residual.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-026 FIN-027.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: services/, Operation, BankLine, MatchLine.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Usuário chega da linha do extrato ao movimento e ao título de origem. Cancelamento de prévia e falha de leitura mantêm a lista anterior recuperável.
- definition of done: Confirmar seleção explícita e explicar diferenças de conciliação. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Cancelamento de prévia e falha de leitura mantêm a lista anterior recuperável.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Lançamento automático sem revisão e obrigação de migrar a arquitetura principal.
- prova minima desta task: Jornada de importação, candidatos, confirmação e reversão.
- criterio de escalada: Sem cobertura, evidência ou versão válida, manter conferência manual.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Entregar fila de revisão`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 8](../../../../../eventhub-financial-feature/16-implementacao/fase-08-integracoes.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/receita-federal-github.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: eventhub-vista-dashboard/src/services/ e src/pages/VenueReports.tsx.
- palavras-chave ou simbolos de busca: services/, Operation, BankLine, MatchLine.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Homologar cálculo externo e contingência

- objetivo: Fixar artefato, tabelas e contrato por regime, comparar por item em sombra.
- cobre requisitos: `R-08`, `R-09`, `R-10`. Backlog FIN-028.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Provision, Operation, calculadora RTC, C34, C47.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Resultado incompleto mesmo com HTTP 200 fica pendente. Timeout ou versão vencida mantém histórico e permite cálculo manual aprovado.
- definition of done: Encaminhar erros transitórios a fila idempotente e falhas de cobertura à revisão. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Timeout ou versão vencida mantém histórico e permite cálculo manual aprovado.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Lançamento automático sem revisão e obrigação de migrar a arquitetura principal.
- prova minima desta task: Contrato de versão, operação não coberta, retorno manual e replay.
- criterio de escalada: Sem cobertura, evidência ou versão válida, manter conferência manual.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Homologar cálculo externo e contingência`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 8](../../../../../eventhub-financial-feature/16-implementacao/fase-08-integracoes.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/receita-federal-github.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: art56_server_v3/src/services/ e eventhub-financial-feature/05-tributacao/receita-federal-github.md.
- palavras-chave ou simbolos de busca: Provision, Operation, calculadora RTC, C34, C47.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
