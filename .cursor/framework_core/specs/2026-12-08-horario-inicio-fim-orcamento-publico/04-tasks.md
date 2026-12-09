# Tasks

## Ordem macro

1. `T-01` troca o contrato e a validacao no servidor.
2. `T-02` troca o modal e prova a pagina contra essa API.

`T-02` nao roda em paralelo: a prova no browser depende do corpo novo.

## Tasks

### T-01 - Aceitar inicio e fim no recalculo publico

- objetivo: o `PUT` publico grava os relogios escolhidos e recusa horario novo fora da faixa da casa
- cobre requisitos: `R-03`, `R-04`, `R-05`, `R-06`, `R-07`, `R-08`, `R-09`, `R-10`, `R-11`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: `transformDate`, `calcProposalAmounts`, `quoteRental`, `quoteServiceLines`, previa e `reviewKey`
- prompt recomendado: normal
- estrategia de teste: Vitest do schema, do use case e do controller
- cenarios obrigatorios:
  - 19:00-23:00 dentro de 10:00-22:00 nao entra; 19:00-22:00 grava as duas datas em wall-clock e o total
  - o par gravado fora da faixa, reenviado igual, muda o dia
  - mudar so o inicio, com a mesma duracao, zera o desconto; reenviar tudo igual mantem a %
  - fechamento 02:00 e abertura 18:00 recusam horario novo
  - fim 18:00 com inicio 19:00, minuto 15 e corpo so com `hours` nao gravam
  - aprovado, pago e fim 00:00 no dia seguinte devolvem as mensagens atuais de bloqueio
  - servico por hora acima da duracao nova nao grava e nao altera a quantidade da linha
  - `discountPercent` no corpo nao muda o desconto
- definition of done:
  - os cenarios acima passam em `npm test -- --run` no spec de `recalculate-public-proposal`
  - `project/api-endpoints.md` descreve `startHour` e `endHour` no lugar de `hours`
  - `product/02-business-rules.md#Proposal` e a linha do `PUT` em `topics/pricing-and-proposal-calculation.md` dizem que inicio e fim novos ficam na faixa da casa
  - nenhuma migration

#### Context Pack

- frente principal: backend
- superficie sensivel: sim, rota publica que grava horario e valor
- risco principal: gravar relogio fora da faixa ou aceitar o corpo antigo com `hours`
- repos tocados: `art56_server_v3`, `eventhub-docs` nas tres linhas de doc
- fora de escopo desta task: modal, opcao publicada, pernoite, schema
- prova minima desta task: o spec do use case recusa 23:00 quando a casa fecha as 22:00 e grava 19:00-22:00 no lugar do inicio antigo
- criterio de escalada: voltar para a spec se a faixa precisar cruzar a meia-noite
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `node`, `patterns`, `security`
- documentos obrigatorios:
  - `03-design.md#Contratos e dados`
  - `framework_global/framework-libs/node/references/node-express-coding-style.md`
  - `framework_global/framework-libs/security/skills/reviewing-security-sensitive-changes.md`
  - `framework_core/product/02-business-rules.md#Proposal`
  - `framework_core/topics/pricing-and-proposal-calculation.md#Onde cada caminho roda`
- caminhos candidatos: `art56_server_v3/src/use-cases/proposal/recalculate-public-proposal/`, `art56_server_v3/src/zod/proposal/recalculate-public-proposal-schema.ts`
- palavras-chave ou simbolos de busca: `startHour`, `endHour`, `openingHour`, `closingHour`, `MULTI_DAY_MESSAGE`, `unchanged`
- testes provaveis: `art56_server_v3/src/use-cases/proposal/recalculate-public-proposal/use-case-recalculate-public-proposal.spec.ts`
- nao ler por padrao: `04-tasks.md` inteiro, `01-spec.md`, modal de opcao publicada, formulario do painel

### T-02 - Selects de inicio e fim no modal publico

- objetivo: o cliente escolhe inicio e fim na faixa da casa e ve o horario e o total gravados por `T-01`
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-04`, `R-07`
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma
- reusa: `RecalculateProposalDialog`, `wallClockTime`, a lista de `generateTimeOptions`
- prompt recomendado: normal
- estrategia de teste: Vitest do helper e do modal; browser na pagina publica
- cenarios obrigatorios:
  - o modal abre com inicio e fim atuais e sem o campo "Horas de locacao"
  - casa 10:00-22:00 oferece 10:00 e 22:00 e nao oferece 09:30 nem 22:30, e mostra o texto da faixa
  - sem abertura e sem fechamento, a lista vai de 00:00 a 23:30
  - fechamento anterior a abertura mostra a mensagem de falar com a equipe e nao envia
  - o relogio gravado fora da lista continua visivel no select
  - erro 400 do servidor aparece no modal e o total da pagina permanece
  - par valido atualiza o horario e o total na pagina
- definition of done:
  - `npm test` cobre o helper e o modal nos cenarios de lista e de erro
  - `npm run build` e `npm run lint` no frontend
  - no browser, em `/proposal/:id/view`, um par dentro da faixa muda o horario mostrado e o total; um horario fora da faixa nao muda o total
  - o formulario publico de orcamento novo continua com a mesma lista, agora importada do helper

#### Context Pack

- frente principal: frontend
- superficie sensivel: sim, a pagina publica dispara a gravacao
- risco principal: a lista da tela liberar horario que `T-01` recusa, ou o contrario
- repos tocados: `eventhub-vista-dashboard`
- fora de escopo desta task: contrato do `PUT`, opcao publicada, pernoite, painel
- prova minima desta task: no link publico, trocar o fim para um horario dentro da faixa atualiza o card; 30 minutos alem do fechamento nao entram na lista
- criterio de escalada: voltar para a spec se a apresentacao publica nao trouxer `openingHour` e `closingHour`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Visao geral da solucao`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `03-design.md#Visao geral da solucao`
  - `03-design.md#Contratos e dados`
  - `framework_global/framework-libs/design/rules/06_forms_and_input_ux.md`
  - `framework_global/framework-libs/react/references/react-coding-style.md`
  - `framework_global/framework-libs/design/rules/05_component_states_and_variants.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/proposal/RecalculateProposalDialog.tsx`, `eventhub-vista-dashboard/src/components/proposal/forms/ClientPerPersonProposalForm.tsx`, `eventhub-vista-dashboard/src/pages/ProposalView.tsx`
- palavras-chave ou simbolos de busca: `Horas de locação`, `generateTimeOptions`, `openingHour`, `recalculatePublicProposal`
- testes provaveis: vitest do helper novo e do `RecalculateProposalDialog`
- nao ler por padrao: `04-tasks.md` inteiro, `01-spec.md`, `security`, use case salvo o corpo ja descrito em `03-design.md#Contratos e dados`
