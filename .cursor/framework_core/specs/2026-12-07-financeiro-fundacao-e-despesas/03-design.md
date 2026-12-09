# Design · Fundação financeira e Despesas

## Visao geral da solucao

Entregar uma agenda de despesas simples por espaço. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Fundar escopo, trilha e migração

Vincular organização e espaço em todas as operações, com registro de intenção e auditoria. Expandir tabelas aditivas da agenda, sem importar `expense` e sem escrever nas tabelas preservadas. As tabelas novas não têm chave para proposta, pagamento, proprietário ou permissão, e não guardam `legacyId`. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Bill, Due, Operation, Audit, relationMode, C13, C48.
- Fatos observáveis: Trocar espaço no path, corpo ou cursor provoca negação consistente. Duas passagens preservam a contagem de proposta, pagamento, proprietário, vínculo e permissão. Nenhuma linha de `expense` vira baixa.

### Tarefa T-02 · Cadastrar e corrigir obrigações

Separar previsto, reconhecido, vencimento e categoria. Publicidade nova exige canal. O relatório deixa de somar as linhas antigas de `expense`. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Expense, FinCategory, report-ads, C01–C05, C09, C12.
- Fatos observáveis: Duas despesas de mesmo nome são aceitas com origens distintas. Publicidade nova exige canal e o relatório deixa de somar `expense` antigo.

### Tarefa T-03 · Registrar baixa integral e estorno

Gravar movimento, baixa e auditoria sob o mesmo controle de versão. Expor exigível, saldo, ajustes e situação até a data de corte. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Settlement, Movement, Account, Adjustment, C06–C08, C10.
- Fatos observáveis: Duas quitações concorrentes aceitam apenas uma e o retry idêntico retorna a mesma baixa. Estorno restaurado recompõe o aberto e respeita período protegido.

### Tarefa T-04 · Entregar agenda e ações de despesas

Manter rota e layout atuais, incluir filtros, totais e atalho de baixa. Usar Query para dados remotos e escopo completo, com simulação de lote. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: VenueExpenses.tsx, expenseStore.ts, C11, GET reports/expenses.
- Fatos observáveis: Cards e lista retornam valores do mesmo recorte e mostram atraso e parcial quando aplicável. Troca rápida de espaço refaz o cache sem exibir consultas do espaço anterior.

### Tarefa T-05 · Conferir comparação e retorno

Homologar um espaço com a agenda vazia. Publicidade lê a agenda nova. As contagens preservadas permanecem iguais. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: VIEW_VENUE_EXPENSES, EDIT_VENUE_EXPENSES, report-ads.
- Fatos observáveis: A agenda nova explica o próprio saldo pelas baixas nela cadastradas. Desligar a escrita no piloto mantém essas baixas em leitura segura, sem alterar as tabelas preservadas.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/pagamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Em 07/12/2026 a agenda nasce vazia e as tabelas que não são despesa permanecem. Ver [D-10](../../project/project-decisions.md). O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Bloquear a entrega se a contagem de proposta, pagamento, proprietário, vínculo ou permissão mudar, ou se o relatório de despesa ainda ler `expense`.

## Rollout, observabilidade e rollback

Monitorar divergência, replay e latência por espaço. Congelar escritas novas e manter leitura compatível com o corte. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/reports-and-kpis.md).
