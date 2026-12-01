# Tasks

## Ordem macro

`T-01` abre o contrato. `T-02` e `T-03` podem seguir em paralelo. `T-04` depende de `T-01` e pode seguir em paralelo com `T-02` e `T-03`. Nenhuma task associa `www.ar756.com`.

## Tasks

### T-01 - Dominio no backend, sem chamar a Vercel

- objetivo: gravar, normalizar, recusar colisao e resolver so o hostname ativo, com permissao no write
- cobre requisitos: `R-01`, `R-02`, `R-07`, `R-08`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: `EDIT_VENUE_INFO` de `GetVenueLinkEditorUseCase` e o padrao router, use case, repository
- prompt recomendado: `normal`
- estrategia de teste: vitest do normalizador, do 400, do 403, do 409 e do resolve 404; `npx prisma validate`
- cenarios obrigatorios: hostname com esquema e barra vira o host limpo; `localhost` e `*.vercel.app` respondem 400; segundo espaco no mesmo host responde 409; usuario sem permissao recebe 403 e o registrar nao e chamado; host pendente ou removido resolve 404; host ativo devolve a casa certa
- definition of done: migration so no repositorio; estados `PENDING`, `ACTIVE` e `REMOVED`; porta `VenueDomainRegistrar` com falso nos testes; nenhum attach real

#### Context Pack

- frente principal: backend
- superficie sensivel: sim
- risco principal: host pendente devolver outra casa, ou write sem permissao
- repos tocados: `backend`
- fora de escopo desta task: tela, rota `/links`, chamada real a Vercel, deploy request na `main`
- prova minima desta task: vitest verde nos cenarios obrigatorios e `npx prisma validate`
- criterio de escalada: se a unicidade exigir outro modelo que nao `venue_domain`, parar e voltar ao `03-design.md#Contratos e dados`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `node`, `database`, `security`, `patterns`
- documentos obrigatorios: `03-design.md#Contratos e dados`; `03-design.md#Falhas, casos de borda e invariantes`; `framework-libs/security/references/auth-and-access-control.md`; `framework-libs/database/rules/02_naming_and_conventions.md`
- caminhos candidatos: `art56_server_v3/prisma/schema.prisma`; `art56_server_v3/src/router/venue.ts`; `art56_server_v3/src/repositories/in-prisma/venue-site-edit-permission-in-prisma.ts`
- palavras-chave ou simbolos de busca: `EDIT_VENUE_INFO`, `venuePublicKeyWhere`, `VenueDomain`, `canEditVenueInfo`
- testes provaveis: `src/use-cases/venue/venue-domain/use-case-venue-domain.spec.ts`
- nao ler por padrao: `04-tasks.md` inteiro, paginas de orcamento, `.env`

### T-02 - Bloco Dominio na configuracao

- objetivo: o responsavel ve o hostname, o estado e o desafio DNS na aba geral, e salva pelo endpoint novo
- cobre requisitos: `R-01`, `R-11`
- depende de: `T-01`
- pode rodar em paralelo com: `T-03`, `T-04`
- reusa: aba `geral` de `VenueSettings` e o cliente `venue.service`
- prompt recomendado: `smart`
- estrategia de teste: vitest do markup do bloco e do erro de hostname invalido mostrado na tela
- cenarios obrigatorios: aba geral mostra Dominio vazio; salvar `www.casa.com` mostra pendente e o desafio; a tela nao oferece salvar `www.ar756.com` como atalho especial; resposta 403 nao altera o estado exibido para sucesso
- definition of done: bloco na aba `geral`, sem campo novo em Redes; nenhum texto pede para colar token

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: tratar pendente como se os links publicos ja tivessem mudado de host
- repos tocados: `frontend`
- fora de escopo desta task: rota publica `/links`, QR, chamada direta a `api.vercel.com`
- prova minima desta task: vitest do bloco mostra pendente sem declarar o link tree no dominio novo
- criterio de escalada: se a aba geral nao for o lugar do bloco, parar; a premissa esta em `02-clarify.md#Premissas assumidas`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Componentes e modulos impactados`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios: `03-design.md#Reuso previsto`; `03-design.md#Contratos e dados`
- caminhos candidatos: `eventhub-vista-dashboard/src/pages/VenueSettings.tsx`; `eventhub-vista-dashboard/src/services/venue.service.ts`
- palavras-chave ou simbolos de busca: `aba`, `geral`, `VenueSettings`, `EDIT_VENUE_INFO`
- testes provaveis: teste do bloco Dominio junto dos testes de configuracao
- nao ler por padrao: `security`, `04-tasks.md` inteiro, `.env`

### T-03 - Rota /links e QR no dominio ativo

- objetivo: no host ativo, `/links` abre o link tree no acesso direto e no reload; Abrir e QR usam esse host, e o host padrao quando nao ha dominio ativo
- cobre requisitos: `R-03`, `R-04`, `R-05`, `R-06`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`, `T-04`
- reusa: `VenueLinks`, `publicVenueLinksShareUrl`, `LinkTreeShareActions`, catch-all de `vercel.json`
- prompt recomendado: `normal`
- estrategia de teste: vitest do gerador com host ativo e sem host; vitest de que `/links` entra em `PUBLIC_ROUTES`; browser local so com host de teste diferente de `www.ar756.com`
- cenarios obrigatorios: sem dominio, a URL de abrir e o QR seguem `event-hub-dashboard.vercel.app/espaco/{nome}/links`; com dominio ativo, os dois usam `https://{host}/links`; `/espaco/{nome}/links` continua registrado; no host padrao, `/links` nao chama o resolve como se fosse uma casa; reload de `/links` no host de teste nao cai no login por 401
- definition of done: `PUBLIC_ROUTES` contem `/links`; cards de apresentacao, formulario e regras continuam no host padrao

#### Context Pack

- frente principal: frontend
- superficie sensivel: sim
- risco principal: `/links` no host padrao abrir a casa errada, ou 401 mandar o visitante ao login
- repos tocados: `frontend`
- fora de escopo desta task: outras paginas publicas no dominio curto; attach de `www.ar756.com`
- prova minima desta task: testes do gerador e de `PUBLIC_ROUTES` verdes; no browser local, reload de `/links` no host de teste mostra o link tree sem ir a `/login`
- criterio de escalada: se o resolve publico ainda nao existir, nao inventar a casa pelo nome na URL
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Visao geral da solucao`
- libs obrigatorias: `react`, `security`
- documentos obrigatorios: `03-design.md#Falhas, casos de borda e invariantes`; `framework-libs/security/references/auth-and-access-control.md`; `topics/public-pages-and-branding.md#Demais paginas publicas`
- caminhos candidatos: `eventhub-vista-dashboard/src/App.tsx`; `eventhub-vista-dashboard/src/lib/axios.ts`; `eventhub-vista-dashboard/src/lib/public-venue-links.ts`; `eventhub-vista-dashboard/src/components/venue/LinkTreeShareActions.tsx`; `eventhub-vista-dashboard/src/pages/VenueLinks.tsx`
- palavras-chave ou simbolos de busca: `PUBLIC_ROUTES`, `publicVenueLinksShareUrl`, `LinkTreeShareActions`, `VenueLinks`
- testes provaveis: `src/lib/public-venue-links.test.ts` e o teste de `PUBLIC_ROUTES` se existir, senao o teste novo do gerador
- nao ler por padrao: `proposal-public-url.ts`, `.env`

### T-04 - Porta real da Vercel, idempotente

- objetivo: add, verify e remove chamam a API da Vercel com timeout e retry, sem vazar o token, e remove devolve o gerador ao host padrao
- cobre requisitos: `R-02`, `R-09`, `R-10`, `R-11`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`, `T-03`
- reusa: a porta definida em `T-01` e os estados do use case
- prompt recomendado: `normal`
- estrategia de teste: vitest com HTTP falso da Vercel; busca no diff por `VITE_VERCEL_API_TOKEN` e por impressao do token
- cenarios obrigatorios: add repetido no mesmo projeto nao cria segunda linha; 5xx repete no maximo duas vezes; 4xx nao repete e nao marca `ACTIVE`; verify verdadeiro marca `ACTIVE`; delete tira o hostname vivo e o resolve passa a 404; ausencia dos envs nao chama a rede; nenhum teste usa `www.ar756.com` como dominio a associar
- definition of done: nomes `VERCEL_TOKEN`, `VERCEL_TEAM_ID` e `VERCEL_PROJECT_ID` documentados em `.env.example` sem valor; log sem token; nenhum attach executado

#### Context Pack

- frente principal: backend
- superficie sensivel: sim
- risco principal: token no log ou no cliente, ou retry de um 4xx que rouba dominio de outro projeto
- repos tocados: `backend`
- fora de escopo desta task: editar DNS, chamar a API real, associar `www.ar756.com`
- prova minima desta task: vitest do cliente HTTP cobre add idempotente, retry so em 5xx e remove; grep do diff sem o token do analytics
- criterio de escalada: se a API exigir o id do projeto e ele nao estiver no ambiente, deixar a porta desligada e registrar a lacuna, sem pedir valor de segredo no chat
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Falhas, casos de borda e invariantes`
- libs obrigatorias: `node`, `security`, `patterns`, `observability`
- documentos obrigatorios: `03-design.md#Rollout, observabilidade e rollback`; `framework-libs/patterns/rules/06_senior_engineering_concepts.md#Conceitos e roteamento`; `framework-libs/security/references/secrets-and-key-management.md`
- caminhos candidatos: `art56_server_v3/src/use-cases/venue/venue-domain/`; `art56_server_v3/.env.example`; `eventhub-vista-dashboard/src/services/analytics.service.ts`
- palavras-chave ou simbolos de busca: `VenueDomainRegistrar`, `VERCEL_TOKEN`, `VITE_VERCEL_API_TOKEN`, `verified`
- testes provaveis: spec do registrar ao lado do use case de `T-01`
- nao ler por padrao: valores de `.env`, `04-tasks.md` inteiro
