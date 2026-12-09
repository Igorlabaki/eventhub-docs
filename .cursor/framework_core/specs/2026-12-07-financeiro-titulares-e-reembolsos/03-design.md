# Design · Titulares, participações e reembolsos

## Visao geral da solucao

Manter percentuais, papéis e saldos individuais explicáveis. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Versionar participação e vínculo de acesso

Manter propriedade, distribuição, responsabilidade e consulta como papéis distintos. Validar intervalos e cobertura por segmento e vincular usuário a titular autorizado. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Owner, OwnerVenue, Participation, OwnerGrant, C27–C28.
- Fatos observáveis: Mudança de 50/50 para 70/30 altera apenas o segmento vigente. Titular vizinho ou revogado não obtém extrato ou dados bancários.

### Tarefa T-02 · Registrar crédito, capital e ressarcimento

Criar crédito quando titular pagar fornecedor em conta externa. Consumir crédito com reembolso total ou parcial e compensar estorno de forma atômica. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: OwnerEntry, Movement, Account, C06, C29–C30.
- Fatos observáveis: Despesa de 600 paga pelo titular e reembolso de 250 deixam crédito de 350. O custo é reconhecido uma vez e o banco só registra o ressarcimento próprio.
- O crédito externo fica em `FinOwnerEntry` com `state` `PENDING` enquanto faltar comprovante limpo ou a partição do dia não fechar 1. A conta `EXTERNAL` não gera `Movement`. O ressarcimento gera um único `Movement` na conta do espaço.

### Tarefa T-03 · Exibir perfil e extrato preliminar

Adicionar vigência e papéis ao perfil, mostrar direitos por rubrica. Abrir reembolso no crédito existente e mascarar dados de pagamento. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: OrganizationOwners.tsx, OwnerForm.tsx, OwnerEntry.
- Fatos observáveis: Operador vê a diferença entre ressarcimento, capital e adiantamento. Configuração retroativa exige nova revisão e explica seu alcance.

### Tarefa T-04 · Conferir trilha individual

Homologar mudança de vigência e desembolso com titular de teste. Conferir acesso por vínculo e totais do extrato antes do fechamento publicado. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: OwnerGrant, Participation, Statement.
- Fatos observáveis: Abertura, créditos, liquidações e saldo final fecham por rubrica. Revogação mantém histórico e impede novas consultas pelo titular.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/proprietarios.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/reembolsos.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Registrar vigência por data e manter exceções prontas para revisão. O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Sem partição de direitos ou comprovante aprovado, manter valor pendente.

## Rollout, observabilidade e rollback

Monitorar sobreposição de vigência e diferenças de crédito individual. Suspender liquidações e acesso individual, manter fatos e créditos. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/permissions-catalog.md).
