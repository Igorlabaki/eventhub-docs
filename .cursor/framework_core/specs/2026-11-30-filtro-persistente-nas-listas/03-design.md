# Design — Segurar o filtro ao voltar para a lista

## Visao geral da solucao

Um store Zustand na memoria guarda o recorte de cada lista. A tela le esse recorte ao montar e grava a cada mudanca. Desmontar a tela deixa de apagar o filtro. Recarregar a aba apaga, porque o store nasce de novo.

Passada transversal:

- topologia, fronteira ou fluxo entre partes: nao; continua no frontend, sem contrato novo
- dados persistidos: nao; nada de schema, indice ou migration
- interface: sim, sem tela nova; os controles que ja existem voltam preenchidos
- producao: sim, junto do frontend; nao ha sinal, dashboard nem alerta novo
- fluxo sensivel: sim no valor (nome e WhatsApp), nao no destino; o valor nao sai da memoria da aba e nao entra em log
- conceito senior (idempotencia, retry, concorrencia, fila, cache): nao; nao e cache de leitura remota

## Componentes e modulos impactados

- `eventhub-vista-dashboard/src/store/listFilterStore.ts`: store novo
- `eventhub-vista-dashboard/src/hooks/useListFilterState.ts`: gancho que as telas usam no lugar do `useState` do filtro
- `FilterList` e as barras do inventario abaixo

O gancho recebe `listId` e os defaults. A chave e `` `${pathname}::${listId}` ``, sem a query. So entra valor escalar (`string`, `number`, `boolean` ou `null`). Campo ausente num snapshot antigo cai no default; o resto restaurado fica.

`set` substitui o snapshot inteiro, no formato de `useState` (valor ou funcao). Defaults so valem quando a chave ainda nao existe. Gravamos tambem o termo ja commitado, nao so o texto do input, para a primeira busca da volta nao partir vazia.

## Reuso previsto

- `FilterList` passa a usar o gancho. Quem ja usa `FilterList` ganha a volta de graca, desde que o `listId` seja unico no `pathname`.
- Barras proprias trocam o grupo de `useState` do filtro pelo mesmo gancho. O atraso antes da API fica na tela.
- `AnimatedFormSwitcher` nao muda. O buraco que ele nao cobre e o skeleton de `isLoading`, e o store cobre esse remonte.

## Contratos e dados

Nenhum contrato HTTP. O store nao e server state. A query da lista continua como esta; so o parametro restaurado chega na busca que ja existia.

Snapshot de orcamentos: `searchInput`, `searchTerm`, `whatsappInput`, `whatsappTerm`, `selectedYear`, `selectedMonth`, `selectedDay`, `statusFilter`, `createdWithinDays`, `minAmountInput`, `maxAmountInput`, `minAmount`, `maxAmount`, `page`, `sortBy`, `sortDir`. Nao entram `selectedProposal`, `showForm` nem `amountError`. O efeito que ja commita o valor reavalia o erro.

Snapshot de eventos: `searchInput`, `searchTerm`, `selectedYear`, `selectedMonth`, `selectedDay`, `amountFloorCommit`, `page`, `sortBy`, `sortDir`.

## Inventario

`listId` de cada `FilterList`: `pessoas`, `despesas`, `espacos`, `proprietarios`, `organizacoes`, `regras`, `caracteristicas`, `textos`, `servicos`, `perguntas`, `usuarios-organizacao`, `permissoes-espaco`, `imagens`, `metas`, `contratos`, `clausulas`, `anexos`. `permissoes-organizacao` saiu: `OrganizationPermissionsList` importa `FilterList` e nao renderiza busca.

Barras proprias: `orcamentos` (`VenueBudgets`), `eventos` (`VenueEvents`), `contatos` (busca, categoria, pagina e aba), `notificacoes`, `parceiros` (`SendSuppliers`), `contratos-pagina` (busca e aba de `OrganizationContracts`, sem duplicar o `FilterList` interno), `permissoes-email`, `link-tree`, `redes`.

Widgets: `GuestList` `convidados`, `WorkerList` `colaboradores`, `ScheduleList` `programacao`, `data-table`, `user-list`, `OwnersManager`, `EventFilterList`, `SearchFilterListByQueries`. Cada um recebe um `listId` estavel.

## Falhas, casos de borda e invariantes

- Invariante: nada de `sessionStorage`, `localStorage` ou `persist`.
- Invariante: a chave nao usa a query.
- Duas listas no mesmo caminho exigem `listId` diferente. Clausulas e contratos da organizacao estao nesse caso.
- Reidratar com o termo commitado igual ao restaurado nao chama `setPage(1)`. O codigo de orcamentos ja compara antes de zerar a pagina; a troca para o gancho nao pode perder essa comparacao.
- `changeMonth` e `changeYear` continuam chamando `resetAmount` e gravando a faixa vazia.
- Valor de faixa invalido nao e gravado como `minAmount`/`maxAmount` aplicado. O input pode restaurar, o commitado so restaura se ja era valido.
- `sliderDraft` de eventos nao entra no snapshot. Restaura o piso commitado.

## Decisoes arquiteturais importantes

- Usamos Zustand sem `persist` porque filtro de lista e estado de experiencia, nao leitura remota. Descartamos `sessionStorage`: terceiro canal e copia de nome/WhatsApp no disco da aba. Descartamos a URL: o menu nao carrega query e a query ja tem outro dono. Descartamos enfiar o filtro nos stores de dominio: o `FilterList` cruza dominios e um store so de recorte evita espalhar view state em trinta stores.
- Nao ha excecao nova em `project-decisions.md`. A pendencia "React Query versus Zustand" continua pendente; esta feature nao a fecha.
- Reload zera. E o mesmo limite dos stores atuais. Quem precisar do filtro depois do reload fica para outra spec.

## Riscos e mitigacoes

- Vazar filtro entre espacos: a chave inclui o `pathname`, que ja tem o id.
- Pagina voltar para 1: teste de reidratacao em orcamentos com pagina maior que 1 e o mesmo termo.
- Snapshot crescer com campo que nao e filtro: o inventario trava o que entra. Formulario fica de fora.

## Rollout, observabilidade e rollback

Sai no deploy do frontend, sem flag. Nao ha metrica nova. Rollback e reverter o store e o uso do gancho; a lista volta a nascer vazia, que e o comportamento de hoje.

## Estrategia de validacao

Vitest do store e do gancho com `MemoryRouter` em dois `pathname`. Vitest de `FilterList` desmontando e montando. Vitest de orcamentos para pagina, troca de mes e faixa invalida. As outras telas provam que o input controlado le o snapshot, sem browser obrigatorio nesta spec. Browser logado fica como prova manual depois, fora do gate desta spec.

## Fontes

- `project/frontend-map.md#Estado e dados`
- `project/active-libs.md#Variantes locais`
- `project/agent-entrypoint.md#Regras de ouro`
- `topics/frontend-application.md` (coexistencia React Query e Zustand)
- `framework-libs/react/rules/03_data_fetching_and_server_state.md#Quando uma store ainda faz sentido`
- `framework-libs/design/index.md#Tabelas, listas e dashboards` (sem tela nova; a leitura parou no indice)
- `framework-libs/security/index.md` (PII no valor do filtro; a leitura parou no indice porque o valor nao sera gravado)
- `framework-libs/patterns/index.md#Quando esta lib e obrigatoria` (nao e cache distribuido; `rules/06` nao se aplica)
