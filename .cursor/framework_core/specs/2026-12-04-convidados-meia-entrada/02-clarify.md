# Clarify — Convidados que pagam meia na locação

## Perguntas criticas

Nenhuma em aberto. As quatro perguntas do request fecharam com premissa e a execução segue por elas.

## Respostas confirmadas

- O pedido é um input a mais, ao lado de **Convidados isentos**, no formulário do painel visto no chat.
- A isenção já existe só em `PER_PERSON` e `PER_PERSON_HOUR` e a locação usa `convidados − isentos` (`proposal-amounts.ts`).
- Serviços, lotação e o rótulo `R$ / pessoa` do Total usam o total de convidados, não os pagantes.
- O link já mostra pagantes e isentos; o formulário público de captação não tem o campo de isenção.

## Requisitos implicitos confirmados

- Meia é desconto da locação, não de serviço. A spec de isenção já separou as duas contas.
- Proposta antiga não pode mudar de preço ao ganhar a coluna.
- Erro fica no campo e o valor digitado permanece.

## Premissas assumidas

- Rótulo **Convidados meia**. Se o nome comercial for outro, só o label muda; a coluna `halfGuestCount` permanece.
- Meia entra na hora extra quando a tarifa nasce da base por pessoa. Se a hora extra tiver de ignorar a meia, `R-03` está errado e a base da hora extra precisa de um multiplicador próprio.
- Opções guardam `halfGuestCount` como guardam `exemptGuestCount`. Se a meia for só da proposta ativa, a opção publicada perde a quantidade ao trocar de opção.
- A coluna não sobe para a `main` nesta spec. Se a prova exigir o banco de produção, isso é deploy request com aprovação nomeada, fora das tasks.

## Perguntas de erro e borda ainda abertas

- Meio centavo na base. Premissa: multiplicar em `Float` como o resto do pipeline, sem `round` novo. Risco: um total com fração de centavo diferente do que o caixa espera. A execução não inventa arredondamento.

## Itens bloqueantes

Nenhum.

## O que pode seguir mesmo com lacunas

`T-01` pode implementar a conta, a coluna no Prisma e o contrato sem esperar o deploy na `main` e sem esperar um rótulo diferente de **Convidados meia**.
