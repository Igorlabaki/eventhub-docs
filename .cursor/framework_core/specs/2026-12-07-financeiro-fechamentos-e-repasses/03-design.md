# Design · Fechamentos, extratos e repasses

## Visao geral da solucao

Selar mês, publicar extratos próprios e registrar repasses comprovados. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Prévia, selo e reabertura

Compor corte com fontes, saldos conciliados, reservas, vigência e bloqueios. Recalcular digest sob lock, validar segundo ator e preservar revisão anterior. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Closing, Operation, C37–C39, C50.
- Fatos observáveis: Mês negativo bloqueia distribuição mesmo com saldo bancário positivo. O selo concorrente com edição retorna uma revisão íntegra ou conflito.
- Corte mensal: receita das entregas, custo das obrigações em aberto e guia com origem `guide` ou `tax`, menos a reserva do mês. Banco vem da conferência manual. Direito novo só nasce no selo, com aprovação de outro usuário. Repasse exige `payoutPolicy=approved`.

### Tarefa T-02 · Constituir direito e liquidar repasse

Gerar extrato por titular e registrar crédito de distribuição uma vez. Aplicar saldo remanescente, teto de caixa e aprovação no momento da transferência confirmada. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Statement, OwnerEntry, C40, GET mine.
- Fatos observáveis: Direito de 2000 e repasse de 750 deixam 1250 em aberto. Pagamento não reduz resultado operacional e tentativa de excedente é rejeitada.

### Tarefa T-03 · Publicar jornada de fechamento

Oferecer prévia, revisão, aprovação e selo com explicação dos bloqueios. Devolver extrato autorizado e confirmar pagamentos parciais com prova. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: OrganizationOwners.tsx, Closing, Statement.
- Fatos observáveis: Gestor distingue resultado, banco e limite na mesma revisão. Titular abre somente seu extrato e alterações de permissão invalidam acesso.

### Tarefa T-04 · Homologar ciclo e correção

Reproduzir um mês com custos, guia, reserva, reembolso e repasse. Comparar o selo original e sucessor com diferenças explicadas. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Closing, digest, OwnerEntry, Audit.
- Fatos observáveis: Banco de 5850 após repasse explica 5150 de direitos, 200 de ressarcimento e 500 de reserva. Nova execução não duplica direito e preserva a revisão publicada.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/fechamentos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/repasses.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Exigir revisão independente e registrar ajustes por versão sucessora. O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Manter repasse bloqueado onde a política aplicável não estiver aprovada.

## Rollout, observabilidade e rollback

Monitorar divergências, reaberturas e tentativas de consumo de aprovação. Congelar novos selos e pagamentos, preservar versões disponíveis. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/auth-and-security.md).
