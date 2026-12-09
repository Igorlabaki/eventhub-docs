# Design — preservar os servicos ao fechar o orcamento

## Visao geral da solucao

O defeito esta em `proposalRepository.update` e `updateServices`: sem `serviceIds`, `!services?.includes(id)` vale para toda linha atual e o `deleteMany` esvazia `proposalService`. A correcao mora no repositorio, nao em cada chamador. Agenda e pagamento continuam enviando so `approved` ou `amountPaid`.

A reposicao e uma funcao pura que escolhe a copia e devolve o que inserir ou completar. Outra funcao aplica esse plano, um orcamento por vez. A `main` so e escrita em `T-03`, com aprovacao nomeada.

## Passada transversal

- Topologia ou fronteira nova: nao. O `update` continua no repositorio; nao ha ADR.
- Dado persistido: sim, repor linhas em `proposalService`. Sem schema, indice ou migration.
- Interface: nao. O card de aderencia permanece.
- Producao: sim. Sem metrica nova. O sinal e o plano seco e, depois da escrita, o quadro.
- Fluxo sensivel: sim. O mesmo `update` grava `amountPaid`. A reposicao nao altera valor pago nem total. Nao ha rota nova.
- Conceito senior: idempotencia (`patterns/rules/06`). Repetir a reposicao nao duplica `serviceId`. Sem fila, retry, cache ou lock. Cada orcamento e uma transacao.

## Componentes e modulos impactados

- `art56_server_v3/src/functions/`: plano puro de sync (`serviceIds` ausente, array ou `serviceLines`) e plano puro de reposicao.
- `art56_server_v3/src/repositories/in-prisma/proposal-in-prisma-repository.ts`: `update` e `updateServices` consultam o plano e omitem `proposalServices` quando o plano diz para preservar.
- Leitura de `proposal_option_set` (`published`, `selectedOptionId`, `publishedRevision`) e `proposal_option_acceptance` (`snapshot`, `optionId`, `revision`).
- `topics/reports-and-kpis.md`: uma frase na regra de servicos.

## Reuso previsto

- `buildServiceAdherence` nao muda.
- `confirmPublicProposalOption` nao muda: ja regrava as linhas dentro da transacao da escolha.
- Chamadores de agenda, pagamento e documento nao ganham `serviceIds`.

## Contratos e dados

Sync, nos dois metodos:

- sem `serviceIds` e sem `serviceLines`: nao tocar `proposalServices`
- `serviceLines` presente: substituir a lista, como hoje, inclusive array vazio
- so `serviceIds`: conectar os que faltam e remover os que nao estao; `[]` remove todas
- os dois presentes: `serviceLines` ganha, como o `return` antecipado de hoje

Copia, nesta ordem:

1. `selectedOptionId` preenchido: aceite cuja `optionId` e essa e cuja `revision` e a `publishedRevision`; se nao houver, a entrada de `published` com `input.id` igual
2. sem selecao e `published` com uma opcao: essa opcao
3. sem isso: plano vazio e o orcamento na lista de pulados

Campos copiados da linha da opcao: `serviceId`, `pricingType`, `unitPrice`, `quantity`, `courtesyQuantity`, `amount`, `negotiatedPrice` quando vier. Nome, foto e descricao ficam no `Service`.

Plano por `serviceId`:

- nenhuma linha no orcamento: inserir as linhas da copia (duas linhas do mesmo id entram as duas)
- alguma linha com `amount` numerico: nao mexer nesse id
- linhas so com `amount` nulo e a copia com `amount` numerico: completar a primeira linha e nao inserir outra
- `serviceId` ausente no catalogo do espaco: pular

A aplicacao, por orcamento, usa `prisma.$transaction` e nao altera outras colunas de `proposal`.

## Falhas, casos de borda e invariantes

- Ausencia de lista nao e lista vazia.
- Inserir nao recalcula `totalAmount`. O total do fechamento ja foi gravado; a linha volta para a adesao.
- Orcamento sem opcao continua sem servico.
- Linha sem copia e sem `amount` permanece.
- Segundo run do mesmo plano nao gera `create`.

## Decisoes arquiteturais importantes

- Corrigir no repositorio, nao nos use cases. Os use cases estao certos em nao reenviar a lista; o repositorio interpretava o silencio como apagar.
- Funcao pura para o plano, testavel sem banco. O repositorio so aplica.
- Nao criar `@@unique(proposalId, serviceId)`. A adesao ja admite o mesmo servico duas vezes na proposta, e a spec de relatorio conta uma proposta e soma as linhas.
- Alternativa descartada: so repor quando `proposalServices` esta vazio. Perde o caso das duas linhas sem valor que ja restam.
- Alternativa descartada: endpoint autenticado de reparo. E operacao única, com aprovacao nomeada, nao produto.

## Riscos e mitigacoes

- Recolocar servico que a operadora removeu e deixou outros: o plano insere ausentes. Mitigacao: o plano seco lista os ids antes da escrita.
- Copia desatualizada em relacao ao que foi vendido: e o que sobrou depois do apagamento. Nao ha outra fonte no banco.
- Escrita parcial: uma transacao por orcamento.

## Rollout, observabilidade e rollback

- `T-01` pode ir a producao sozinha. A partir dai o fechamento para de apagar.
- `T-03` imprime o plano seco com papel de leitura. A escrita na `main` espera aprovacao nomeada no pedido que dispara a task.
- Rollback do codigo: reverter o commit do `update`. Rollback dos dados repostos: nao automatico; por isso o plano seco vem antes. Nao apagar de novo as linhas repostas como "rollback".

## Estrategia de validacao

- Unitario do plano de sync: ausencia preserva, `[]` limpa, `serviceLines` substitui.
- Unitario do plano de reposicao: os cinco casos de `R-07` a `R-11`.
- `report-service-adherence.spec.ts` permanece verde, sem editar a formula.
- `T-03`: contagens do plano seco. Escrita na `main` fora desse teste.

## Fontes que fecharam a solucao

- `topics/reports-and-kpis.md`: adesao = linhas que ainda existem em `proposalService`
- `topics/data-and-migrations.md`: SQL de escrita na `main` exige aprovacao nomeada
- `patterns/rules/06_senior_engineering_concepts.md`: repetir a reposicao nao repete o efeito
- `proposal-in-prisma-repository.ts`: o `deleteMany` no ramo sem `serviceLines`
- `proposal-options.ts`: a copia em `published` e no `snapshot` do aceite
