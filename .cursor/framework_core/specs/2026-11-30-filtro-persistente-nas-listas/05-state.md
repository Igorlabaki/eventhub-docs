# State — Segurar o filtro ao voltar para a lista

## Snapshot

- status: `T-01` a `T-05` no codigo; L2, sem review
- ultima task concluida: `T-05`
- task em andamento: nenhuma
- proxima task exata: nenhuma; o proximo passo humano e `fw:review` + `entrega`
- prova mais recente: vitest 32 nos arquivos da spec; `tsc --noEmit` ok

## Delta da ultima task

- mudou: listas publicas e widgets leem `useListFilterState`; nome, e-mail e rascunho de formulario continuam em `useState`
- ficou pendente: review de entrega
- lacunas de prova: browser fora do gate; o primeiro paint de `GuestList` no vitest e o skeleton, entao o input visivel foi provado em `EventFilterList` e `data-table`

## Decisoes recentes

- chave `pathname::listId`, sem query, sem `persist` e sem storage
- `permissoes-organizacao` saiu do inventario: o componente importa `FilterList` e nao renderiza busca
- `contratos-pagina` guarda aba e `searchQuery`; a busca visivel de cada aba continua no `FilterList`
- faixa aplicada usa `null` no lugar de `undefined` para caber no snapshot

## Riscos ou bloqueios

- nenhum bloqueio
- reidratacao de orcamentos so zera a pagina se o termo commitado mudar

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote executado; nao esta pronto para producao
- bloqueantes: nenhum
- achados: nome e WhatsApp ficam so na memoria da aba; visao geral e relatorio nao entram no store
