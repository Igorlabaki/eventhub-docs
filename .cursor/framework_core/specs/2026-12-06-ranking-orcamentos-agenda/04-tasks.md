# Tarefas

## Ordem

`T-01` disponibiliza o contrato, `T-02` integra o painel e `T-03` mede a jornada completa. A preparação das massas sintéticas de `T-03` pode começar com o contrato estabilizado.

### T-01 — Entregar o ranking autorizado na API

- objetivo: entregar consulta indexável, pontuação explicável e cursores de cinco em cinco.
- cobre requisitos: `R-02`, `R-04`, `R-05`, `R-06`, `R-08`, `R-09` e `R-10`.
- depende de: nenhuma task.
- pode rodar em paralelo com: preparação das massas de `T-03`.
- reusa: autenticação, autorização por espaço, datas wall-clock, disponibilidade e resolvedor de mínimo.
- prompt recomendado: `normal`
- estrategia de teste: testes focados da regra de ranking e integração do endpoint com repositório real em banco de teste.
- cenarios obrigatorios: empates no corte de página, cursor fora do escopo ou vencido, data inexistente, ausência de permissão, porta de entrada de outro espaço, proposta paga ou fechada, revisão por piso sazonal, data tomada depois da primeira consulta.
- definition of done: API com contrato registrado, prazo e assinatura do cursor verificados, consulta validada com o plano de homologação e integração coberta.

#### Context Pack

- frente principal: backend, autorização e consulta.
- superficie sensivel: sim, visibilidade de propostas e valores do espaço.
- risco principal: vazar informação por cursor, cálculo de permissões ou seleção entre espaços.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: interface, envio de contato e recálculo.
- prova minima desta task: 12 propostas empatadas retornam 5/5/2, sem repetição, e um usuário de outro espaço não obtém dados em nenhuma página.
- criterio de escalada: incompatibilidade entre permissões da Agenda e do orçamento ou necessidade de índice, migração ou novo armazenamento fora das decisões registradas.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contrato e autorização`.
- libs obrigatorias: `node`, `patterns`, `database` e `security`.
- documentos obrigatorios: `03-design.md#Seleção e ordem`, `03-design.md#Paginação e custo`, `topics/permissions-catalog.md` e `product/08-data-model.md#Comercial e evento`.
- caminhos candidatos: `router/venue.ts`, `proposal-in-prisma-repository.ts`, `date-event-in-prisma-repository.ts` e `functions/resolve-minimum-price.ts`.
- palavras-chave ou simbolos de busca: `checkAvailability`, `ReportAuthorizer`, `VIEW_PROPOSAL_INFO` e `proposalListRange`.
- testes provaveis: use case do ranking, paginação no repositório e integração de autorização da rota.
- nao ler por padrao: telas de relatórios, rotas públicas e integrações de mensagens.

### T-02 — Abrir e paginar o painel na Agenda

- objetivo: habilitar o dia elegível na grade e a navegação de cinco em cinco até os detalhes do orçamento.
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-05`, `R-06`, `R-07`, `R-08`, `R-09` e `R-10`.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas de `T-03`.
- reusa: `VenueScheduleView`, `Sheet`, TanStack Query e rota interna de detalhes.
- prompt recomendado: `normal`
- estrategia de teste: Vitest para estados, consulta e navegação, mais verificação em navegador com agenda autenticada.
- cenarios obrigatorios: mês vazio, chip e “Mais” continuam funcionais, volta dos detalhes para a página corrente, 5/5/2, data trocada rapidamente, resultado vazio, erro recuperável e invalidação por nova reserva.
- definition of done: painel ativo por data e permissão, rota interna no botão, estados acessíveis e navegação responsiva verificados.

#### Context Pack

- frente principal: frontend, agenda mensal.
- superficie sensivel: sim, exibição de valor e identificador mediante permissão de leitura.
- risco principal: exibir a resposta de outro dia ou reaproveitar cache de outra conta.
- repos tocados: `frontend`.
- fora de escopo desta task: edição de orçamento, extração de contatos e design da visualização Lista.
- prova minima desta task: clicar em dia vazio, ir à segunda página, abrir um orçamento e voltar ao mesmo dia e página. Trocar mês sem clicar gera zero requests de ranking.
- criterio de escalada: o controle acessível do dia conflita com os cliques dos compromissos ou a navegação existente perde o estado de Agenda.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Agenda e navegação`.
- libs obrigatorias: `react`, `design` e `security`.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `03-design.md#Contrato e autorização` e `03-design.md#Paginação e custo`.
- caminhos candidatos: `VenueSchedule.tsx`, `VenueScheduleView.tsx`, `App.tsx` e hooks de query do espaço.
- palavras-chave ou simbolos de busca: `MonthActions`, `overflowDay`, `SheetContent` e `ProtectedRoute`.
- testes provaveis: interação da grade, hook de query, paginação e testes de navegação com dados sintéticos.
- nao ler por padrao: fluxo público de orçamento, UI de Relatórios e precificação interna.

### T-03 — Provar paginação e desempenho na base de teste

- objetivo: medir a jornada integrada e registrar os limites observados antes da disponibilização.
- cobre requisitos: `R-02`, `R-03`, `R-07`, `R-09` e `R-10`.
- depende de: `T-01` e `T-02`.
- pode rodar em paralelo com: a preparação da massa sintética pode começar junto das outras tasks.
- reusa: runner de testes do projeto, ambiente de homologação e métricas já disponíveis na API.
- prompt recomendado: `smart`
- estrategia de teste: registrar rede, conferir planos de consulta, medir API sob concorrência e percorrer fluxo autenticado em tamanhos de tela distintos.
- cenarios obrigatorios: espaço similar ao AR756, espaço denso com 50 mil propostas, mais de uma página, zero pedidos exatos, uma data que recebe reserva no meio do percurso e troca rápida de dias.
- definition of done: evidências com latência, intensidade de leitura, testes de regressão e estado final de homologação. Melhorar o plano e repetir a medição se os limites falharem.

#### Context Pack

- frente principal: validação integrada e desempenho.
- superficie sensivel: sim, o endpoint integra dados comerciais. Usar dados sintéticos na prova.
- risco principal: custo proporcional ao histórico ou regressão do carregamento normal da Agenda.
- repos tocados: `backend`, `frontend` e `docs`.
- fora de escopo desta task: executar carga em produção ou enviar mensagens.
- prova minima desta task: resultados reproduzíveis para os dois cenários de escala, os dois modos, a primeira página e cursores, com p95 e contagem de consultas.
- criterio de escalada: p95 excedido com plano indexado, leituras proporcionais ao histórico ou falta de ambiente de homologação para medir com segurança.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Orçamento de desempenho`.
- libs obrigatorias: `database` e `observability`.
- documentos obrigatorios: `03-design.md#Paginação e custo` e `01-spec.md#Criterios de aceite`.
- caminhos candidatos: consulta do ranking, hook da Agenda e `project/planetscale.md`.
- palavras-chave ou simbolos de busca: `EXPLAIN`, `LIMIT 6`, `p95` e `nextCursor`.
- testes provaveis: teste de carga em homologação e teste de navegação na Agenda.
- nao ler por padrao: históricos de incidentes, ordens de deploy anteriores e dados de contato.
