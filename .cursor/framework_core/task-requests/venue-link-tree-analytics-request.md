# Solicitacao da Tarefa

## Nome sugerido da tarefa

Métricas mensais do Link Tree e do formulário de orçamento

## Resumo da solicitacao

Mostrar ao dono do espaço, na página interna do Link Tree, quantas pessoas abriram a página pública, quais cards receberam cliques e quantos orçamentos o formulário gerou no mês corrente.

## Context Pack

- frente principal: medição das superfícies públicas e leitura no painel do espaço
- superficie sensivel: sim, rotas públicas de gravação e redirecionamento, identificador anônimo e consulta restrita por espaço
- risco principal: expor métricas de outro espaço ou apresentar uma taxa com aberturas e envios de períodos diferentes
- repos tocados: `backend` e `frontend`
- fora de escopo operacional: implementação, migração e deploy nesta etapa
- prova minima desta execucao: request com classificação C, slug e premissas, referenciado em “A executar” no board
- criterio de escalada: promover para spec antes de implementar a mudança multi-repo com schema novo
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `project/agent-entrypoint.md#regras-de-ouro`
- libs obrigatorias: `node`, `react`, `architecture`, `security`, `database`, `design`, `observability` e `patterns`, pelos índices indicados em `project/active-libs.md#libs-ativas`
- documentos obrigatorios: `project/active-libs.md#leituras-por-frente`, `project/project-decisions.md#decisoes-ativas` e `project/agent-entrypoint.md#escalada`
- caminhos candidatos: os da seção “Contexto informado na entrada” e `art56_server_v3/src/functions/venue-link.ts`
- palavras-chave: `publicVenueLinks`, `venueLinkHref`, `VIEW_VENUE_SITES`, `History.action`
- testes provaveis: `use-case-venue-links.spec.ts`, `venue-link.spec.ts` e `public-venue-links.test.tsx`
- nao ler por padrao: analytics de evento, receita e SEO

## Contexto informado na entrada

Pontos conferidos no código:

- `eventhub-vista-dashboard/src/App.tsx` registra `/venue/:id/link-tree` com `VIEW_VENUE_SITES` e monta `ProposalForm` em `/espaco/:id/formulario`. Os componentes ficam em `src/pages/VenueLinkTree.tsx` e `src/pages/ProposalForm.tsx` no frontend.
- `eventhub-vista-dashboard/src/pages/VenueLinks.tsx` usa `href={link.href}`. Os tipos dos cards estão em `eventhub-vista-dashboard/src/lib/venue-link.ts`, em `VENUE_LINK_KINDS`.
- `art56_server_v3/src/router/venue.ts` expõe o GET público da lista. `art56_server_v3/prisma/schema.prisma` contém o modelo `VenueLink`.
- A ação `Cliente criou este orcamento pelo site` consta em `art56_server_v3/src/use-cases/proposal/create-proposal-per-person/use-case-create-proposal-per-person.ts` e `art56_server_v3/src/use-cases/proposal/create-proposal-per-day/use-case-create-proposal-per-day.ts`.

## Problema atual

O dono gerencia os cards e recebe orçamentos pelo site, mas ainda não tem, nessa tela, os números para avaliar o alcance dos links e o uso do formulário.

## Objetivo da mudanca

Ao abrir a página interna do Link Tree com a permissão do espaço, o dono vê os totais do mês corrente e os cliques de cada card, calculados com dados do próprio EventHub desde a ativação da medição.

## Escopo inicial percebido

- Acima da lista de cards, mostrar quatro KPIs: aberturas da página de links, pessoas distintas, orçamentos feitos pelo site e taxa do formulário. A taxa deve identificar o denominador, por exemplo, **22,9% · 8 envios em 35 aberturas do formulário**.
- Na lista, mostrar os cliques de cada card ao lado do próprio card. Em “Fazer orçamento”, mostrar juntos **40 cliques · 35 aberturas do formulário · 8 orçamentos feitos**. Exemplo de alcance no mesmo mês: 120 pessoas na página de links.
- Cada carga pública de `/links` conta uma abertura, inclusive recarga e visita do dono. O cookie anônimo `eh_vid` deduplica pessoas por espaço e mês.
- Cada card visível registra o próprio clique antes de redirecionar. As cargas do formulário em `/espaco/{casa}/formulario` e no domínio próprio em `/formulario` contam independentemente da origem. Um clique pode ocorrer sem que o formulário carregue.
- Contar os `proposal` do espaço criados pelo site, identificados pela ação exata no histórico. Orçamentos da equipe ficam fora. As aberturas do formulário incluem apresentação e acesso direto, portanto o total de envios não é atribuído aos cliques do card.

## Itens incluidos neste request

Insumos para o bootstrap da spec:

- `PublicSurfaceDaily`: chave única `venueId`, `day` e `subject`. Dia em `America/Sao_Paulo`. Assunto `LINKS`, `FORM` ou `kind` de card. `opens` serve às páginas e `clicks` aos cards, com zero no contador que não se aplica. O campo `people` fica sujeito à premissa abaixo.
- `PublicSurfaceVisitor`: chave única `venueId`, `month`, `surface` (`LINKS`) e `visitorKey` (hash do ID aleatório de `eh_vid`).
- `POST /venue/links/:venueId/view`: público, recebe `{ surface: "LINKS" | "FORM", visitorKey? }`. `VenueLinks` e `ProposalForm` enviam na carga com `navigator.sendBeacon`. Somar abertura e, em `LINKS` com chave, registrar o visitante se ainda não existir no mês.
- `GET /venue/links/:venueId/go/:kind`: público, soma clique do card e responde 302 para seu destino. O card em `VenueLinks` passa a apontar para essa rota. O GET público da lista permanece como leitura.
- `GET /venue/links/:venueId/stats?month=2026-11`: exige `VIEW_VENUE_SITES` para o espaço consultado. Soma as aberturas por superfície e cliques por `kind` nos dias do mês, conta as chaves mensais de `LINKS` e conta os orçamentos do espaço pela ação de criação no histórico.
- Taxa = orçamentos feitos ÷ aberturas de `FORM`. Com zero aberturas, a taxa fica em branco.

## Requisitos implicitos ja visiveis

- A janela de leitura segue o mês em `America/Sao_Paulo` e respeita o início da medição, inclusive para orçamentos já existentes.
- Na validação futura, recarregar a página de links com o mesmo cookie deve aumentar aberturas e manter pessoas. Acessar diretamente o formulário deve aumentar suas aberturas sem aumentar os cliques do card. A API de stats deve recusar acesso sem permissão para o espaço.

## Casos de erro e borda ja percebidos

- Repetição de cookie no mês, fechamento antes de carregar o formulário, zero aberturas, primeiro mês parcial e endereço antigo de card desativado.

## Dependencias

- Contrato entre backend e frontend, migração aditiva e fluxo de produção do PlanetScale. Conferir o encaixe da coleta com a frente existente de URLs públicas no domínio próprio.

## Restricoes e cuidados

- Totais diários e deduplicação mensal. Sem IP, nome, e-mail ou WhatsApp nas tabelas. Aceita-se inflação artificial na v1. A mitigação proposta é um limite simples por IP no POST, sem persistir o endereço.
- Sem abandono, play de vídeo, clique de mapa fora de card, clique no botão de orçamento da apresentação ou abertura de orçamento já criado. A carga do formulário pela apresentação entra nas aberturas.
- Sem país, aparelho, origem automática, detalhamento por hora, retroativo, histórico de meses na UI, comparação, gráficos ou ferramenta externa de analytics. `trafficSource` continua sendo a escolha informada no formulário.
- Flags transversais:
  - `security`: rotas públicas, destino do redirecionamento, privacidade e autorização por espaço.
  - `database`: novas tabelas, unicidade e consulta agregada.
  - `design`: KPIs acima da lista e métricas por card na tela existente.
  - `observability`: novo fluxo de coleta e leitura em produção.
  - `patterns`: reaproveitar a resolução de destinos e seguir a organização das rotas do domínio.

## Perguntas em aberto

- Manter `people` em `PublicSurfaceDaily`? **Premissa default:** omitir o campo na v1 e contar pessoas pelas linhas de `PublicSurfaceVisitor`.
- Como delimitar e exibir o primeiro mês parcial? **Premissa default:** usar a data e hora de ativação como corte inferior dos históricos e mostrar “Dados desde DD/MM” no primeiro mês.
- O endereço antigo de um card desativado ainda redireciona? **Premissa default:** usar a mesma regra da lista pública e só contar e redirecionar enquanto o card estiver visível.

## Prioridade sugerida

A priorizar no board. A demanda não trouxe prazo.

## Faixa sugerida para task workflow

`C`.

## Candidato a spec

Sim. A entrega combina coleta pública, migração de banco, leitura autorizada e integração com a tela interna.

## Sugestao de slug da spec

`venue-link-tree-analytics`, com prefixo de data na criação da pasta, conforme a convenção do bootstrap.

## Sugestao de nome do arquivo

`venue-link-tree-analytics-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`, após promoção e recorte em tarefas na spec
- proximo passo: ver spec
- promovida para: `specs/2026-11-23-venue-link-tree-analytics/`
- entrada publica recomendada: `fw:spec`
- derivacao repo-local: necessária para a execução multi-repo, a partir do contrato da spec
- comando de promoção: `fw:spec .cursor/framework_core/task-requests/venue-link-tree-analytics-request.md`, usando `framework_global/framework-base/prompts/spec-driven/spec-feature-bootstrap-prompt.md`
