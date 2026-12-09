# Design · Indicadores, orçamento e relatórios

## Visao geral da solucao

Entregar análise por regime, orçamento e arquivos reconciliáveis. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Agregar indicadores e orçamento

Ler fontes deduplicadas e aplicar competência, caixa ou previsão por indicador. Versionar metas, calcular comparação e ligar totais às linhas de origem. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: `src/finance/analysis.ts`, `analysis-flow.ts`, C41 `POST /budgets`, `GET /reports/analysis`.
- Fatos observáveis: Atraso usa saldo e vencimento e margem usa receita entregue positiva. Ausência de data ou denominador devolve indisponível ou marca cobertura, sem trocar por zero.

### Tarefa T-02 · Apresentar análises e comparação

Usar filtros persistentes, gráficos com tabela equivalente e acesso às origens. Indicar corte, regime, pendências e indisponibilidade por denominador. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: VenueReports.tsx, FinancialBalanceReport.tsx, GET reports.
- Fatos observáveis: Mudança de período preserva as dimensões aplicáveis e atualiza totais. Leitor de tela alcança os mesmos valores e ações do gráfico.

### Tarefa T-03 · Gerar arquivos privados e reproduzíveis

Criar CSV, XLSX e PDF com filtros autorizados e comprovação de corte. Autorizar exportação na fila e no download, validar formato e texto de entrada. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: `FinExport`, C42 `POST /exports` (202), C51 `POST /exports/:id/download`.
- Fatos observáveis: Arquivo e tela fecham os mesmos totais para o mesmo corte. Revogação bloqueia download e dados textuais não viram fórmulas em planilha.

### Tarefa T-04 · Homologar agregados e arquivos

Reconstruir relatórios a partir das fontes e medir comportamento em carga. Comparar resultado, extrato e pacote do mesmo corte. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Metric, sourceIds, report-ads, revisão.
- Fatos observáveis: Totais podem ser reproduzidos a partir da origem e dos filtros. Consultas de outro espaço e exportações de escopo revogado são negadas.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/12-relatorios/indicadores.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Priorizar despesas, fluxo, resultado e prestação de contas, sinalizar cobertura. O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Sem denominador confiável a métrica fica indisponível.

## Rollout, observabilidade e rollback

Medir latência, cobertura, fila e consistência entre tela e arquivo. Suspender projeções e downloads novos, preservar consultas de origem. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/reports-and-kpis.md).
