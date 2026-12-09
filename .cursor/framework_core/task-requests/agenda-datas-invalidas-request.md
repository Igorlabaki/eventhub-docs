# Solicitacao da Tarefa

## Nome sugerido da tarefa

Corrigir eventos da Agenda ocultos por data invalida

## Resumo da solicitacao

Na Agenda do espaco, aparece o aviso vermelho "Alguns eventos tem datas invalidas e nao puderam ser exibidos." O calendario abre (dezembro na tela), mas pelo menos um evento daquele espaco foi deixado de fora da grade. A tarefa descobre quais registros falham e faz os eventos com inicio e fim utilizaveis aparecerem, sem derrubar o calendario.

## Context Pack

- frente principal: frontend (Agenda do espaco)
- superficie sensivel: nao
- camadas transversais: `design`
- risco principal: o filtro existe para o `react-big-calendar` nao quebrar com data inutilizavel; afrouxar a guarda pode derrubar a Agenda. Corrigir linha gravada em producao exige aprovacao nomeada
- repos tocados: `eventhub-vista-dashboard/`; `art56_server_v3/` so se a causa for o dado gravado, nao a leitura na tela
- fora de escopo operacional: Google Calendar (conectar, criar ou atualizar evento); novo tipo de evento; mudanca de schema; apagar eventos; reescrever a convencao wall-clock
- prova minima desta execucao: na Agenda do espaco que mostrou o aviso, o texto vermelho some quando todo evento da lista tem inicio e fim utilizaveis, e esses eventos aparecem no mes certo; um registro realmente sem data continua fora da grade, com o aviso, e a tela nao cai no "Nao foi possivel abrir a agenda."
- criterio de escalada: sobe para `spec` se a correcao exigir migration ou regravar em lote as datas de producao; sobe para divisao por repo se o conserto for no backend e no painel
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/pages/VenueSchedule.tsx` no `useMemo` de `events` / `hasInvalidEvents` e no alerta que usa `hasInvalidEvents`
- libs obrigatorias: `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Regras de ouro` (preservar wall-clock na agenda)
  - `eventhub-vista-dashboard/src/lib/wall-clock-datetime.ts` em `wallClockToCalendarDate`
- caminhos candidatos: `eventhub-vista-dashboard/src/store/dateEventStore.ts` (`fetchDateEvents`); `eventhub-vista-dashboard/src/types/dateEvent.ts`; `eventhub-vista-dashboard/src/lib/wall-clock-datetime.test.ts`
- palavras-chave ou simbolos de busca: `hasInvalidEvents`, `wallClockToCalendarDate`, `startDate`, `endDate`, `ScheduleErrorBoundary`
- testes provaveis: vitest do wall-clock e um teste do recorte que monta os eventos da Agenda; prova visual na Agenda
- nao ler por padrao: `security`, `database`, `topics/`, specs de orcamento

## Contexto informado na entrada

Print da Agenda (organizacao Goncalos Hub, espaco na sessao do usuario AR756, mes dezembro): aviso vermelho acima da grade; calendario renderizado, sem blocos visiveis na parte da tela. Pedido: consertar isso.

Ja verificado no chat, so com leitura:

- o aviso sai de `VenueSchedule.tsx` quando `hasInvalidEvents` e verdadeiro, com a lista carregada e sem `eventsError`
- `hasInvalidEvents` e `events.length !== venueEvents.length` depois de filtrar os eventos daquele `venueId`
- um evento sai da grade se falta `startDate` ou `endDate`, se `wallClockToCalendarDate` nao gera timestamp finito, ou se o fim e estritamente anterior ao inicio
- `wallClockToCalendarDate` espera ISO no estilo `2026-07-05T13:00:00.000Z` e monta `Date` local para o `react-big-calendar`
- a lista vem de `dateEventStore.fetchDateEvents` (`dateEventList`)
- nao foi lido o payload real; nao se sabe qual das tres condicoes disparou nem quantos eventos faltam

## Problema atual

A Agenda esconde parte dos eventos e mostra um aviso generico. Quem opera o espaco nao ve qual evento falhou nem por que. O calendario em si carregou; isto nao e falha de rede nem o estado "Nao foi possivel carregar os eventos da agenda."

## Objetivo da mudanca

Todo evento do espaco com inicio e fim utilizaveis aparece na Agenda no dia e horario wall-clock, e o aviso vermelho so permanece quando ainda existir registro que o calendario nao consegue posicionar.

## Escopo inicial percebido

Um ajuste na montagem dos eventos da Agenda, ou na origem da data se a leitura mostrar que o registro e que esta errado. Sem desenhar outra tela.

## Itens incluidos neste request

- apontar, no evento concreto daquele espaco, qual condicao o tirou da grade (data vazia, parse invalido ou fim anterior ao inicio)
- corrigir a causa para o evento utilizavel voltar ao mes certo, preservando wall-clock
- manter fora da grade o que continuaria quebrando o `react-big-calendar`

## Requisitos implicitos ja visiveis

- horario de evento sem conversao de fuso (`lib/wall-clock-datetime`)
- eventos validos que ja aparecem continuam no mesmo dia e hora
- o aviso some quando nao houver descarte; permanece, com o mesmo texto, se ainda houver descarte
- a Agenda nao cai no `ScheduleErrorBoundary`

## Casos de erro e borda ja percebidos

- `startDate` ou `endDate` vazio
- string que nao vira data finita
- fim estritamente anterior ao inicio (pernoite gravado no mesmo dia, por exemplo 22:00 ate 02:00, e o caso mais plausivel, ainda nao confirmado no payload)
- inicio igual ao fim hoje passa (`end < start` e estrito) e deve continuar passando
- o aviso vale para a lista inteira do espaco, nao so para o mes visivel

## Dependencias

- Agenda autenticada no localhost para ver o `dateEventList` do espaco do print

## Restricoes e cuidados

- nao afrouxar o filtro antes de nomear o evento e a condicao
- nao gravar, apagar ou "corrigir" data em producao sem aprovacao nomeada
- nao tratar conexao com Google Calendar nesta tarefa

## Perguntas em aberto

- Qual condicao descarta o evento? Premissa: a execucao le o `dateEventList` do espaco do print e corrige a causa encontrada; nao assume pernoite sem ver o par `startDate`/`endDate`.
- Se o fim estiver gravado antes do inicio, emendar o fim para o dia seguinte na tela? Premissa: nao. Nao inventar dia seguinte na Agenda; ou o dado de origem e corrigido com aprovacao, ou o registro continua oculto.
- O aviso deve listar o titulo do evento? Premissa: nao nesta tarefa. O objetivo e o evento utilizavel voltar a aparecer.

## Prioridade sugerida

Media. A Agenda abre, mas esconde evento sem dizer qual.

## Faixa sugerida para task workflow

- `B` — a tela e um filtro, mas a causa ainda nao foi confirmada no payload e pode ser dado gravado
- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- `B` = executar com `tasking/task-workflow-prompt-normal.md`
- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `nao`
- motivo: um aviso e um filtro na Agenda; vira spec so se a correcao for regravar datas em lote

## Sugestao de slug da spec

- `framework_core/specs/agenda-datas-invalidas/`, apenas se a escalada para spec acontecer

## Sugestao de nome do arquivo

- `agenda-datas-invalidas-request.md`

## Resultado da execucao

Leitura na `main` (papel reader), em 2026-12-05. A AR756, da organizacao Goncalos Hub, tem 166 eventos. So um falha o filtro da Agenda: fim estritamente anterior ao inicio.

- id: `cmb83xo8y0000egg5251mg18r`
- titulo: `adsadsa`
- tipo: `OTHER`
- inicio: `2025-05-14 18:34`
- fim: `2025-04-30 19:34`

Os outros 165 passam. O aviso vermelho descreve esse registro. Nao e pernoite no mesmo dia e nao e falha de parse. O formulario atual da Agenda so oferece minutos `:00` e `:30` e ja recusa dia final anterior ao inicial; esta linha nao nasce por esse formulario.

Nenhuma linha foi gravada na primeira passada. Em 2026-12-05 o usuario pediu para apagar essa data errada. Removidos na `main` (papel writer): a notificacao ligada a esse id (1 linha) e o `dataEvent` `cmb83xo8y0000egg5251mg18r` (1 linha). Sem proposta e sem Google Calendar. O filtro da tela permanece.

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar` — recarregar a Agenda da AR756 e confirmar que o aviso vermelho sumiu
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `nao se aplica`
