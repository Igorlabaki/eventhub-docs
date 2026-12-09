# Tarefas · Indicadores, orçamento e relatórios

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Agregar indicadores e orçamento

- objetivo: Ler fontes deduplicadas e aplicar competência, caixa ou previsão por indicador.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-024.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Budget, Movement, Allocation, C41, GET reports.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Atraso usa saldo e vencimento e margem usa receita entregue positiva. Ausência de data ou denominador devolve indisponível ou marca cobertura, sem trocar por zero.
- definition of done: Versionar metas, calcular comparação e ligar totais às linhas de origem. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Ausência de data ou denominador devolve indisponível ou marca cobertura, sem trocar por zero.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Sincronização bancária e previsão de enquadramento fiscal.
- prova minima desta task: Reconciliação por indicador, orçamento e carga com cardinalidade assimétrica.
- criterio de escalada: Sem denominador confiável a métrica fica indisponível.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Agregar indicadores e orçamento`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 7](../../../../../eventhub-financial-feature/16-implementacao/fase-07-relatorios.md) e [regra principal](../../../../../eventhub-financial-feature/12-relatorios/indicadores.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: art56_server_v3/src/use-cases/venue/reports/ e src/functions/report-ads.ts.
- palavras-chave ou simbolos de busca: Budget, Movement, Allocation, C41, GET reports.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Apresentar análises e comparação

- objetivo: Usar filtros persistentes, gráficos com tabela equivalente e acesso às origens.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-024.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: VenueReports.tsx, FinancialBalanceReport.tsx, GET reports.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Mudança de período preserva as dimensões aplicáveis e atualiza totais. Leitor de tela alcança os mesmos valores e ações do gráfico.
- definition of done: Indicar corte, regime, pendências e indisponibilidade por denominador. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Leitor de tela alcança os mesmos valores e ações do gráfico.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Sincronização bancária e previsão de enquadramento fiscal.
- prova minima desta task: Vitest, acessibilidade e jornada com comparação mensal.
- criterio de escalada: Sem denominador confiável a métrica fica indisponível.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Apresentar análises e comparação`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 7](../../../../../eventhub-financial-feature/16-implementacao/fase-07-relatorios.md) e [regra principal](../../../../../eventhub-financial-feature/12-relatorios/indicadores.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: eventhub-vista-dashboard/src/pages/VenueReports.tsx e src/components/reports/FinancialBalanceReport.tsx.
- palavras-chave ou simbolos de busca: VenueReports.tsx, FinancialBalanceReport.tsx, GET reports.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Gerar arquivos privados e reproduzíveis

- objetivo: Criar CSV, XLSX e PDF com filtros autorizados e comprovação de corte.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-025.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Operation, Statement, C42, C51.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Arquivo e tela fecham os mesmos totais para o mesmo corte. Revogação bloqueia download e dados textuais não viram fórmulas em planilha.
- definition of done: Autorizar exportação na fila e no download, validar formato e texto de entrada. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Revogação bloqueia download e dados textuais não viram fórmulas em planilha.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Sincronização bancária e previsão de enquadramento fiscal.
- prova minima desta task: Contrato de formatos, volume, revogação e conteúdo seguro.
- criterio de escalada: Sem denominador confiável a métrica fica indisponível.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Gerar arquivos privados e reproduzíveis`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 7](../../../../../eventhub-financial-feature/16-implementacao/fase-07-relatorios.md) e [regra principal](../../../../../eventhub-financial-feature/12-relatorios/indicadores.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: art56_server_v3/src/services/ e eventhub-vista-dashboard/src/services/.
- palavras-chave ou simbolos de busca: Operation, Statement, C42, C51.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Homologar agregados e arquivos

- objetivo: Reconstruir relatórios a partir das fontes e medir comportamento em carga.
- cobre requisitos: `R-08`, `R-09`, `R-10`. Backlog FIN-024 FIN-025.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Metric, sourceIds, report-ads, revisão.
- prompt recomendado: `smart`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Totais podem ser reproduzidos a partir da origem e dos filtros. Consultas de outro espaço e exportações de escopo revogado são negadas.
- definition of done: Comparar resultado, extrato e pacote do mesmo corte. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend e frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Consultas de outro espaço e exportações de escopo revogado são negadas.
- repos tocados: `backend`, `frontend` e `docs`.
- fora de escopo desta task: Sincronização bancária e previsão de enquadramento fiscal.
- prova minima desta task: LOAD, ISO e reconciliação de tela, CSV e extrato.
- criterio de escalada: Sem denominador confiável a métrica fica indisponível.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Homologar agregados e arquivos`.
- libs obrigatorias: architecture, node, react e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 7](../../../../../eventhub-financial-feature/16-implementacao/fase-07-relatorios.md) e [regra principal](../../../../../eventhub-financial-feature/12-relatorios/indicadores.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md).
- caminhos candidatos: eventhub-financial-feature/12-relatorios/indicadores.md e 15-testes/casos-de-teste.md.
- palavras-chave ou simbolos de busca: Metric, sourceIds, report-ads, revisão.
- testes provaveis: Homologação integrada, regressão e prova de isolamento.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
