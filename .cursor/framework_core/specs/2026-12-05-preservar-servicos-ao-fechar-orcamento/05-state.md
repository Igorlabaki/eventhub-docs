# State — preservar os servicos ao fechar o orcamento

## Snapshot

- status: `T-01` a `T-03` executadas no codigo e na leitura; nada publicado e nada gravado na `main`
- ultima task concluida: `T-03`
- task em andamento: nenhuma
- proxima task exata: nenhuma; escrita na `main` so se o pedido nomear a aprovacao, e hoje o plano seco nao tem linha para gravar
- prova mais recente: vitest 6 em `proposal-service-sync.spec.ts`, 5 em `report-service-adherence.spec.ts`, 9 em `restore-proposal-services.spec.ts`; `pscale sql` com `--role reader` na `main`

## Delta da ultima task

- mudou: `update` e `updateServices` preservam `proposalService` quando a lista nao vem; plano puro de reposicao; frase em `topics/reports-and-kpis.md`
- ficou pendente: publicar o backend; os 42 aprovados de 2026 sem linha continuam sem copia
- lacunas de prova: browser do quadro; a `main` nao foi alterada

## Decisoes recentes

- ausencia de `serviceIds` preserva; `[]` ainda limpa
- sem aprovacao nomeada no pedido, `T-03` parou no plano seco
- plano seco: 0 insercoes, 0 completacoes, 2 orcamentos pulados por varias opcoes, 44 aprovados de 2026 sem copia

## Riscos ou bloqueios

- o quadro de 2026 nao muda ate existir outra fonte para os 42; a spec proibe inventar a linha
- fechamento novo so deixa de apagar depois que este backend estiver publicado

## Memoria promovida

- topics atualizados: `topics/reports-and-kpis.md` (update parcial nao apaga `proposalService`)
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote executado; reposicao na `main` nao rodou e nao tinha linha a gravar
- bloqueantes: nenhum de codigo; escrita exige aprovacao nomeada e, neste dado, nao ha copia
- achados: os 44 aprovados de 2026 nao tem opcao publicada
