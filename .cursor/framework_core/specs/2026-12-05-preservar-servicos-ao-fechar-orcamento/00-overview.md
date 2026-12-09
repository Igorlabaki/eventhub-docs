# Preservar os servicos ao fechar o orcamento

## Identificacao

- nome da feature: manter as linhas de servico do orcamento no fechamento, no pagamento e na exclusao do agendamento, e repor as que ja foram apagadas quando ainda existe copia da opcao
- slug: `preservar-servicos-ao-fechar-orcamento`
- status: `T-01` a `T-03` no codigo e na leitura; `main` nao foi alterada
- origem: `task-requests/preservar-servicos-ao-fechar-orcamento-request.md`
- owner: nao definido

## Objetivo rapido

- problema que resolve: fechar o evento ou lancar pagamento apaga `proposalService`, e o quadro de aderencia de 2026 mostra Limpeza em 2 de 44
- resultado esperado: esses fluxos deixam as linhas no lugar; orcamento com copia da opcao recupera o servico que sumiu, sem mudar totais nem a formula do quadro

## Contexto base

- requests relacionados: `task-requests/preservar-servicos-ao-fechar-orcamento-request.md`
- topics relacionados: `topics/reports-and-kpis.md` (adesao); `topics/data-and-migrations.md` (escrita na `main` so com aprovacao nomeada); `topics/backend-api.md` (escrita multipla)
- ADRs relacionados: nenhum

## Estado atual da feature

- fase atual: lote local concluido; publicar o backend ainda e passo humano
- task em andamento: nenhuma
- proxima task recomendada: nenhuma no `04-tasks.md`

## Observacoes

- restricoes: um repo (`art56_server_v3`); sem schema novo; sem escrita na `main` ate aprovacao nomeada
- riscos principais: repor servico que a operadora tirou de proposito; inventar linha onde nao ha copia
