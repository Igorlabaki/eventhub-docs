# Tarefas

## Ordem macro

`T-01` entrega o número na listagem autorizada. `T-02` depende desse contrato e muda a tela. Não há task em paralelo: o painel prova o campo que a API passa a enviar.

## Tasks

### T-01 — Contar propostas aprovadas na listagem de serviços

- objetivo: cada serviço do espaço traz `contractedCount` só para quem tem `VIEW_VENUE_SERVICES` nesse espaço
- cobre requisitos: `R-04`, `R-05`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: listagem atual, repositório Prisma e a noção de propostas distintas do relatório de adesão
- prompt recomendado: `normal`
- estrategia de teste: Vitest do use case com repositório falso
- cenarios obrigatorios:
  - duas propostas aprovadas e uma em aberto no mesmo serviço contam 2
  - duas linhas na mesma proposta contam 1
  - proposta ou serviço de outro espaço contam 0
  - serviço sem linha, com permissão de ver, recebe 0
  - sem usuário, token inválido e permissão de outro espaço respondem 200 sem o campo
  - `EDIT_VENUE_SERVICES` sem `VIEW_VENUE_SERVICES` também omite o campo
- definition of done:
  - a função pura e o use case cobrem os cenários
  - `GET /service/list` anônimo permanece no formato atual
  - a linha do endpoint em `project/api-endpoints.md` descreve o campo condicional
  - nenhuma migration

#### Context Pack

- frente principal: backend, listagem de serviços
- superficie sensivel: sim, a rota pública passa a poder revelar volume comercial
- risco principal: contar proposta em aberto ou de outro espaço, ou devolver o número sem permissão
- repos tocados: `art56_server_v3`, e a linha de contrato em `eventhub-docs`
- fora de escopo desta task: tela, filtros, ranking e schema
- prova minima desta task: o teste vê 2 para o serviço em duas aprovadas, 0 para o serviço sem linha, e a resposta sem usuário não contém `contractedCount`
- criterio de escalada: parar se a única forma de autorizar for exigir `EDIT_VENUE_SERVICES` ou transformar a listagem anônima em 401
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `node`, `patterns`, `database`, `security`
- documentos obrigatorios:
  - `03-design.md#Contratos e dados`
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `.cursor/framework_core/project/project-decisions.md#D-05 Autorizacao parcialmente client-side`
  - `.cursor/framework_core/topics/reports-and-kpis.md#Blocos agregados`
  - `framework_global/framework-libs/security/index.md#Implementacao com auth, segredos ou permissoes`
- caminhos candidatos: `use-case-list-venue.ts`, `service-in-prisma-repository.ts`, `service-authorizer.ts`, `router/service.ts`
- palavras-chave ou simbolos de busca: `contractedCount`, `VIEW_VENUE_SERVICES`, `approved`, `proposalId`
- testes provaveis: `src/use-cases/service/service.spec.ts` e um spec ao lado do use case de listagem
- nao ler por padrao: `04-tasks.md` inteiro, `01-spec.md`, relatórios além do parágrafo de serviços, PlanetScale e migration

### T-02 — Tirar os filtros e mostrar os dois serviços

- objetivo: a tela Serviços fica com a busca e os cards do total, do mais contratado e do menos contratado
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-06`, `R-07`, `R-08`
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma
- reusa: `ServiceList`, `summarizeCatalog`, `filterCatalog` e `useListFilterState`
- prompt recomendado: `normal`
- estrategia de teste: Vitest do catálogo e do markup; navegador na tela Serviços
- cenarios obrigatorios:
  - o container não tem os três selects e a busca ainda acha por nome sem acento
  - a grade sai A–Z mesmo com snapshot antigo em Z–A
  - os cards ignoram o texto da busca
  - empate no 4 escolhe o nome A–Z; zero perde de qualquer positivo e ainda pode ser o menos contratado
  - catálogo todo em zero, ou vazio, mostra **Nenhum** nos dois
  - um único serviço com 3 aparece nos dois cards, com `3 contratos`
  - campo ausente mostra **—**
  - nome longo fica em duas linhas
- definition of done:
  - os testes dos cenários passam
  - no navegador, a tela autenticada não mostra os três filtros e os cards exibem nomes, não "Preço fixo" nem "Por hora"
  - card, menu, formulário e preço do serviço continuam os da modernização
  - build e lint dos arquivos alterados

#### Context Pack

- frente principal: frontend, tela Serviços
- superficie sensivel: nao
- risco principal: tratar campo ausente como zero, ou fazer a busca mudar o ranking
- repos tocados: `eventhub-vista-dashboard`
- fora de escopo desta task: a query, a permissão e o relatório de adesão
- prova minima desta task: com Limpeza em 1 proposta aprovada e Painel de LED em 0, os cards mostram Limpeza e Painel de LED; a busca por "led" deixa esses cards iguais e a grade só com o painel
- criterio de escalada: parar se a contagem exigir uma store ou uma request diferentes de `fetchServices`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Visão geral da solução`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `03-design.md#Visão geral da solução`
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `framework_global/framework-libs/design/rules/07_data_display_and_dashboards.md#Numeros e KPIs`
  - `.cursor/framework_core/specs/2026-12-05-modernizacao-servicos/01-spec.md#Critérios de aceite`
- caminhos candidatos: `service-list.tsx`, `service-catalog.ts`, `service-catalog.test.ts`, `types/service.ts`
- palavras-chave ou simbolos de busca: `summarizeCatalog`, `defaultCatalogFilters`, `Preço fixo`, `contractedCount`
- testes provaveis: `service-catalog.test.ts` e o teste de markup da lista, se existir
- nao ler por padrao: `04-tasks.md` inteiro, `01-spec.md`, `security`, backend e a spec de modernização além dos critérios substituídos
