# Solicitacao da Tarefa

## Nome sugerido da tarefa

Segurar o filtro ao voltar para a lista

## Resumo da solicitacao

Em toda lista com filtro, a pessoa configura o filtro, entra num item e, ao voltar, encontra a lista ainda filtrada. Hoje cada tela guarda o filtro so na memoria do componente, e a volta monta a lista de novo, vazia.

## Context Pack

- frente principal: frontend
- superficie sensivel: sim, limitada ao valor do filtro (nome e WhatsApp do cliente) se esse valor for gravado no browser; nao altera auth, pagamento, segredo, webhook nem upload
- risco principal: abrir uma terceira abordagem de estado, ou um filtro de um espaco aparecer em outro
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: campos de formulario (nome, e-mail, desconto), mes da visao geral do espaco, filtros de cards de relatorio, API e banco
- prova minima desta execucao: na lista de orcamentos, aplicar status, dia, faixa de valor ou busca por nome/WhatsApp, abrir um orcamento, voltar pelo menu e pelo navegador e ver o mesmo filtro; repetir a busca numa lista que usa `FilterList` (servicos ou espacos), entrar no item e voltar com o texto ainda no campo; limpar o campo deixa a lista sem esse filtro
- criterio de escalada: ja e `spec`; o mesmo comportamento atravessa o gancho compartilhado, o `FilterList` e as barras proprias
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/components/filterList.tsx` no `useState` da busca e `eventhub-vista-dashboard/src/pages/VenueBudgets.tsx` no bloco de filtros
- libs obrigatorias: `react`, `design`, `patterns`, `security` (o filtro pode guardar nome e WhatsApp). `database` e `observability` nao se aplicam
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Regras de ouro`
  - `.cursor/framework_core/project/active-libs.md#Variantes locais`
  - `.cursor/framework_core/project/frontend-map.md#Estado e dados`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/security/index.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/pages/VenueEvents.tsx`; `eventhub-vista-dashboard/src/pages/VenueContacts.tsx`; `eventhub-vista-dashboard/src/components/ui/animated-form-switcher.tsx`; `eventhub-vista-dashboard/src/components/service/service-section.tsx`
- palavras-chave ou simbolos de busca: `FilterList`, `statusFilter`, `searchInput`, `isLoading ?`, `useState("")`
- testes provaveis: vitest do gancho de filtro e de uma lista que o usa (`VenueBudgets` ou `FilterList`)
- nao ler por padrao: `database`, `observability`, `topics/`, backend e schema

## Contexto informado na entrada

Pedido em chat: o filtro some em todas as listas. A pessoa configura, entra no item e, ao voltar, configura de novo. O comportamento tem que ser o mesmo em toda lista com filtro.

No codigo, nenhum filtro de lista vai para a URL, para `sessionStorage` nem para uma store. O React Router nao mantem a pagina anterior montada.

- `src/components/filterList.tsx` guarda a busca em `useState("")`. Usado por pessoas, despesas, espacos, proprietarios, dashboard de organizacoes, regras, caracteristicas, textos, servicos, perguntas, permissoes, imagens, metas, contratos, clausulas e anexos.
- Varias `*section.tsx` trocam a lista por um skeleton quando `isLoading` fica verdadeiro e desmontam o `FilterList` sem sair da rota. `AnimatedFormSwitcher` so esconde a lista com CSS.
- `VenueBudgets.tsx` guarda mes, ano, dia, status, criado ha, nome, WhatsApp, minimo, maximo, pagina e ordenacao em `useState`. A query so le `id` e `action`. `VenueEvents.tsx` segue o mesmo padrao.
- `ProposalTable.tsx` abre `/proposal/:id` em outra aba. A aba da lista perde o filtro quando a volta e uma navegacao nova, porque o menu aponta para o caminho sem query.
- Barras proprias no mesmo `useState` local: contatos, notificacoes, parceiros, convidados, colaboradores, programacao, contratos da organizacao, permissao por e-mail, link tree, redes, `data-table`, `user-list`, `OwnersManager`, `EventFilterList` e `SearchFilterListByQueries`.
- Orcamentos, eventos e configuracoes do espaco ja usam a query para `id`, `action` ou `aba`.

## Problema atual

O filtro vive so na memoria da tela. Sair da lista, voltar pelo menu ou pelo navegador, ou a lista remontar no skeleton, nasce de novo com os campos vazios.

## Objetivo da mudanca

Em qualquer lista com filtro, voltar do item devolve o filtro que estava aplicado, pelo menu ou pelo navegador.

## Escopo inicial percebido

Um comportamento unico para toda lista com filtro no painel e nas listas publicas que ja filtram no cliente. Sem mudar o que a API filtra.

## Itens incluidos neste request

- o mesmo comportamento em toda lista com filtro, nao so em orcamentos
- busca compartilhada do `FilterList` e barras proprias ja verificadas: orcamentos, eventos, contatos, notificacoes, parceiros, convidados, colaboradores, programacao, contratos da organizacao, busca de links, `data-table`, `user-list`, `OwnersManager`, `EventFilterList`, `SearchFilterListByQueries` e a busca de e-mail em permissoes
- restaurar o conjunto aplicado, inclusive mes, pagina e ordenacao
- limpar o campo apaga o filtro guardado
- reidratar quando o skeleton de `isLoading` desmonta a lista

## Requisitos implicitos ja visiveis

- filtro de um espaco ou de uma organizacao nao aparece em outro; a rota ja traz esse id
- texto de busca grava com o mesmo atraso que a lista ja usa
- trocar o mes em orcamentos zera a faixa de valor de proposito (`changeMonth` chama `resetAmount`); isso nao e a falha de voltar da ficha
- campos de formulario continuam volateis

## Casos de erro e borda ja percebidos

- duas listas na mesma rota precisam de id proprio, senao uma sobrescreve o filtro da outra
- abrir o orcamento em outra aba nao desmonta a lista de origem; o buraco e a navegacao nova
- valor invalido de faixa de valor nao deve ser restaurado como filtro aplicado
- recarregar a pagina: ver a restricao de estado abaixo; a premissa do chat pedia sobreviver ao reload, e a regra do frontend nao deixa gravar isso num canal novo sem excecao

## Dependencias

- as listas e os filtros ja existem; nao ha endpoint novo

## Restricoes e cuidados

- nao criar terceira abordagem de estado no frontend
- conflito: a premissa do chat (`sessionStorage` da aba, chave = caminho + id da lista) entra em conflito com essa regra. As duas abordagens existentes sao Zustand (`create` puro, sem `persist`, 30 stores) e TanStack React Query (`project/frontend-map.md#Estado e dados`, `project/active-libs.md#Variantes locais`). `sessionStorage` seria um terceiro canal. A spec decide: excecao explicita para o recorte do filtro, ou o mesmo comportamento dentro de Zustand sem `persist`. Sem `persist`, a volta pelo menu e pelo historico do SPA segura o filtro, e um reload da aba zera
- a URL nao e o padrao: o menu aponta para o caminho limpo e a query ja carrega `id`, `action` e `aba`
- nome e WhatsApp do filtro nao saem do browser da aba
- nao mudar API nem banco

## Perguntas em aberto

- Onde guardar o filtro? Premissa do chat: `sessionStorage` da aba, chave = caminho da rota + id da lista. Premissa de execucao enquanto a spec nao abrir excecao: nao usar `sessionStorage`; guardar no Zustand existente do dominio, ou num store Zustand no mesmo jeito (`create` puro, sem `persist`). A spec fecha a excecao ou confirma esse limite.
- Mes da visao geral e filtros de cards de relatorio entram? Premissa: nao nesta v1.

## Prioridade sugerida

Media. O trabalho se repete em toda lista, mas nenhuma lista fica inutilizavel.

## Faixa sugerida para task workflow

- `C` — um comportamento unico que se quebra em gancho compartilhado, `FilterList` e barras proprias, com a decisao de estado ainda em aberto
- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- `B` = executar com `tasking/task-workflow-prompt-normal.md`
- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: atravessa muitas listas e precisa fechar, antes do codigo, se o filtro pode sair das duas abordagens de estado ja existentes

## Sugestao de slug da spec

- `framework_core/specs/2026-11-30-filtro-persistente-nas-listas/`

## Sugestao de nome do arquivo

- `filtro-persistente-nas-listas-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-11-30-filtro-persistente-nas-listas/`
- entrada publica recomendada: `fw:spec`
- derivacao repo-local: `nao se aplica`
