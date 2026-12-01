# Tasks

## T-01 · Dados diários, visitantes mensais e stats

- objetivo: Criar schema aditivo, agregação e leitura autorizada.
- requisitos: R-02, R-05 a R-08, R-10
- dependências e paralelização: Nenhuma. T-03 pode preparar a coleta pelo contrato.
- reuso: Prisma, autorização existente por espaço e envelope da API.
- prompt recomendado: `normal`
- estratégia de teste: Integração com banco de desenvolvimento e testes negativos do use case/rota.
- cenários obrigatórios: Viradas de dia e mês; ativação parcial; dois históricos da mesma proposta; proposta da equipe; outro espaço; duas aberturas concorrentes com a mesma chave; denominador zero.
- definition of done: Migração aditiva validada, consulta e autorização cobertas, contrato de stats conferido.

### Context Pack

- frente e repos: backend
- superfície sensível: sim
- risco: vazamento entre espaços ou soma incorreta
- fora de escopo: publicação e escrita em produção
- prova mínima: Prisma validate e teste com duas aberturas concorrentes que resultam em duas aberturas e uma pessoa, mais autorização negativa
- escalada: consulta lenta no volume de referência ou divergência entre Prisma e PlanetScale
- autonomia: `L2`

### Minimal Read Set

- leitura inicial: `../../project/agent-entrypoint.md#leitura-por-frente`
- libs obrigatórias: `framework_global/framework-libs/database/index.md`, `framework_global/framework-libs/node/index.md`, `framework_global/framework-libs/security/index.md`, `framework_global/framework-libs/patterns/index.md`
- documentos obrigatórios: `03-design.md#dados-e-janela`, `03-design.md#contratos-e-falhas`, `../../project/planetscale.md#fluxo-real-de-schema`
- caminhos candidatos: prisma/schema.prisma; src/router/venue.ts; src/use-cases/venue/venue-links
- símbolos de busca: History.createdAt, VIEW_VENUE_SITES, PublicSurfaceDaily
- testes prováveis: use-case-venue-links.spec.ts e Vitest de stats
- não ler por padrão: analytics de receita, SEO e integrações fora do Link Tree

## T-02 · Rotas públicas de coleta e redirecionamento

- objetivo: Expor o beacon e o redirect com contadores por superfície/kind.
- requisitos: R-01 a R-04, R-10
- dependências e paralelização: T-01 para persistência. Pode avançar em paralelo com T-03 após firmar o contrato.
- reuso: GetVenueLinksUseCase, publicVenueLinks, venueLinkHref e validação Zod.
- prompt recomendado: `normal`
- estratégia de teste: Testes de classificação da rota, use case e contrato HTTP local.
- cenários obrigatórios: GET da lista sem incremento; payload inválido; limite por origem; kind oculto; href por tipo; cache desabilitado; redirect quando só a gravação falha.
- definition of done: Rotas públicas explícitas, destinos equivalentes e sinais de erro sem dados do visitante.

### Context Pack

- frente e repos: backend
- superfície sensível: sim
- risco: redirect incorreto ou coleta abusiva
- fora de escopo: alteração da SPA e publicação
- prova mínima: Testes do router e requisições locais que provem 204, 302, 404 e 429 nos cenários correspondentes
- escalada: modelo de CORS ou origem serverless incompatível com os hosts públicos
- autonomia: `L2`

### Minimal Read Set

- leitura inicial: `../../project/agent-entrypoint.md#leitura-por-frente`
- libs obrigatórias: `framework_global/framework-libs/node/index.md`, `framework_global/framework-libs/security/index.md`, `framework_global/framework-libs/patterns/index.md`, `framework_global/framework-libs/observability/index.md`
- documentos obrigatórios: `03-design.md#contratos-e-falhas`, `../../project/agent-entrypoint.md#regras-de-ouro`
- caminhos candidatos: src/router/venue.ts; src/server.ts; src/functions/venue-link.ts
- símbolos de busca: publicVenueLinks, shareHostname, sendBeacon
- testes prováveis: venue-link.spec.ts e use-case-venue-links.spec.ts
- não ler por padrão: analytics de receita, SEO e integrações fora do Link Tree

## T-03 · Coleta nas páginas públicas

- objetivo: Instrumentar as cargas e substituir o href dos cards pelo redirect de contagem.
- requisitos: R-01 a R-04, R-10
- dependências e paralelização: Contrato da T-02 para integração. Pode começar em paralelo.
- reuso: VenueLinks, HostVenueLinks, ProposalForm e resolução de espaço existente.
- prompt recomendado: `normal`
- estratégia de teste: Testes de componentes com beacon simulado e navegação pública local.
- cenários obrigatórios: Refetch sem segundo beacon; recarga com mesmo cookie; falha de cookie; domínio resolvido; formulário direto e pela apresentação; e-mail preservado.
- definition of done: Beacon após a carga resolvida e navegação dos cards públicos equivalente à atual.

### Context Pack

- frente e repos: frontend
- superfície sensível: sim
- risco: evento duplicado ou link público quebrado
- fora de escopo: dashboard e alteração dos fluxos de criação de Proposal
- prova mínima: Teste que capture uma chamada por carga pronta e navegador que abra o destino de um card pela rota de contagem
- escalada: rota curta não montar um dos componentes públicos esperados
- autonomia: `L2`

### Minimal Read Set

- leitura inicial: `../../project/agent-entrypoint.md#leitura-por-frente`
- libs obrigatórias: `framework_global/framework-libs/react/index.md`, `framework_global/framework-libs/security/index.md`
- documentos obrigatórios: `03-design.md#fronteiras-e-reuso`, `03-design.md#contratos-e-falhas`, `../../topics/public-pages-and-branding.md#pedido-de-orcamento-espacocasaformulario`
- caminhos candidatos: src/pages/VenueLinks.tsx; src/pages/HostVenueLinks.tsx; src/pages/ProposalForm.tsx; src/lib/axios.ts
- símbolos de busca: sendBeacon, PUBLIC_ROUTES, venueIdForPublicForm
- testes prováveis: public-venue-links.test.tsx e testes públicos de ProposalForm
- não ler por padrão: analytics de receita, SEO e integrações fora do Link Tree

## T-04 · KPIs mensais na página interna

- objetivo: Adicionar o resumo do mês e as contagens junto dos cards existentes.
- requisitos: R-07 a R-09
- dependências e paralelização: Contrato da T-01 para integração. Independente de T-02/T-03 na autoria.
- reuso: VenueLinkTree, serviço de espaço e componentes visuais do dashboard.
- prompt recomendado: `normal`
- estratégia de teste: Testes de componente com resposta de stats e verificação de layout responsivo.
- cenários obrigatórios: Exemplo 120/40/35/8; zero no denominador; janela parcial; erro de stats; lista editável em todos os estados.
- definition of done: KPIs acima da lista, cliques por kind e três números identificados no card de orçamento.

### Context Pack

- frente e repos: frontend
- superfície sensível: sim
- risco: confundir falha com zero ou atribuir envios ao card
- fora de escopo: gráficos, seleção de mês e nova página
- prova mínima: Teste de renderização da taxa 22,9% e inspeção da página interna em desktop e viewport estreito
- escalada: componente atual não permitir encaixe sem alterar ações de edição
- autonomia: `L2`

### Minimal Read Set

- leitura inicial: `../../project/agent-entrypoint.md#leitura-por-frente`
- libs obrigatórias: `framework_global/framework-libs/react/index.md`, `framework_global/framework-libs/design/index.md`, `framework_global/framework-libs/security/index.md`
- documentos obrigatórios: `01-spec.md#criterios-de-aceite`, `03-design.md#interface`, `../../topics/reports-and-kpis.md#cuidados`
- caminhos candidatos: src/pages/VenueLinkTree.tsx; src/App.tsx
- símbolos de busca: VIEW_VENUE_SITES, BUDGET_FORM, formRate
- testes prováveis: testes de VenueLinkTree e public-venue-links.test.tsx
- não ler por padrão: analytics de receita, SEO e integrações fora do Link Tree

## T-05 · Validação integrada e documentação de rollout

- objetivo: Provar o percurso completo e preparar a entrega no fluxo do projeto.
- requisitos: R-01 a R-10
- dependências e paralelização: T-01 a T-04. Sem paralelização do teste integrado.
- reuso: Deploy request, contratos do core e logs operacionais existentes.
- prompt recomendado: `smart`
- estratégia de teste: Roteiro manual integrado com banco de desenvolvimento e verificações independentes de backend e frontend.
- cenários obrigatórios: Atualizar links duas vezes; clicar em cards distintos; entrar direto no formulário; enviar orçamento teste em fluxo público; conferir exclusão de orçamento de equipe; conferir domínio próprio quando disponível.
- definition of done: Evidências de validação vinculadas aos critérios, docs de contrato atualizadas e rollout com janela de ativação registrada.

### Context Pack

- frente e repos: backend, frontend e documentação
- superfície sensível: sim
- risco: ativação fora de ordem ou prova incompleta
- fora de escopo: deploy ou escrita em produção sem aprovação prevista pelo projeto
- prova mínima: Roteiro em desenvolvimento com contadores antes/depois e evidência de migração lida de volta no ambiente autorizado
- escalada: falta de domínio de prova ou de autorização para etapa de produção
- autonomia: `L2`

### Minimal Read Set

- leitura inicial: `../../project/agent-entrypoint.md#leitura-por-frente`
- libs obrigatórias: `framework_global/framework-libs/database/index.md`, `framework_global/framework-libs/observability/index.md`
- documentos obrigatórios: `03-design.md#rollout-e-validacao`, `../../project/planetscale.md#permissoes-do-agente`, `../../project/api-endpoints.md`
- caminhos candidatos: prisma/schema.prisma; src/router/venue.ts; src/pages/VenueLinkTree.tsx
- símbolos de busca: PUBLIC_ROUTES, dataSince, BUDGET_FORM
- testes prováveis: suítes Vitest afetadas e roteiro em navegador
- não ler por padrão: analytics de receita, SEO e integrações fora do Link Tree
