# Design

## Visao geral da solucao

O hostname salvo deixa de ser um dominio anexado a SPA. Ele vira so o host das URLs que o produto copia. A pagina continua nas rotas que ja existem em `event-hub-dashboard.vercel.app`. O responsavel, no provedor do dominio, redireciona cada caminho curto para o destino absoluto que a tela mostra.

Passada transversal:

- architecture: sim. O hostname nao identifica mais a casa pelo `Host` da requisicao. A pagina segue no host padrao.
- database: nao. Reusa `venue_domain`. Sem migration.
- design: sim. O bloco Dominio troca o desafio DNS pela lista de redirects.
- observability: nao. Sem alerta novo. O sinal e a ausencia de chamada a `api.vercel.com`.
- security: sim. O write continua autorizado e deixa de usar o token da Vercel.
- patterns: sim. Save repetido do mesmo hostname continua idempotente, sem retry de rede.

## Componentes e modulos impactados

- `art56_server_v3/src/use-cases/venue/venue-domain/use-case-venue-domain.ts`: save, verify e delete nao chamam o registrar.
- `art56_server_v3/src/functions/venue-link.ts`: apresentacao, formulario e regras usam o hostname de compartilhamento.
- `eventhub-vista-dashboard/src/lib/public-venue-links.ts`, `public-venue-presentation.ts`, `public-venue-rules.ts`, `proposal-public-url.ts`, `venue-link.ts`: o mesmo contrato de URL no cliente.
- `eventhub-vista-dashboard/src/components/venue/LinkTreeShareActions.tsx`: deixa de exigir `ACTIVE`.
- `eventhub-vista-dashboard/src/components/venue/VenueDomainBlock.tsx`: lista os redirects.

## Reuso previsto

- `normalizeVenueHostname` e a unicidade por hostname.
- `EDIT_VENUE_INFO` em `SaveVenueDomainUseCase`.
- `proposalClientPath` para o destino antigo; a URL curta so troca o prefixo quando ha `publicCode` e nome do espaco.
- `VenueDomainView.status` e `hostname`, sem campo novo.

## Contratos e dados

Hostname de compartilhamento: a linha `PENDING` ou `ACTIVE` daquele espaco. Se as duas existirem, vale a `PENDING`, que ja e a linha que `viewOf` mostra hoje. `REMOVED` nao entra.

URL curta, com hostname:

| Caminho | Destino mostrado na tela |
|---|---|
| `https://{host}/links` | `https://event-hub-dashboard.vercel.app/espaco/{nome}/links` |
| `https://{host}/apresentacao` | `.../espaco/{nome}/apresentacao` |
| `https://{host}/formulario` | `.../espaco/{nome}/formulario` |
| `https://{host}/regras` | `.../espaco/{nome}/regras` |
| `https://{host}/parceiro` | `.../espaco/{nome}/parceiro` |
| `https://{host}/colaborador` | `.../espaco/{nome}/colaborador` |
| `https://{host}/orcamento/{ref}` | `.../espaco/{nome}/orcamento/{ref}` |
| `https://{host}/orcamento/{ref}/{sufixo}` | `.../espaco/{nome}/orcamento/{ref}/{sufixo}` |

`{ref}` e o mesmo de `proposalClientPath`. `{sufixo}` e `evento`, `convidados`, `colaboradores`, `programacao`, `indicacoes`, `contrato`. Na aba geral, a linha de orcamento usa o texto `{codigo}` no lugar de um orcamento real.

Sem hostname, o destino e tambem a URL gerada. Nada aponta para `https://{host}`.

`GET /venue/links/:venueId` devolve o `href` ja curto para apresentacao, formulario e regras quando ha hostname. O backend le o hostname; o cliente nao reescreve esses tres `href`.

Nao ha endpoint novo. `PUT /venue/domain/:venueId` continua o save, sem chamada externa.

## Falhas, casos de borda e invariantes

- save do mesmo hostname devolve a vista atual e nao chama o registrar;
- 409 continua se outro espaco tem o hostname em `PENDING` ou `ACTIVE`;
- verify sem rede devolve a vista atual;
- delete so marca `REMOVED` no banco;
- WhatsApp, e-mail, mapa, tour e URL colada ignoram o hostname;
- sem `publicCode`, `proposalClientUrl` fica em `/proposal/{id}/...` no host padrao;
- a rota `/links` por `Host` que ja existe nao e o mecanismo desta fatia e nao ganha caminho novo.

## Decisoes arquiteturais importantes

- opcao adotada: URL curta gerada pelo produto e redirect feito no provedor do espaco. Anexar o hostname ao projeto do dashboard foi descartado porque substitui o site que ja esta no ar.
- `ACTIVE` deixa de ser a condicao da URL. A spec `dominio-proprio-por-espaco` e o ADR 0001 tratavam o hostname ativo como host que serve `/links`. Aqui a pagina nao muda de servidor.
- `Venue.url` descartado de novo: continua o link colado do tipo SITE.
- a porta `VercelVenueDomainRegistrar` fica no repositorio e sai do caminho dos use cases. Apagar a porta nesta fatia foi descartado para o rollback nao depender de reescrever o cliente HTTP.

## Riscos e mitigacoes

- save antigo ainda chama `registrar.add`. Mitigacao: `R-02` com teste de que o registrar nao recebe chamada.
- o visitante abre a URL curta antes do redirect existir e ve o site do espaco, ou 404. Mitigacao: a tela mostra o destino; o endereco antigo permanece.
- delete chama `registrar.remove` e mexe num dominio ja anexado. Mitigacao: delete nao chama o registrar (`02-clarify.md#Premissas assumidas`).

## Rollout, observabilidade e rollback

- ordem: `T-01`, depois `T-02`, `T-03` e `T-04` em paralelo. Sem deploy request de banco.
- rollback: voltar os use cases a chamar o registrar e os geradores ao host padrao. Nao ha flag nova.
- `T-04` atualiza a frase de dominio em `topics/public-pages-and-branding.md#Riscos`.

## Estrategia de validacao

- vitest do save, do 403, do 409 e da ausencia de chamada ao registrar;
- vitest de `venueLinkHref` no backend e no frontend, com hostname e sem hostname;
- vitest dos geradores de apresentacao, regras, parceiro, colaborador e orcamento;
- vitest do markup do bloco: lista de redirects, sem texto de desafio DNS;
- sem browser de dominio real e sem chamada a `api.vercel.com`.

## Fontes

- `project/project-decisions.md#D-04`, `#D-05`
- `topics/public-pages-and-branding.md#Demais paginas publicas`
- `project/adrs/0001-hostname-ativo-identifica-o-espaco.md`
- codigo lido: `use-case-venue-domain.ts`, `venue-link.ts` nos dois repos, `public-venue-links.ts`, `public-venue-presentation.ts`, `proposal-public-url.ts`, `LinkTreeShareActions.tsx`, `VenueDomainBlock.tsx`
