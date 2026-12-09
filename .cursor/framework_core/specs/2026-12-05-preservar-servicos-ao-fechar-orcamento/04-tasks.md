# Tasks — preservar os servicos ao fechar o orcamento

## Ordem macro

1. `T-01` para o `update` parar de apagar.
2. `T-02` para o plano de reposicao, ainda sem banco de producao.
3. `T-03` le a `main`, mostra o plano seco e so grava com aprovacao nomeada.

Nenhuma task roda em paralelo. Um repo.

## Tasks

### T-01 - Preservar proposalService quando a lista nao vem

- objetivo: `update` e `updateServices` sem `serviceIds` e sem `serviceLines` gravam o resto do payload e deixam as linhas como estao
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-04`, `R-05`, `R-06`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: `buildServiceAdherence` e o ramo que ja substitui a lista quando `serviceLines` vem
- prompt recomendado: `normal`
- estrategia de teste: unitario da funcao pura de sync; o spec de adesao continua verde sem mudar formula
- cenarios obrigatorios:
  - sem `serviceIds` e sem `serviceLines`, o plano nao tem connect nem disconnect
  - `serviceIds: []` remove todos os ids atuais
  - `serviceIds` com um id novo e outro que ja existe: conecta o novo e remove o que ficou de fora
  - `serviceLines` presente substitui, mesmo com `serviceIds` junto
  - chamada so com `approved: true` ou so com `amountPaid` nao inclui `proposalServices` no `update` do Prisma
- definition of done:
  - os dois metodos do repositorio usam o plano
  - os cenarios acima passam em vitest
  - `report-service-adherence.spec.ts` passa sem alteracao de formula
  - `topics/reports-and-kpis.md`, na regra de servicos, ganha uma frase: update parcial do orcamento nao apaga `proposalService`
  - agenda, pagamento e documento nao passam a enviar `serviceIds`

#### Context Pack

- frente principal: backend
- superficie sensivel: sim — o mesmo metodo grava `amountPaid`
- risco principal: tratar `[]` como ausencia e impedir a operadora de limpar a lista de proposito
- repos tocados: `art56_server_v3`
- fora de escopo desta task: reposicao de historico, schema, frontend, escrita na `main`
- prova minima desta task: vitest do plano de sync com os cinco cenarios, e o spec de adesao verde
- criterio de escalada: se algum chamador precisar passar a lista para nao apagar, parar; a decisao e o repositorio ignorar a ausencia
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados` e `03-design.md#Decisoes arquiteturais importantes`
- libs obrigatorias: `framework-libs/patterns/rules/06_senior_engineering_concepts.md` na linha de idempotencia; `framework-libs/security/index.md#Quando esta lib e obrigatoria`
- documentos obrigatorios: `topics/reports-and-kpis.md` no paragrafo de servicos; `01-spec.md#Criterios de aceite` (`R-01` a `R-06`)
- caminhos candidatos: `art56_server_v3/src/repositories/in-prisma/proposal-in-prisma-repository.ts`; `art56_server_v3/src/use-cases/data-event/create-data-event/use-case-create-date-event.ts`; `art56_server_v3/src/use-cases/payment/create-payment/use-case-create-payment.ts`
- palavras-chave ou simbolos de busca: `ownersToDisconnect`, `serviceIds`, `serviceLines`, `amountPaid`
- testes provaveis: spec novo ao lado da funcao de sync; `art56_server_v3/src/functions/report-service-adherence.spec.ts`
- nao ler por padrao: `04-tasks.md` inteiro, card de aderencia, `design`

### T-02 - Plano puro de reposicao a partir da opcao

- objetivo: dada a copia da opcao, as linhas atuais e o catalogo, devolver insercoes, completacoes e pulados, sem escrever no banco
- cobre requisitos: `R-07`, `R-08`, `R-09`, `R-10`, `R-11`
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma
- reusa: a forma das linhas em `confirmPublicProposalOption` (`serviceId`, `amount`, `unitPrice`, `quantity`, `pricingType`, `courtesyQuantity`)
- prompt recomendado: `smart`
- estrategia de teste: unitario do plano, sem Prisma e sem PlanetScale
- cenarios obrigatorios:
  - selecionada: usa o aceite da `publishedRevision`; sem esse aceite, usa a publicada com o mesmo id
  - sem selecao e uma publicada: usa essa
  - varias publicadas sem selecao, ou sem opcao: nada a gravar e o orcamento pulado
  - servico ausente no orcamento entra; servico que ja tem `amount` nao entra de novo
  - linha sem `amount` e copia com numero: completa, sem segunda linha
  - `serviceId` fora do catalogo: pulado
  - o mesmo plano aplicado sobre o resultado nao pede nova insercao
- definition of done:
  - funcao pura coberta pelos cenarios
  - nenhuma chamada de escrita
  - preco copiado da opcao, nao do catalogo

#### Context Pack

- frente principal: backend
- superficie sensivel: nao — nao grava pagamento nem producao
- risco principal: escolher a opcao errada quando ha varias
- repos tocados: `art56_server_v3`
- fora de escopo desta task: aplicar na `main`, mudar `update`, frontend
- prova minima desta task: vitest com os sete cenarios do plano
- criterio de escalada: se a forma do JSON da opcao nao bater com o aceite lido no codigo, registrar o campo real em `02-clarify.md` e parar
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `framework-libs/patterns/rules/06_senior_engineering_concepts.md#idempotencia`
- documentos obrigatorios: `02-clarify.md#Premissas assumidas`; `01-spec.md#Criterios de aceite` (`R-07` a `R-11`)
- caminhos candidatos: `art56_server_v3/src/use-cases/proposal/proposal-options.ts` em `confirmPublicProposalOption` e no tipo do snapshot
- palavras-chave ou simbolos de busca: `selectedOptionId`, `publishedRevision`, `snapshot`, `serviceId`, `amount`
- testes provaveis: spec novo da funcao de reposicao
- nao ler por padrao: `security`, pagamento, card de aderencia, `04-tasks.md` inteiro

### T-03 - Plano seco e escrita na main com aprovacao

- objetivo: ler os orcamentos com copia, mostrar quantas linhas seriam inseridas ou completadas e, so com aprovacao nomeada no pedido, gravar isso na `main`
- cobre requisitos: `R-12`, e confirma `R-07` a `R-11` no dado real
- depende de: `T-02`
- pode rodar em paralelo com: nenhuma
- reusa: o plano de `T-02`; uma transacao Prisma por orcamento, sem mexer em `approved`, `amountPaid` ou `totalAmount`
- prompt recomendado: `normal`
- estrategia de teste: o vitest de `T-02` ja prova o plano; esta task prova o plano seco lido da `main` com papel de leitura. A escrita nao tem teste automatico contra producao
- cenarios obrigatorios:
  - plano seco separa inserir, completar e pular
  - sem a frase de aprovacao nomeada no pedido, a task termina no plano seco e nao escreve
  - com a aprovacao, cada orcamento do plano e uma transacao que nao altera totais
  - rodar de novo depois da escrita nao pede as mesmas insercoes
- definition of done:
  - o plano seco foi mostrado (contagens e ids de orcamento, sem nome de cliente)
  - a `main` so mudou se o pedido nomeou a aprovacao
  - nenhum `totalAmount` ou `amountPaid` foi reescrito

#### Context Pack

- frente principal: backend
- superficie sensivel: sim — escrita em producao no mesmo banco dos pagamentos
- risco principal: gravar servico a mais, ou gravar sem a aprovacao
- repos tocados: `art56_server_v3`
- fora de escopo desta task: schema, deploy request, frontend, inventar linha sem copia
- prova minima desta task: contagens do plano seco com papel de leitura; se houver escrita, uma leitura depois mostra as linhas e os mesmos `totalAmount`
- criterio de escalada: credencial sem papel de leitura, ou pedido de escrita sem aprovacao nomeada: parar e mostrar o que falta
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Rollout, observabilidade e rollback`
- libs obrigatorias: `framework-libs/database/index.md#Backup, restore ou disaster recovery`; `framework-libs/security/index.md#Quando esta lib e obrigatoria`
- documentos obrigatorios: `topics/data-and-migrations.md#Regras`; `02-clarify.md#Itens bloqueantes`; `project/planetscale.md#Permissoes do agente`
- caminhos candidatos: a funcao de `T-02`; `art56_server_v3/src/repositories/in-prisma/proposal-in-prisma-repository.ts`
- palavras-chave ou simbolos de busca: `pscale sql`, `approved`, `selectedOptionId`, `proposalService`
- testes provaveis: spec de `T-02`; leitura de volta na `main` com papel `reader`
- nao ler por padrao: `design`, frontend, migration, `04-tasks.md` inteiro
