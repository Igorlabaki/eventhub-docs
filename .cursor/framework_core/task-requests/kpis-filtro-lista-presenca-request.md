# Solicitacao da Tarefa

## Nome sugerido da tarefa

KPIs e filtro de presenca na lista de presenca do orcamento

## Resumo da solicitacao

Na Lista de Presenca (`/proposal/:id/attendance-list`) colocar cards de KPI e um container de filtros, no padrao das outras listas do painel. O container junta a busca, um filtro de presenca (todas, confirmadas ou pendentes) e o link para o cliente. Os cards contam a aba inteira; a tabela acompanha o recorte.

## Context Pack

- frente principal: frontend (`eventhub-vista-dashboard/`), a lista de presenca do orcamento
- superficie sensivel: nao (tela ja autenticada; nenhum dado novo sai da lista que ja carrega)
- camadas transversais: `design`
- risco principal: os KPIs mudarem junto com o filtro e deixarem de mostrar o total da aba; ou convidados e colaboradores dividirem o mesmo filtro
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: listas publicas do cliente (`guest-list`, `staff-list`), confirmacao por e-mail, importar planilha, endpoint ou coluna novos, paginacao
- prova minima desta execucao: em `/proposal/:id/attendance-list`, os cards mostram total, confirmadas e pendentes da aba; o container tem busca, filtro Todas / Confirmadas / Pendentes e o link para o cliente; filtrar Pendentes deixa os cards iguais e a tabela so com pendentes; trocar para Colaboradores nao herda busca nem filtro; `npm test` do front verde no arquivo da lista
- criterio de escalada: permanece `normal`; sobe para `spec` se a presenca passar a ser calculada no backend ou se as listas publicas do cliente entrarem no mesmo pedido
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/components/person/person-list.tsx` (contagem, busca e tabela); `eventhub-vista-dashboard/src/components/venue/VenueLinkEditor.tsx` no bloco do container de filtros e dos tres cards
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/project/frontend-map.md#Proposta no painel` na linha de `/proposal/:id/attendance-list`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/proposal/proposal-attendance-list.tsx`; `eventhub-vista-dashboard/src/components/filterList.tsx`; `eventhub-vista-dashboard/src/hooks/useListFilterState.ts`; `eventhub-vista-dashboard/src/types/person.ts` (`attendance`); `eventhub-vista-dashboard/src/pages/SendSuppliers.tsx` (container e cards)
- palavras-chave ou simbolos de busca: `PersonList`, `FilterList`, `useListFilterState`, `attendance`, `Presenças confirmadas`, `proposal-attendance-list`
- testes provaveis: cards usam a lista inteira da aba; busca e presenca juntas recortam so a tabela; filtro vazio mostra estado sem resultado; trocar a aba nao reaproveita o texto nem a presenca
- nao ler por padrao: `security`, `database`, backend, `topics/reports-and-kpis.md` (estes cards sao contagem local, nao o modulo de relatorios)

## Contexto informado na entrada

Pedido em chat, com print da Lista de Presenca: entre as abas e a tabela deve haver KPIs e um container de filtros, com filtro de presente ou nao. Hoje a tela mostra a frase `Presenças confirmadas: 40 / 45`, o link `Eviar link para o cliente` e um campo solto `Buscar pessoa...`.

## Problema atual

- a unica leitura de presenca e uma frase `confirmadas / total`
- a busca fica solta, fora do container branco das outras listas
- nao da para ver so quem ja confirmou ou so quem esta pendente
- convidados e colaboradores usam o mesmo `listId` `pessoas`, entao a busca de uma aba vaza para a outra
- o texto do link esta escrito `Eviar`

## Objetivo da mudanca

Na Lista de Presenca, os cards mostram total, confirmadas e pendentes da aba aberta, e o container de filtros deixa buscar por nome e ver todas, so confirmadas ou so pendentes, sem mudar esses totais.

## Escopo inicial percebido

So o painel, em `PersonList`. A lista da aba ja traz `attendance`. O container e os cards seguem o desenho de redes e de parceiros indicados. A frase `Presenças confirmadas` sai. Nao ha chamada nova.

## Itens incluidos neste request

- tres cards, no estilo de `VenueLinkEditor`: Total, Confirmadas (`attendance` verdadeiro) e Pendentes (`attendance` falso), calculados na lista inteira da aba
- container `rounded-3xl` com a busca, o filtro de presenca e o link para o cliente
- filtro em tres estados: Todas, Confirmadas, Pendentes
- linha de contagem do recorte (`N pessoas`) entre os cards e a tabela
- `listId` separado para convidados e colaboradores
- corrigir o texto do link para `Enviar link para o cliente`
- estado vazio quando a busca ou o filtro nao acham ninguem, distinto de aba sem pessoas

## Requisitos implicitos ja visiveis

- abas Convidados e Colaboradores, botao Novo e a tabela (nome, selo, acoes) continuam
- quem nao tem permissao de confirmar ou editar continua sem as acoes
- o link so aparece para quem ja pode enviar links
- busca e presenca se combinam
- marcar ou desmarcar presenca na linha atualiza os cards
- no celular o container empilha e a tabela nao estoura a largura

## Casos de erro e borda ja percebidos

- aba sem pessoas: o vazio de cadastro permanece, com o link e a acao de criar; os cards podem mostrar zero
- filtro ou busca sem resultado: tabela vazia e cards inalterados
- todas confirmadas: Pendentes mostra lista vazia e o card Pendentes em zero
- voltar para a rota restaura busca e presenca daquela aba

## Dependencias

- nenhuma de schema ou de endpoint
- o padrao visual ja esta em `VenueLinkEditor` e em `SendSuppliers`

## Restricoes e cuidados

- nao mudar backend, contrato nem as listas publicas do cliente
- nao criar outra forma de guardar filtro; usar `useListFilterState`
- nao fazer os cards seguirem o filtro
- nao trocar o selo da tabela (Confirmada / Pendente)

## Perguntas em aberto

- O filtro e um interruptor ou tres estados? Premissa: tres estados (Todas, Confirmadas, Pendentes), no mesmo controle de pilula das outras listas. Um interruptor so de ligado ou desligado nao devolve a lista inteira.
- Os rotulos sao Presente / Ausente ou Confirmada / Pendente? Premissa: Confirmadas e Pendentes, iguais ao selo que ja usa `attendance`.
- A frase `Presenças confirmadas: X / Y` permanece? Premissa: nao; os tres cards cobrem essa leitura.

## Prioridade sugerida

Media. A lista funciona; falta a leitura rapida e o recorte por presenca.

## Faixa sugerida para task workflow

- `B` — uma tela, sem contrato, com regra de KPI versus recorte e filtro persistente por aba
- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- `B` = executar com `tasking/task-workflow-prompt-normal.md`
- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `nao`
- motivo: um objetivo, um repositorio e um padrao de lista que ja existe no painel

## Sugestao de slug da spec

- `framework_core/specs/kpis-filtro-lista-presenca/`, apenas se a escalada para spec acontecer

## Sugestao de nome do arquivo

- `kpis-filtro-lista-presenca-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:run`
- derivacao repo-local: `nao se aplica`
