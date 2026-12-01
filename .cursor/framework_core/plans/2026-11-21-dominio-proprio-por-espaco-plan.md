# Plano de Descoberta

## Identificacao

- nome do plano: dominio proprio por espaco
- data: 2026-11-21
- origem: conversa livre (`fw:discover modo: plano`)
- status: promovido

## Problema e objetivo

O responsavel por um espaco precisa publicar as paginas publicas do EventHub no dominio da casa. A prova nomeada e a AR756: depois da ativacao, `https://www.ar756.com/links` abre a mesma pagina que hoje esta em `https://event-hub-dashboard.vercel.app/espaco/AR756/links`, com `/links` permanecendo na barra. Links copiados e QR codes passam a usar o dominio ativo. Sem dominio ativo, o endereco continua o padrao. Os enderecos antigos continuam abrindo.

Hoje nao existe campo, tabela nem fluxo de dominio proprio. O host publico esta fixo em `https://event-hub-dashboard.vercel.app` no frontend e no backend. `www.ar756.com` ja responde outro site.

## Resultado esperado e prova

- um responsavel com permissao grava `www.ar756.com` para o espaco AR756;
- o dominio so entra nos links gerados depois de verificado, associado ao projeto certo e com HTTPS;
- acesso direto e recarregamento de `https://www.ar756.com/links` mostram o link tree da AR756 e a barra continua em `/links`;
- o QR e o link de compartilhamento do link tree usam `https://www.ar756.com/links`;
- `https://event-hub-dashboard.vercel.app/espaco/AR756/links` e o alias `/venue/{id}/links` continuam abrindo a mesma pagina;
- um segundo espaco com outro dominio ativo nao ve a AR756;
- sem dominio ativo, copiar e gerar QR continuam no host padrao;
- remover ou desativar o dominio devolve a geracao ao host padrao e o host antigo deixa de resolver esse espaco;
- quem nao tem a permissao recebe recusa no backend.

A primeira entrega prova so `/links`. As outras paginas reaproveitam o mesmo resolvedor e o mesmo gerador de URL numa entrega seguinte.

## Decisoes tomadas

| Decisao | Escolha | Alternativas descartadas | Por que |
|---|---|---|---|
| Onde guardar | tabela nova, aditiva, um hostname por espaco, unico no banco | reutilizar `Venue.url`; coluna solta sem estado | `Venue.url` e o site colado do tipo SITE (`venue-link.ts`); misturar os dois faz o card Site e o host do EventHub serem a mesma coisa |
| Normalizacao | minusculas, sem esquema, caminho, porta, barra ou ponto final; recusar IP, `localhost`, `*.vercel.app` e vazio | guardar o texto digitado | a chave de busca e o `Host` da requisicao |
| Propriedade | so fica ativo depois do desafio de verificacao da Vercel e do certificado HTTPS | ativar ao salvar o texto; confirmar so por e-mail | salvar o nome nao prova controle do DNS |
| Resolucao | leitura publica por hostname so com estado ativo | cair no espaco padrao quando o host e desconhecido | dominio pendente, removido ou desconhecido nao pode abrir outra casa |
| Rota curta | a SPA le o `Host` e, se for dominio ativo, trata `/links` como o link tree daquele espaco | rewrite fixo no `vercel.json` por espaco | o rewrite atual e um catch-all estatico; um mapa por inquilino exigiria novo deploy a cada dominio |
| URLs antigas | rotas `/espaco/...` e `/venue/...` permanecem no host padrao | redirecionar o host padrao para o dominio da casa | links ja enviados precisam continuar abrindo |
| Segredo da Vercel | token só no backend, nome novo, nunca `VITE_VERCEL_API_TOKEN` | reutilizar o token que o bundle do analytics ja expoe | `analytics.service.ts` manda o token no navegador; dominio nao pode repetir isso |
| Permissao de escrita | `EDIT_VENUE_INFO` checada no backend | so esconder o campo na tela | a rota de configuracao ja exige essa permissao; `PUT /venue/update` e `PUT /venue/update/info` hoje so exigem login (`D-05`) |
| Primeira pagina | `/links` | publicar todas as paginas publicas no mesmo passo | o pedido nomeia `/links`; o gerador unico serve as demais depois |

Decisao arquitetural: hostname ativo vira a chave publica do espaco ao lado do nome e do UUID. Promover para `project/adrs/` na spec, nao neste plano.

## Stack e tecnologias

- frontend: React 18 e Vite, lib `react`; rota nova em `App.tsx` e gerador em `src/lib/`. Segue o default do projeto. Nao cria terceira forma de estado.
- backend: Express 4, lib `node` na variante declarada em `active-libs.md`. Router, use case, repository e Zod. Segue `D-02`.
- banco: Prisma 5 e PlanetScale, lib `database`. Migration aditiva e deploy request na `main`. Segue `D-03` e `D-09`.
- borda: o `vercel.json` do frontend ja entrega `index.html` para qualquer caminho. Nao ha middleware no repositorio. A rota curta fica no cliente porque o projeto e SPA, nao Next.
- Vercel: API de projeto `POST /v10/projects/{idOrName}/domains`, verificacao `POST /v9/projects/{idOrName}/domains/{domain}/verify` e remocao `DELETE /v9/projects/{idOrName}/domains/{domain}`. Documentacao de plataformas multi-tenant: cada dominio recebe certificado proprio depois de adicionado. DNS de `www` e CNAME para o alvo do projeto quando o DNS nao esta na Vercel; `vercel dns add` so vale se os nameservers forem da Vercel.
- desvio consciente: nao ha `default-stack.md` de provedor de dominio. A chamada a API da Vercel e integracao nova e fica atras de um use case, com o token fora do cliente.

## Abordagem

### O que o codigo faz hoje

O espaco nasce em `POST /venue/create` e e editado em `PUT /venue/update` e `PUT /venue/update/info`. O nome e unico (`Venue.name`). A tela de configuracao e `/venue/:id/settings`, com `ProtectedRoute` em `EDIT_VENUE_INFO`. O backend desses dois writes so chama `ensureAuthenticate`. A edicao do link tree checa `EDIT_VENUE_INFO` em `GetVenueLinkEditorUseCase`; criar, ordenar e ocultar link checam `EDIT_VENUE_SITE`.

A pagina publica descobre a casa pela chave da URL. `venuePublicKeyWhere` trata UUID como id e qualquer outra string como `name`. `PrismaVenueLinkRepository.findByKey` usa essa chave. `GET /venue/links/:venueId` e publico. `getSelectedVenue` tambem aceita o nome quando nao ha `userId`.

Nao ha coluna de dominio proprio. O host dos links internos esta duplicado:

- `eventhub-vista-dashboard/src/lib/public-venue-links.ts` (`publicVenueLinksShareUrl`);
- `public-venue-presentation.ts`, `public-venue-rules.ts` e `proposal-public-url.ts` (`PROPOSAL_PUBLIC_HOST`);
- `art56_server_v3/src/functions/venue-link.ts` (`PUBLIC_HOST` dentro de `venueLinkHref`).

`eventhub-vista-dashboard/vercel.json` reescreve `/(.*)` para `/index.html`. Por isso `/espaco/AR756/links` devolve o HTML da SPA (observado: `200`, `index.html`, cerca de 1395 bytes). Nao existe rota React para `/links` sem o prefixo `/espaco` ou `/venue`. `PUBLIC_ROUTES` em `src/lib/axios.ts` cobre `/espaco/:id/links` e `/venue/:id/links`. Um `401` fora dessa lista manda o visitante para `/login`.

O backend em `art56_server_v3/vercel.json` manda todo caminho para `src/server.ts`. CORS esta aberto (`origin: "*"` em `server.ts`).

### Inventario dos links publicos

| Pagina | Rota atual | Origem da URL | Compartilhamento | Rota proposta com dominio ativo | Arquivos e simbolos | Dependencia |
|---|---|---|---|---|---|---|
| Link tree | `/espaco/:id/links` e `/venue/:id/links` | `publicVenueLinksShareUrl`; os cards internos vem de `venueLinkHref` | Abrir em `LinkTreeShareActions` e QR (`QRCodeSVG`). Nao ha botao de copiar o endereco do link tree | `https://{host}/links` | `VenueLinks.tsx`, `VenueLinkTree.tsx`, `VenueLinkEditor.tsx`, `LinkTreeShareActions.tsx`, `public-venue-links.ts`, `GET /venue/links/:venueId` | primeira entrega |
| Apresentacao | `/espaco/:id/apresentacao` e `/venue/:id/apresentacao` | `publicVenuePresentationShareUrl` e `venueLinkHref` `PRESENTATION` | item externo da sidebar em `VenueNav` | `https://{host}/apresentacao` | `VenuePresentation`, `public-venue-presentation.ts`, `GET /venue/presentation/:venueId` | mesma peca de host; fora da primeira entrega |
| Formulario | `/espaco/:id/formulario` e `/venue/:id/form` | `publicVenueBudgetFormShareUrl` e `venueLinkHref` `BUDGET_FORM` | copia em `VenueBudgets.tsx` | `https://{host}/formulario` | `ProposalForm`, `public-venue-presentation.ts` | fora da primeira entrega |
| Regras | `/espaco/:id/regras` e `/venue/:id/rules/view` | `publicVenueRulesShareUrl` e `venueLinkHref` `RULES` | copia em `VenueRules.tsx` | `https://{host}/regras` | `PublicVenueRulesPage`, `public-venue-rules.ts`, `GET /venue-rule/public/:venueId` | fora da primeira entrega |
| Parceiro | `/espaco/:id/parceiro` e `/venue/:id/partner-form` | `publicVenuePartnerShareUrl` | copia em `VenueContacts.tsx` | `https://{host}/parceiro` | `PartnerForm` | fora da primeira entrega |
| Colaborador | `/espaco/:id/colaborador` e `/venue/:id/crew-form` | `publicVenueCrewShareUrl` | copia em `VenueContacts.tsx` | `https://{host}/colaborador` | `CrewForm` | fora da primeira entrega |
| Orcamento | `/espaco/:venueName/orcamento/:ref` e `/proposal/:id/view` | `proposalClientUrl` | copia em `ProposalDetails.tsx`; dialogo `SendProposalDialog`; preview em `EmailTab.tsx` | `https://{host}/orcamento/{ref}` | `proposal-public-url.ts` | decisao de escopo: o link e da proposta, nao so da casa |
| Evento e listas | sufixos `evento`, `convidados`, `colaboradores`, `programacao`, `indicacoes`, `contrato`; aliases `/proposal/:id/links`, `guest-list`, `staff-list`, `schedule-list`, `indications`, `person-contract`, `b2b-contract` | `proposalClientUrl` e caminhos relativos em `eventLinkDestinations` | copia em `ProposalEventLinkShare.tsx`, `person-list.tsx`, `schedule-list.tsx`, `SendSuppliers.tsx`, `ProposalContractForm.tsx` | o mesmo sufixo no host ativo | `event-link.ts`, `proposal-public-url.ts` | decisao de escopo |
| E-mail de orcamento no backend | `{Venue.url}/orcamento/byId/{id}` | HTML fixo | `SendProposalToEmailCase` | nao usar este campo como dominio do EventHub | `use-case-send-proposal-to-email.ts` | fora; o href nao aponta para o dashboard |
| E-mail de presenca | `https://ar756.com/confirmAttendeceEmail/{id}` | HTML fixo | `SendAttendeceConfirmationEmailCase` | nao entra no gerador | o mesmo arquivo; o apex ja redireciona para `www` | fora; hoje `/confirmAttendeceEmail/...` em `www` responde 404 |
| Reset de senha | `https://event-hub-dashboard.vercel.app/reset-password` | HTML fixo | `send-forgot-password-email.ts` | permanece no host padrao | o mesmo arquivo | fora |
| Google Calendar | `FRONTEND_URL` | env, com fallback | redirect em `integrations-google-calendar.ts` e link em `google-calendar-sync-service.ts` | permanece | nomes de env ja no mapa de infra | fora |
| WhatsApp, e-mail, mapa, tour e redes coladas | destinos externos | `venueLinkHref` | cards do link tree | nao mudam de host | `venue-link.ts` nos dois repos | fora |

Navegacao entre paginas do link tree usa o `href` absoluto devolvido pela API. Quem abrir o link tree num dominio proprio e clicar em Apresentacao, Formulario ou Regras ainda cai no host padrao ate a entrega dessas paginas. Os cliques internos do evento usam caminho relativo (`eventLinkDestinations`), entao passam a ficar no host da pagina quando essa pagina for servida no dominio curto.

### O que a Vercel ja mostra

Leitura em 2026-11-21, sem alterar projeto, DNS nem ambiente:

- `www.ar756.com` tem CNAME `cname.vercel-dns.com`. `https://www.ar756.com/` responde `200` com `X-Powered-By: Next.js`, `X-Matched-Path: /` e titulo "AR756 - Casa para eventos em Sao Paulo". Nao e a SPA do dashboard.
- `https://www.ar756.com/links` responde `404` do Next (`X-Matched-Path: /404`).
- `https://ar756.com/` responde `307` para `https://www.ar756.com/`.
- `https://event-hub-dashboard.vercel.app/espaco/AR756/links` responde a SPA (`index.html`).
- a lista de projetos do time `igorlabakis-projects` (`team_1O2vZiXo8ptYSUzU8Uz9eYuo`) voltou 403 no MCP. Nao foi pedida nova autorizacao. O projeto dono de `www.ar756.com` e o id do projeto `event-hub-dashboard` ficam como lacuna. O alias `event-hub-dashboard.vercel.app` so indica o nome publico da SPA.

Documentacao oficial consultada (dominios de plataforma e REST de projeto):

- adicionar dominio devolve `verified: false` e um desafio, em geral TXT, quando a conta ainda nao controla o dominio;
- verificar e um POST separado; remover e um DELETE no projeto;
- depois de associado, a Vercel tenta emitir um certificado proprio daquele hostname;
- para `www` com DNS fora da Vercel, o registro e CNAME no provedor do cliente. A API de DNS da Vercel nao grava a zona de um dominio que nao esta na conta;
- o limite numerico de dominios por plano nao apareceu nos trechos recuperados. Lacuna antes de prometer muitos espacos.

### Ativacao manual e ativacao por API

| Caminho | O que depende | Quem faz | Impacto |
|---|---|---|---|
| Manual no painel da Vercel | uma pessoa com acesso ao time adiciona o dominio, copia o desafio e o CNAME, e marca ativo no EventHub | operacao do EventHub, mais o responsavel no DNS | serve para um dominio e para destravar a AR756. Nao escala, o estado fica fora do produto e o erro de colar o dominio no projeto errado e facil |
| API no backend | token de servidor com escopo no time e no projeto da SPA; o responsavel cola o DNS que a API devolver | o produto pede a associacao; o responsavel publica CNAME e TXT no provedor dele | cada casa pede o seu dominio. O token nao pode ir para o browser. Troca e remocao passam pelo mesmo use case. Rate limit, dominio ja usado em outro projeto e falha de certificado precisam aparecer na tela |

Recomendacao: API no backend, com o mesmo contrato de estados para um modo manual de contingencia. A recomendacao nao fecha a decisao: o acesso ao time esta 403 e o dono do token nao esta documentado (`DR-01`).

Premissa para a spec nao travar: desenhar o fluxo pela API e deixar o primeiro attach de `www.ar756.com` atras de confirmacao humana, porque esse hostname ja e o site Next.js.

### Cadastro ate a remocao

1. O responsavel grava o hostname. O backend normaliza, recusa host invalido e recusa hostname ja ligado a outro espaco (`409`).
2. O estado fica pendente. Links e QR continuam no host padrao.
3. O backend pede a associacao ao projeto da SPA e guarda o desafio DNS devolvido, sem gravar o token.
4. A tela mostra o CNAME de `www` e o TXT de verificacao. O EventHub nao altera a zona do cliente.
5. Um novo pedido de verificacao consulta a Vercel. Ativo exige dominio verificado e HTTPS emitido. So entao o gerador usa o host.
6. Troca: o hostname novo nasce pendente; o antigo continua ativo ate o novo ser verificado; ai o antigo sai do projeto e da tabela. Dois ativos ao mesmo tempo para a mesma casa nao entram nesta entrega.
7. Remocao: tira o dominio do projeto, marca removido e o gerador volta ao host padrao. O endereco antigo no host padrao continua valendo.

### Dominio para espaco e rota curta

- `GET` publico por hostname devolve o id e o nome so quando o estado e ativo. Pendente, removido e desconhecido respondem ausencia, nunca outra casa.
- No host padrao, `/links` nao escolhe espaco.
- No host ativo, `/links` renderiza `VenueLinks` com a chave daquela casa. O catch-all do `vercel.json` ja permite abrir e recarregar, desde que o dominio esteja no projeto da SPA.
- `PUBLIC_ROUTES` precisa incluir `/links` no host proprio, senao um `401` da API manda o visitante ao login.
- Os cards do link tree, na primeira entrega, podem continuar apontando para o host padrao. O QR e o abrir do link tree usam o host ativo.

### Casos negativos

- hostname desconhecido, pendente ou removido: pagina explicando que o dominio nao esta ativo, sem dados de outro espaco;
- dois espacos com o mesmo hostname: o segundo recebe conflito e nada e associado na Vercel;
- usuario autenticado sem `EDIT_VENUE_INFO`: `403` no write, mesmo que a tela seja aberta direto;
- dominio ainda pendente: copiar e QR permanecem em `event-hub-dashboard.vercel.app`.

### Sequencia entre repositorios

1. `backend`: schema, normalizacao, unicidade, estados, leitura publica por host e write com permissao. Ainda sem chamar a Vercel se o token nao existir; a porta da API fica no use case.
2. `frontend`: campo na configuracao, estados pendente e ativo, rota `/links` condicionada ao host e gerador do link tree (`publicVenueLinksShareUrl` e `LinkTreeShareActions`).
3. `backend`: associacao, verificacao e remocao na Vercel, com o nome do projeto confirmado.
4. Prova conjunta no browser, com o attach de `www.ar756.com` so depois da confirmacao de substituir ou conviver com o site Next.
5. Entrega seguinte, fora deste recorte: o mesmo host em apresentacao, formulario, regras, parceiro, colaborador e, se a decisao de escopo fechar, orcamento e paginas do evento.

`fw:split` so depois da spec. Os `repo-id` sao `backend` e `frontend`.

### Validacao

- vitest do normalizador, da unicidade, do `403`, do host desconhecido e do gerador com e sem dominio ativo;
- `prisma validate` e migration so no arquivo ate um deploy request aprovado;
- no browser: digitar o dominio, ver o desafio, nao ver o host nos links antes de ativo;
- com dominio ativo de teste que nao seja o site atual da AR756: abrir e recarregar `/links`, conferir QR e o link aberto, abrir o endereco antigo, remover e ver o gerador voltar ao padrao;
- dois espacos com dominios diferentes nao cruzam conteudo;
- `www.ar756.com` so entra nessa prova depois da decisao sobre o site Next.js que ja responde nesse host.

## Fora deste plano

- servir apresentacao, formulario, regras, parceiro, colaborador, orcamento, contrato e paginas do evento no dominio curto;
- comprar dominio, mudar nameserver ou editar a zona DNS da AR756;
- reescrever o site Next.js que hoje esta em `www.ar756.com`;
- trocar o href do e-mail de orcamento, do e-mail de presenca, do reset de senha ou do Google Calendar;
- unificar `PUBLIC_ROUTES` alem do que `/links` no host proprio exigir;
- fechar CORS, o token do analytics ou `D-04`.

## Riscos e dependencias

- mover `www.ar756.com` para a SPA derruba a home Next.js que esta no ar. O apex ja redireciona para `www`. Isso bloqueia a prova nomeada, nao o desenho generico;
- o MCP nao leu os projetos do time. Sem o id do projeto da SPA e sem token de servidor, a ativacao por API nao sai do papel;
- limite de dominios do plano nao confirmado na documentacao recuperada;
- `PUT /venue/update` nao autoriza por permissao. O write do dominio nao pode seguir esse atalho;
- hrefs absolutos do link tree continuam no host padrao na primeira entrega. Isso e visivel e aceito;
- migration de producao continua exigindo deploy request nomeado. Este plano nao aplica schema;
- `D-04` segue com ambientes e donos de dominio sem documento.

## Perguntas em aberto

1. A primeira entrega fica so em `/links`? Premissa: sim. As outras paginas entram depois, reusando host e gerador.
2. A ativacao e pela API ou manual? Premissa: API no backend; manual fica como contingencia se o token do time nao for concedido.
3. `www.ar756.com` pode deixar de ser o site Next.js atual? Premissa: nao mover esse hostname ate o responsavel confirmar. A spec desenha o mecanismo e deixa o attach da AR756 num gate humano.
4. O apex `ar756.com` tambem e cadastrado? Premissa: nao. Ele ja redireciona para `www` e o e-mail de presenca usa o apex.
5. A permissao de gravar o dominio e `EDIT_VENUE_INFO`? Premissa: sim, checada no backend. `EDIT_VENUE_SITE` ficaria para uma decisao posterior se o time quiser separar site de cadastro.

## Derivacao

- o plano vira um `task-request` de faixa C, candidato a spec. Nao vira lote: ha um objetivo so, com ordem interna de schema, tela, rota e Vercel.
- derivou: `task-requests/dominio-proprio-por-espaco-request.md` e `specs/2026-11-21-dominio-proprio-por-espaco/`
- slug sugerido da spec: `specs/2026-11-21-dominio-proprio-por-espaco/`
- a spec foi criada em `specs/2026-11-21-dominio-proprio-por-espaco/`. Nao executar `fw:run` antes de `fw:review`.

## Operacao

- tipo: `plan`
- status: `promovido`
- decisao arquitetural detectada: `sim`, registrada em `project/adrs/0001-hostname-ativo-identifica-o-espaco.md`
- proximo passo: `ver spec`
- promovido para: `specs/2026-11-21-dominio-proprio-por-espaco/`
- entrada publica recomendada: `fw:review`
