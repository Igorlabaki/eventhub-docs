# State

## Snapshot

- status: `T-01` e `T-02` no codigo; prova no browser pendente
- ultima task concluida: `T-02`
- task em andamento: nenhuma
- proxima task exata: nenhuma
- prova mais recente: vitest do recálculo 17+5, helper 4, modal 5; `vite build` ok

## Delta da ultima task

- mudou: o `PUT` publico grava `startHour` e `endHour`; o modal troca "Horas de locacao" por inicio e fim na faixa da casa
- ficou pendente: abrir `/proposal/:id/view`, trocar o fim dentro da faixa e ver o card mudar
- lacunas de prova: nenhum servidor local no ar; nao enviei o recalculo para a API publicada

## Decisoes recentes

- horario novo fora da faixa retorna 400; o par ja gravado pode ser reenviado
- servico por hora acima da duracao nova nao grava e devolve a mensagem ja usada no calculo
- fechamento anterior a abertura nao vira janela noturna

## Riscos ou bloqueios

- pagina em cache que ainda manda `hours` recebe 400 ate recarregar; API e frontend sobem juntos
- a jornada no browser ainda nao foi aberta

## Memoria promovida

- topics atualizados: `topics/pricing-and-proposal-calculation.md`
- product atualizado: `product/02-business-rules.md`
- `project/api-endpoints.md` descreve `startHour` e `endHour`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: codigo das duas tasks pronto; nao esta pronto para producao
- bloqueantes: nenhum
- achados: a lista e o erro 400 estao no vitest; a gravacao na pagina publica ficou sem browser
