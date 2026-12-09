# Design · Descoberta e decisões financeiras

## Visao geral da solucao

Estabelecer o recorte verificável do MVP e seus critérios de corte. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Inventariar origem e qualidade

Mapear Expense, Payment, ProposalCost e OwnerVenue por escopo e unidade. Definir chaves de reconciliação e fila de exceções antes de qualquer conversão. Registrar evidências por caminho, versão, semântica confirmada e lacuna.

- Pistas no código: Expense, Payment, ProposalToProposalCost, OwnerVenue.
- Fatos observáveis: Inventário identifica versões, consumidores, fontes e diferenças de centavos por campo. Uma despesa com data e sem prova permanece pendente de quitação.

### Tarefa T-02 · Validar fluxo e decisões

Revisar com o gestor cadastro, agenda, papéis e retorno ao legado. Registrar estado, responsável e critério de desbloqueio de cada decisão. Registrar evidências por caminho, versão, semântica confirmada e lacuna.

- Pistas no código: OwnerVenue, VIEW_VENUE_EXPENSES, EDIT_VENUE_EXPENSES.
- Fatos observáveis: Gestor consegue percorrer cadastro, baixa e correção no protótipo. Políticas de distribuição e fiscal sem aprovação permanecem pendentes nas fases pertinentes.

## Reuso previsto

Usar mapa do workspace, inventário de API e decisões locais como linhas de base.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/01-diagnostico-atual/mapa-de-arquivos.md) e [regra complementar](../../../../../eventhub-financial-feature/08-banco-de-dados/estrategia-de-migracao.md). Comparar a semântica dos campos existentes com o domínio proposto e anotar incertezas no parecer.

## Falhas, casos de borda e invariantes

Registrar hipóteses refutadas e exemplos de linha pendente, sem alterar fontes. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Em 07/12/2026 as despesas históricas ficam de fora e os demais registros permanecem. Ver [D-10](../../project/project-decisions.md). O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Sem confirmação, adiar o corte e registrar diferenças entre versões.

## Rollout, observabilidade e rollback

Auditoria documental e protótipo com gestor. Registrar lacunas e corrigir a proposta antes do piloto. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/delivery-and-known-gaps.md).
