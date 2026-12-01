# Tasks

## Ordem macro

`T-01` abre o contrato do hostname sem Vercel. `T-02`, `T-03` e `T-04` dependem de `T-01` e podem rodar em paralelo. Nenhuma task cria redirect nem chama `api.vercel.com`.

## Tasks

### T-01 - Hostname de compartilhamento sem a Vercel

- objetivo: save, verify e delete gravam so no banco; `PENDING` ou `ACTIVE` e o hostname que as outras tasks leem
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-07`, `R-08`, `R-11`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: `SaveVenueDomainUseCase`, `normalizeVenueHostname`, `EDIT_VENUE_INFO`
- prompt recomendado: `normal`
- estrategia de teste: vitest do use case com registrar que falha se for chamado
- cenarios obrigatorios: hostname invalido responde 400 e nao grava; save nao chama `add`; o mesmo hostname no mesmo espaco nao cria outra linha; hostname de outro espaco responde 409; sem `EDIT_VENUE_INFO` responde 403; verify nao chama `verify`; delete marca `REMOVED` e nao chama `remove`; leitura devolve o hostname `PENDING`
- definition of done: os tres use cases de escrita nao recebem chamada de rede; a porta `VercelVenueDomainRegistrar` permanece no repositorio, sem uso nestes use cases

#### Context Pack

- frente principal: backend
- superficie sensivel: sim
- risco principal: `registrar.add` anexar o hostname ao projeto do dashboard
- repos tocados: `backend`
- fora de escopo desta task: href dos cards, tela, geradores do frontend
- prova minima desta task: vitest do use case cobre os cenarios obrigatorios e o registrador falso nao e chamado
- criterio de escalada: se gravar o hostname exigir coluna nova, parar; a premissa e reusar `venue_domain`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `node`, `patterns`
- documentos obrigatorios: `03-design.md#Decisoes arquiteturais importantes`; `03-design.md#Falhas, casos de borda e invariantes`; `framework-libs/security/references/secrets-and-key-management.md`
- caminhos candidatos: `art56_server_v3/src/use-cases/venue/venue-domain/use-case-venue-domain.ts`; `art56_server_v3/src/use-cases/venue/venue-domain/use-case-venue-domain.spec.ts`
- palavras-chave ou simbolos de busca: `registrar.add`, `markActive`, `savePending`, `EDIT_VENUE_INFO`
- testes provaveis: `use-case-venue-domain.spec.ts`
- nao ler por padrao: `04-tasks.md` inteiro, `01-spec.md`, `.env`

### T-02 - Href de apresentacao, formulario e regras no backend

- objetivo: `GET /venue/links` devolve esses tres hrefs em `https://{hostname}/{caminho}` quando ha hostname de compartilhamento, e no host padrao quando nao ha
- cobre requisitos: `R-03`, `R-04`, `R-05`, `R-10`
- depende de: `T-01`
- pode rodar em paralelo com: `T-03`, `T-04`
- reusa: `venueLinkHref` em `art56_server_v3/src/functions/venue-link.ts` e a leitura do hostname de `T-01`
- prompt recomendado: `normal`
- estrategia de teste: vitest de `venueLinkHref` e do use case de links
- cenarios obrigatorios: com hostname, apresentacao, formulario e regras usam `/apresentacao`, `/formulario` e `/regras` nesse host; sem hostname, os tres continuam em `event-hub-dashboard.vercel.app/espaco/{nome}/...`; WhatsApp, mapa e URL colada nao usam o hostname; o endereco antigo nao e apagado das rotas
- definition of done: o use case de links le o hostname do espaco; nenhum href de card externo muda

#### Context Pack

- frente principal: backend
- superficie sensivel: sim
- risco principal: trocar o href de um link colado ou do WhatsApp
- repos tocados: `backend`
- fora de escopo desta task: parceiro, colaborador, orcamento, tela de configuracao, chamada a Vercel
- prova minima desta task: vitest do use case de links com hostname e sem hostname
- criterio de escalada: se o use case de links nao tiver de onde ler o hostname, usar o repositorio de `T-01`; nao criar tabela
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `node`
- documentos obrigatorios: `03-design.md#Contratos e dados`; `topics/public-pages-and-branding.md#Demais paginas publicas`
- caminhos candidatos: `art56_server_v3/src/functions/venue-link.ts`; `art56_server_v3/src/use-cases/venue/venue-links/`
- palavras-chave ou simbolos de busca: `PUBLIC_HOST`, `venueLinkHref`, `PRESENTATION`, `BUDGET_FORM`, `RULES`
- testes provaveis: `use-case-venue-links.spec.ts`, `venue-link.spec.ts`
- nao ler por padrao: `04-tasks.md` inteiro, `security`, `.env`

### T-03 - Geradores de URL no dashboard

- objetivo: abrir, QR, copia e os helpers do cliente usam a mesma URL curta, e o orcamento sem codigo fica no host padrao
- cobre requisitos: `R-03`, `R-04`, `R-05`, `R-06`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`, `T-04`
- reusa: `publicVenueLinksShareUrl`, `proposalClientPath`, `LinkTreeShareActions`
- prompt recomendado: `normal`
- estrategia de teste: vitest dos helpers e de que o link tree aceita hostname `PENDING`
- cenarios obrigatorios: com hostname, links, apresentacao, formulario, regras, parceiro e colaborador usam `https://{host}/{caminho}`; orcamento com codigo usa `/orcamento/{ref}` e os seis sufixos; sem codigo, a URL fica em `/proposal/{id}/...` no host padrao; sem hostname, o prefixo `/espaco/{nome}` no host padrao permanece; `LinkTreeShareActions` nao descarta `PENDING`
- definition of done: os helpers do frontend e o `venue-link.ts` do dashboard seguem a tabela de `03-design.md#Contratos e dados`

#### Context Pack

- frente principal: frontend
- superficie sensivel: sim
- risco principal: gerar `https://{host}/orcamento` sem codigo, ou exigir `ACTIVE`
- repos tocados: `frontend`
- fora de escopo desta task: href devolvido pela API, bloco Dominio, Vercel
- prova minima desta task: vitest dos geradores com hostname, sem hostname e sem codigo publico
- criterio de escalada: se um botao de copia nao receber o hostname, ler `getVenueDomain` como `LinkTreeShareActions` ja faz; nao inventar outro estado
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `react`
- documentos obrigatorios: `03-design.md#Contratos e dados`; `02-clarify.md#Premissas assumidas`
- caminhos candidatos: `eventhub-vista-dashboard/src/lib/public-venue-links.ts`; `eventhub-vista-dashboard/src/lib/public-venue-presentation.ts`; `eventhub-vista-dashboard/src/lib/public-venue-rules.ts`; `eventhub-vista-dashboard/src/lib/proposal-public-url.ts`; `eventhub-vista-dashboard/src/lib/venue-link.ts`; `eventhub-vista-dashboard/src/components/venue/LinkTreeShareActions.tsx`
- palavras-chave ou simbolos de busca: `publicVenueLinksShareUrl`, `proposalClientUrl`, `publicVenuePartnerShareUrl`, `publicVenueCrewShareUrl`, `status === "ACTIVE"`
- testes provaveis: `public-venue-links.test.tsx`, `public-venue-presentation.test.ts`, `public-venue-rules.test.ts`, `proposal-public-url.test.ts`, `venue-link.test.ts`
- nao ler por padrao: `04-tasks.md` inteiro, `security`, `.env`

### T-04 - Lista de redirects na aba geral

- objetivo: depois do hostname salvo, a aba geral mostra cada caminho curto e o destino no host padrao, sem desafio DNS
- cobre requisitos: `R-09`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`, `T-03`
- reusa: `VenueDomainBlock` e a aba `geral` de `VenueSettings`
- prompt recomendado: `smart`
- estrategia de teste: vitest do markup do bloco
- cenarios obrigatorios: sem hostname, o bloco nao lista destinos; com hostname, aparecem os sete caminhos da casa e a linha de orcamento com `{codigo}`; o texto nao contem desafio DNS nem `cname.vercel-dns.com`; erro 400 continua na tela
- definition of done: bloco atualizado; a frase de dominio em `topics/public-pages-and-branding.md#Riscos` descreve URL curta mais redirect externo, nao host ativo servindo `/links`

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: a lista ensinar a apontar o dominio inteiro para a Vercel
- repos tocados: `frontend`
- fora de escopo desta task: criar o redirect no provedor, mudar geradores, chamar a Vercel
- prova minima desta task: vitest do bloco com hostname mostra o destino de `/links` no host padrao e nao mostra desafio DNS
- criterio de escalada: se a aba geral nao for o lugar da lista, parar; o bloco ja esta nessa aba
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios: `03-design.md#Contratos e dados`; `framework-libs/design/index.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/venue/VenueDomainBlock.tsx`; `eventhub-vista-dashboard/src/pages/VenueSettings.tsx`; `eventhub-vista-dashboard/src/pages/VenueSettings.test.tsx`
- palavras-chave ou simbolos de busca: `Desafio DNS`, `data-venue-domain`, `VenueDomainBlock`
- testes provaveis: `VenueSettings.test.tsx`
- nao ler por padrao: `04-tasks.md` inteiro, `security`, `.env`
