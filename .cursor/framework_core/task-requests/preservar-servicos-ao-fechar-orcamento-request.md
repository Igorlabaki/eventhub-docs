# Solicitacao da Tarefa

## Nome sugerido da tarefa

Preservar os servicos do orcamento ao fechar o evento

## Resumo da solicitacao

O quadro "Aderencia dos servicos adicionais" mostra Limpeza em 2 de 44 orcamentos aprovados de 2026, com "sem valor registrado". Quem opera o espaco lembra que os eventos tiveram limpeza. A linha do servico precisa continuar no orcamento depois do fechamento, do pagamento e da exclusao do agendamento, e os eventos que ja perderam essa linha precisam te-la de volta quando ainda existir copia.

## Context Pack

- frente principal: backend
- superficie sensivel: sim — o mesmo `update` do orcamento grava `approved` no fechamento do evento e `amountPaid` no pagamento; a reposicao de linhas ja apagadas e escrita em producao
- camadas transversais: `security`, `database`, `patterns`
- risco principal: um conserto que so impede o apagamento daqui para a frente deixa o quadro de 2026 errado; uma reposicao que inventa servico onde nao ha copia grava historico falso
- repos tocados: `art56_server_v3/`
- fora de escopo operacional: mudar a formula da adesao ou o card; frontend; schema novo; recriar Limpeza, Recepcionista ou Seguranca num orcamento que nunca teve a linha nem copia em opcao; escrever na `main` do PlanetScale sem aprovacao nomeada
- prova minima desta execucao: teste em que atualizar so `approved` ou so `amountPaid` mantem as linhas de `proposalService` (id, valor e cortesia); a adesao desses orcamentos aprovados continua contando o servico; a prova de reposicao em producao fica para depois da aprovacao nomeada e nao entra no teste automatico
- criterio de escalada: ja e faixa `C`; promover para spec antes de codar, porque o conserto do `update` e a reposicao do historico sao passos separados e o segundo mexe em dado de producao
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `art56_server_v3/src/repositories/in-prisma/proposal-in-prisma-repository.ts` em `update` e `updateServices`; `art56_server_v3/src/use-cases/data-event/create-data-event/use-case-create-date-event.ts` no trecho que grava `approved: true`
- libs obrigatorias: `node`, `patterns`, `database`, `security`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Regras de ouro`
  - `.cursor/framework_core/topics/reports-and-kpis.md` no bloco de servicos (adesao = propostas distintas com o servico / aprovadas)
  - `.cursor/framework_core/project/active-libs.md#Libs ativas`
- caminhos candidatos: `art56_server_v3/src/use-cases/data-event/create-overnight-data-event/use-case-create-overnigth-date-event.ts`; `art56_server_v3/src/use-cases/data-event/delete-data-event/use-case-delete-data-event.ts`; `art56_server_v3/src/use-cases/payment/create-payment/use-case-create-payment.ts`; `art56_server_v3/src/use-cases/payment/update-payment/use-case-update-payment.ts`; `art56_server_v3/src/use-cases/payment/delete-payment/use-case-delete-payment.ts`; `art56_server_v3/src/use-cases/document/delete-document/use-case-delete-document.ts`; `art56_server_v3/src/use-cases/proposal/proposal-options.ts` em `confirmPublicProposalOption`; `art56_server_v3/src/functions/report-service-adherence.ts`
- palavras-chave ou simbolos de busca: `serviceIds`, `serviceLines`, `ownersToDisconnect`, `approved: true`, `amountPaid`, `proposalServices`, `selectedOptionId`, `buildServiceAdherence`
- testes provaveis: spec do repositorio ou do use case de agendar evento e de pagamento; `art56_server_v3/src/functions/report-service-adherence.spec.ts`
- nao ler por padrao: `design`, `react`, o card `ServiceAdherenceCard` alem do contrato que ja existe, specs antigas de relatorio inteiras

## Contexto informado na entrada

Pedido em chat, com o print do quadro "Aderencia dos servicos adicionais" em 2026: Limpeza 4,5% (2 de 44), Recepcionista 2,3% (1 de 44), Seguranca 2,3% (1 de 44), todas com "sem valor registrado". Quem opera lembra que os eventos tiveram limpeza. Na sequencia ficou fechado que o registro do servico tem que permanecer; nao da para aceitar o historico sem essas linhas.

Ja verificado no chat, so com leitura:

- a adesao usa orcamentos aprovados com `startDate` no ano e conta linhas de `proposalService`; linha sem `amount` entra na adesao e sai como "sem valor registrado"
- Limpeza do espaco AR756 e obrigatoria a partir de 1 convidado
- agendar evento, estadia, pagamento (criar, editar, excluir) e excluir agendamento chamam `proposalRepository.update` sem `serviceIds` nem `serviceLines`
- nesse `update`, a ausencia de `serviceIds` remove as linhas atuais de `proposalService`
- a escolha de uma opcao pelo cliente grava os servicos de novo e guarda copia em `proposal_option_set` e `proposal_option_acceptance`
- no extrato do espaco AR756 de 28/11/2026 havia 8656 linhas de servico, a maior parte sem preco, e 75 orcamentos aprovados no total; o quadro so olha os aprovados

## Problema atual

Fechar o evento, lancar ou alterar pagamento e apagar o agendamento apagam Limpeza, Recepcionista e Seguranca do orcamento. O quadro de aderencia le essa tabela e por isso mostra 2, 1 e 1 de 44. As duas linhas de Limpeza que restam nao tem valor.

## Objetivo da mudanca

Depois de fechar o evento ou lancar um pagamento, o orcamento continua com as mesmas linhas de servico, e um evento de 2026 que tinha Limpeza volta a contar na adesao quando a linha ainda puder ser recuperada.

## Escopo inicial percebido

Um comportamento do `update` do orcamento, usado por agenda e pagamento, mais a reposicao das linhas ja apagadas nos aprovados. Um repo.

## Itens incluidos neste request

- atualizar so `approved` ou so `amountPaid` nao altera `proposalService`
- a lista de servicos so muda quando a gravacao manda `serviceIds` ou `serviceLines`
- o mesmo criterio em `updateServices`
- repor, com aprovacao nomeada, as linhas dos orcamentos que ja perderam o servico e ainda tem copia na opcao escolhida ou publicada
- a adesao desses orcamentos passa a contar o servico sem mudar a formula do quadro

## Requisitos implicitos ja visiveis

- valor, quantidade, cortesia e preco negociado da linha recuperada vem da copia, nao do catalogo de hoje
- orcamento sem copia nao ganha servico inventado
- Recepcionista e Seguranca seguem a mesma regra da Limpeza
- o card do relatorio permanece; o numero muda porque o dado volta

## Casos de erro e borda ja percebidos

- fechar evento, producao, permuta ou estadia
- criar, editar ou excluir pagamento
- excluir o agendamento, que tambem grava `approved` sem a lista de servicos
- cliente confirma a opcao (as linhas sao regravadas) e depois o evento e agendado
- linha antiga sem `amount`: continua contando na adesao e segue "sem valor registrado"
- opcao publicada sem confirmacao do cliente: a copia pode existir so no JSON publicado
- orcamento aprovado sem opcao e sem linha: nao ha o que repor

## Dependencias

- aprovacao nomeada antes de qualquer escrita na `main` do PlanetScale
- a spec precisa separar o conserto do `update` da reposicao do historico

## Restricoes e cuidados

- nao mudar `amountPaid`, `approved` nem o total do orcamento ao repor servico
- nao tratar ausencia de `serviceIds` como lista vazia
- nao apagar a copia da opcao
- extrato de 28/11 e o print de 05/12 nao sao o mesmo instante; a contagem 2 de 44 e a do quadro ao vivo

## Perguntas em aberto

- Repor linha quando so existe a opcao publicada, sem aceite do cliente? Premissa: sim, usar a opcao selecionada; se nao houver selecao, usar a publicada unica; se houver varias publicadas e nenhuma selecionada, nao escolher sozinho.
- O que fazer com aprovado sem nenhuma copia? Premissa: deixar sem servico e listar esses orcamentos na spec, sem gravar linha nova.
- A reposicao entra na mesma spec ou fica bloqueada ate o conserto do `update` estar em producao? Premissa: mesma spec, task de reposicao depois do conserto, e so com aprovacao nomeada.

## Prioridade sugerida

Alta. O quadro de aderencia de 2026 mente sobre os servicos dos eventos fechados, e cada novo fechamento ou pagamento continua apagando a lista.

## Faixa sugerida para task workflow

- `C` — o `update` e compartilhado por agenda e pagamento, e a reposicao e escrita em producao com copia incompleta
- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- `B` = executar com `tasking/task-workflow-prompt-normal.md`
- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: o conserto do `update` e a reposicao do historico sao passos com risco diferente; o segundo depende de onde a copia ainda existe e exige aprovacao para escrever em producao

## Sugestao de slug da spec

- `framework_core/specs/preservar-servicos-ao-fechar-orcamento/`

## Sugestao de nome do arquivo

- `preservar-servicos-ao-fechar-orcamento-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-12-05-preservar-servicos-ao-fechar-orcamento/`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `nao se aplica` (um repo)
