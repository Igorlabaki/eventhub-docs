# Tasks — Segurar o filtro ao voltar para a lista

## Ordem macro

1. `T-01` cria o store e o gancho.
2. `T-02` liga o `FilterList`. Pode seguir em paralelo com `T-03` depois de `T-01`.
3. `T-03` liga orcamentos e eventos.
4. `T-04` liga as barras proprias do painel. Pode seguir em paralelo com `T-03` e `T-05`.
5. `T-05` liga listas publicas e widgets. Pode seguir em paralelo com `T-04`.

## Tasks

### T-01 - Store e gancho do filtro

- objetivo: guardar e devolver o recorte da lista na memoria da aba
- cobre requisitos: `R-01`, `R-07`, `R-08`, `R-10`, `R-13`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: Zustand `create` puro, como os stores em `src/store/`
- prompt recomendado: smart
- estrategia de teste: vitest do store e do gancho com `MemoryRouter`
- cenarios obrigatorios: chave ausente devolve o default; gravar e ler de volta; dois `listId` no mesmo caminho; dois `pathname`; campo novo ausente no snapshot cai no default; reload simulado com store novo volta ao default; o teste nao encontra `sessionStorage` nem `localStorage`
- definition of done: store e gancho exportados; vitest verde; nenhum `persist`

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao; o valor nao e gravado em storage nem logado
- risco principal: chave com a query, ou default novo sobrescrevendo snapshot
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: ligar telas, URL, `sessionStorage`
- prova minima desta task: vitest cobre os cenarios obrigatorios
- criterio de escalada: se a implementacao precisar de `persist` ou storage do browser, parar e voltar a `03-design.md#Decisoes arquiteturais importantes`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Componentes e modulos impactados`
- libs obrigatorias: `react`
- documentos obrigatorios:
  - `03-design.md#Decisoes arquiteturais importantes`
  - `framework-libs/react/rules/03_data_fetching_and_server_state.md#Quando uma store ainda faz sentido`
  - `.cursor/framework_core/project/frontend-map.md#Estado e dados`
- caminhos candidatos: `eventhub-vista-dashboard/src/store/venueStore.ts` (exemplo de `create` puro)
- palavras-chave ou simbolos de busca: `create(`, `useListFilterState`, `pathname`
- testes provaveis: `eventhub-vista-dashboard/src/store/listFilterStore.test.ts`, `eventhub-vista-dashboard/src/hooks/useListFilterState.test.ts`
- nao ler por padrao: `01-spec.md`, `04-tasks.md`, `security`, backend

### T-02 - FilterList

- objetivo: a busca compartilhada sobrevive ao desmonte
- cobre requisitos: `R-02`, `R-05`, `R-07`
- depende de: `T-01`
- pode rodar em paralelo com: `T-03`, `T-04`, `T-05`
- reusa: `useListFilterState`
- prompt recomendado: normal
- estrategia de teste: vitest de `FilterList` dentro de um router; um caller com dois `listId` no mesmo caminho
- cenarios obrigatorios: digitar, desmontar, montar e ver o texto; apagar deixa vazio; dois `listId` nao compartilham texto; cada caller do inventario de `FilterList` passa o `listId` indicado
- definition of done: `FilterList` nao usa `useState` para a busca; callers atualizados; vitest verde

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: `listId` repetido em Clausulas e Contratos
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: barras que nao usam `FilterList`
- prova minima desta task: vitest do desmonte e da lista de `listId`
- criterio de escalada: se um caller tiver duas buscas visiveis alem do `FilterList`, nao duplicar; registrar e deixar a busca propria para `T-04`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Inventario`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `03-design.md#Reuso previsto`
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `framework-libs/design/rules/07_data_display_and_dashboards.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/filterList.tsx`; `eventhub-vista-dashboard/src/components/contract/clauses/clause-list.tsx`; `eventhub-vista-dashboard/src/components/contract/contracts/contract-list.tsx`
- palavras-chave ou simbolos de busca: `FilterList`, `listId`
- testes provaveis: `eventhub-vista-dashboard/src/components/filterList.test.tsx`
- nao ler por padrao: `01-spec.md`, `security`, backend

### T-03 - Orcamentos e eventos

- objetivo: a volta na lista de orcamentos e na de eventos devolve o recorte inteiro
- cobre requisitos: `R-03`, `R-04`, `R-06`, `R-09`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`, `T-04`, `T-05`
- reusa: `useListFilterState`; a comparacao que ja evita `setPage(1)` quando o termo nao mudou
- prompt recomendado: normal
- estrategia de teste: vitest do estado inicial restaurado e dos efeitos de pagina, mes e faixa
- cenarios obrigatorios: snapshot de orcamentos restaura pagina maior que 1 sem zerar; troca de mes zera minimo e maximo; faixa invalida nao vira valor aplicado; eventos restauram piso commitado sem o rascunho do slider; nome e WhatsApp nao aparecem em chamada de storage
- definition of done: os campos do snapshot em `03-design.md#Contratos e dados` saem do `useState` solto; vitest verde

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao; nome e WhatsApp continuam so em memoria, como hoje
- risco principal: o efeito de 300 ms zerar a pagina na reidratacao
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: abrir o orcamento na mesma aba; `ProposalTable` segue em nova aba
- prova minima desta task: vitest dos cenarios obrigatorios nas duas paginas
- criterio de escalada: se a pagina nao der para provar sem montar a pagina inteira, extrair o trecho do filtro em vez de alargar a task
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `react`
- documentos obrigatorios:
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `eventhub-vista-dashboard/src/pages/VenueBudgets.tsx` no bloco dos `useState` de filtro e em `commitAmounts` / `changeMonth`
  - `eventhub-vista-dashboard/src/pages/VenueEvents.tsx` no bloco equivalente
- caminhos candidatos: `eventhub-vista-dashboard/src/lib/budget-amount-range.ts`
- palavras-chave ou simbolos de busca: `setPage(1)`, `resetAmount`, `amountFloorCommit`
- testes provaveis: teste novo ao lado de `VenueBudgets` ou do gancho, cobrindo a reidratacao desses snapshots
- nao ler por padrao: `01-spec.md`, `security`, backend

### T-04 - Barras proprias do painel

- objetivo: contatos, notificacoes, parceiros, contratos da organizacao, permissoes, link tree e redes voltam com o filtro
- cobre requisitos: `R-11`, `R-12`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`, `T-03`, `T-05`
- reusa: `useListFilterState` e os `listId` de `03-design.md#Inventario`
- prompt recomendado: normal
- estrategia de teste: vitest por tela, ou um teste de snapshot por `listId`, mostrando o input restaurado depois de desmontar
- cenarios obrigatorios: contatos restauram busca, categoria, pagina e aba; contratos da organizacao restauram a aba e a busca da pagina sem segundo campo para a mesma lista; apagar a busca grava vazio; visao geral e relatorio nao ganham esse store
- definition of done: cada barra do inventario de painel usa o gancho; vitest verde

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: persistir a busca duas vezes, no `FilterList` e no input da pagina
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: `FilterList`, orcamentos, eventos, listas publicas
- prova minima desta task: vitest dos cenarios obrigatorios
- criterio de escalada: se uma tela misturar filtro e rascunho de formulario no mesmo estado, persistir so o filtro
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Inventario`
- libs obrigatorias: `react`
- documentos obrigatorios:
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `02-clarify.md#Premissas assumidas`
  - `eventhub-vista-dashboard/src/pages/VenueContacts.tsx` nos estados de busca, categoria, pagina e aba
- caminhos candidatos: `eventhub-vista-dashboard/src/pages/VenueNotifications.tsx`; `eventhub-vista-dashboard/src/pages/SendSuppliers.tsx`; `eventhub-vista-dashboard/src/pages/OrganizationContracts.tsx`; `eventhub-vista-dashboard/src/pages/OrganizationPermissionsv2.tsx`; `eventhub-vista-dashboard/src/pages/VenueLinkTree.tsx`; `eventhub-vista-dashboard/src/components/venue/VenueLinkEditor.tsx`
- palavras-chave ou simbolos de busca: `searchInput`, `searchQuery`, `searchEmail`, `activeTab`
- testes provaveis: teste ao lado de cada pagina tocada, no mesmo estilo dos vitest de pagina ja existentes
- nao ler por padrao: `01-spec.md`, `security`, backend

### T-05 - Listas publicas e widgets

- objetivo: convidados, colaboradores, programacao e os widgets de busca tambem restauram o texto
- cobre requisitos: `R-11`, `R-12`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`, `T-03`, `T-04`
- reusa: `useListFilterState`
- prompt recomendado: normal
- estrategia de teste: vitest do input de uma lista publica e de um widget, desmontar e montar
- cenarios obrigatorios: `GuestList` restaura `search` e nao restaura nome nem e-mail do formulario; o mesmo para colaborador e programacao; `data-table`, `user-list`, `OwnersManager`, `EventFilterList` e `SearchFilterListByQueries` leem o gancho
- definition of done: esses componentes nao guardam a busca em `useState` solto; vitest verde; formulario de inclusao continua volatil

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: guardar o rascunho de nome e e-mail junto com a busca
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: painel de orcamentos, eventos e as barras de `T-04`
- prova minima desta task: vitest dos cenarios obrigatorios
- criterio de escalada: se um widget nao tiver como montar sem a pagina inteira, testar o gancho com o `listId` desse widget e a leitura do value no componente
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Inventario`
- libs obrigatorias: `react`
- documentos obrigatorios:
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `01-spec.md#Fora de escopo`
  - `eventhub-vista-dashboard/src/pages/GuestList.tsx` no `useState` de `search`, `name` e `email`
- caminhos candidatos: `eventhub-vista-dashboard/src/pages/WorkerList.tsx`; `eventhub-vista-dashboard/src/pages/ScheduleList.tsx`; `eventhub-vista-dashboard/src/components/ui/data-table.tsx`; `eventhub-vista-dashboard/src/components/ui/user-list.tsx`; `eventhub-vista-dashboard/src/components/owner/OwnersManager.tsx`; `eventhub-vista-dashboard/src/components/events/EventFilterList.tsx`; `eventhub-vista-dashboard/src/components/SearchFilterListByQueries.tsx`
- palavras-chave ou simbolos de busca: `setSearch`, `searchQuery`, `useState("")`
- testes provaveis: teste ao lado de `GuestList` e de um widget
- nao ler por padrao: `security`, backend, `04-tasks.md` inteiro
