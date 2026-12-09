# Design · Resultado financeiro por evento

## Visao geral da solucao

Explicar contratado, recebido, aberto e margem por proposta confirmada. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Vincular custos realizados ao previsto

Ratear a compra entre propostas, datas, custos, centros e titulares. `MANUAL` exige soma exata. `EQUAL`, `RATE`, `REVENUE` e `COUNT` repartem o módulo em centavos, truncam e entregam o resto aos maiores resíduos, com desempate pelo destino em ordem crescente. Cada chamada grava uma revisão nova; a anterior permanece e só a vigente entra na conta.

O plano guarda o previsto. O realizado é a soma da revisão vigente das compras já reconhecidas daquele custo. Previsão não entra. Uma compra nova no mesmo custo soma uma vez, e repetir a revisão não duplica. O valor de `ProposalCost` não é somado de novo. Base de peso ou de receita igual a zero recusa o cálculo e pede rateio manual. Proposta, data, custo, centro e titular de outro espaço são recusados.

- Tabelas: `fin_center`, `fin_allocation`, `fin_cost_plan`. Rotas autenticadas `POST /centers`, `POST /bills/:id/allocate` e `POST /events/:id/plans`.
- Fatos observáveis: 100000 centavos em três destinos iguais fecham 33334+33333+33333, e o menor destino fica com o centavo. Duas compras reconhecidas de 40000 e 70000 num plano de 100000 deixam realizado 110000.

### Tarefa T-02 · Registrar entrega, recebimentos e devoluções

A entrega é versionada. A revisão precisa ser a anterior mais um; a primeira revisão fica como contratado e a última como reconhecido. Datas da previsão não criam outro contrato: a soma dos vencimentos tem de fechar o saldo a receber (contratado menos o líquido já recebido), senão a API recusa. Revisões antigas da previsão permanecem como marcos.

O recebimento espelha o pagamento uma vez por `paymentId` e tipo. O mesmo corpo devolve o movimento já gravado. O mesmo par com valor, dia ou conta diferentes responde conflito: a mesma origem repetiu um pedido diferente. A devolução não pode passar do líquido recebido e não apaga o custo já reconhecido. O cancelamento acrescenta uma revisão `CANCELLED`; o reconhecido passa a ser a multa, ou zero, e o contratado original permanece.

- Tabelas: `fin_delivery`, `fin_event_receipt`, `fin_forecast`. Rotas autenticadas `POST /events/:id/recognize`, `/receipts`, `/forecast` e `/cancel`.
- Fatos observáveis: duas datas e uma remarcação mantêm um contratado. No recorte do CT13, recebimento 200000, devolução 150000 e custo 20000 deixam o caixa em 30000, a margem em 30000 e o contratado no valor original. O replay do mesmo token não cria outra linha. `use-case-create-payment.ts` não foi alterado.

### Tarefa T-03 · Explicar o financeiro da proposta

`GET /events/:id/explain` devolve a visão já calculada no servidor: contratado, reconhecido, recebido, bruto, devolvido, saldo, custo, margem, cobertura, texto, datas da previsão vigente, marcos e linhas de origem. O painel só formata esses centavos. Não soma no navegador.

Sem entrega, o texto é “Falta a entrega reconhecida. O saldo e a cobertura nao fecham.” Com recebimento parcial, “Recebimento parcial. Saldo a receber {n}.” Com saldo e nenhuma baixa, “Ha saldo a receber e nenhuma baixa.”

- Superfície: `ProposalFinancePanel` na ficha da proposta, quando o usuário tem `FIN_READ` ou `VIEW_VENUE_EXPENSES`. A lista de eventos do espaço avisa que datas do mesmo evento não criam outro contratado.
- Fatos observáveis: o HTML do painel mostra o texto do servidor e não contém um total recalculado. A jornada autenticada no navegador não foi aberta.

### Tarefa T-04 · Reconciliar proposta de teste

Contratado e recebido seguem campos separados. A resposta marca `legacySeparate: true` e não mistura `Proposal.amountPaid`. Datas civis viajam como `YYYY-MM-DD`.

`FIN_READ` vê as linhas de caixa, inclusive o id do pagamento. `VIEW_VENUE_EXPENSES` vê o custo e o contratado, com recebido, bruto, devolvido, saldo, margem, datas e marcos vazios ou nulos, e sem id de pagamento. O texto desse acesso não traz o valor do caixa. Nenhuma das duas permissões responde 403. Rateio cujo custo é de outro espaço não entra nas linhas.

- Fatos observáveis: o teste da proposta sintética mantém as contagens de proposta, pagamento, titular, vínculo, permissão e despesa. A criação legada de pagamento não foi alterada.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/eventos.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/rateios.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Começar por proposta. Usar datas como dimensão opcional de custo. O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Decidir agrupamento antes de homologar propostas com vários eventos independentes.

## Rollout, observabilidade e rollback

Monitorar diferenças entre Payment, espelho e agregado legado. Desligar projeção nova e consultar fontes originais lado a lado. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/pricing-and-proposal-calculation.md).
