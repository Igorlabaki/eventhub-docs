# Design

## Visao geral da solucao

O hostname ativo passa a identificar a casa na rota `/links`, como em `project/adrs/0001-hostname-ativo-identifica-o-espaco.md`. O backend grava o dominio, pede a associacao a Vercel e so marca `ACTIVE` quando a verificacao volta verdadeira. O frontend, no host ativo, renderiza o link tree em `/links`. Abrir e QR usam esse host. O host padrao e os caminhos antigos nao mudam.

Passada transversal:

- architecture: sim. Fronteira nova entre `Host` e casa. ADR 0001.
- database: sim. Tabela `venue_domain`, unique no hostname vivo, migration aditiva.
- design: sim. Bloco Dominio na aba geral de configuracao, com estados vazio, pendente, ativo e erro.
- observability: sim. Log de add, verify, remove e resolve miss, sem token e sem valor de DNS secreto desnecessario. Sem dashboard novo: o projeto nao tem metricas (`observability` baseline ausente).
- security: sim. Write com `EDIT_VENUE_INFO`, leitura publica so do ativo, token so no servidor.
- patterns/rules/06: sim. Add idempotente, verify repetivel, timeout e retry so em falha de rede ou 5xx. Sem fila.

## Componentes e modulos impactados

- `art56_server_v3/prisma/schema.prisma`: model `VenueDomain`
- `art56_server_v3/src/functions/venue-domain.ts`: normalizar
- `art56_server_v3/src/use-cases/venue/venue-domain/`: gravar, verificar, remover, resolver
- `art56_server_v3/src/router/venue.ts`: rotas novas
- porta `VenueDomainRegistrar`: add, verify, remove
- `eventhub-vista-dashboard/src/pages/VenueSettings.tsx`: bloco na aba `geral`
- `eventhub-vista-dashboard/src/App.tsx`: rota `/links`
- `eventhub-vista-dashboard/src/lib/axios.ts`: `PUBLIC_ROUTES`
- `eventhub-vista-dashboard/src/lib/public-venue-links.ts` e `LinkTreeShareActions.tsx`: host opcional

## Reuso previsto

- `venuePublicKeyWhere` continua para `/espaco` e `/venue`
- `GetVenueLinksUseCase` recebe a chave da casa resolvida; nao ganha hostname
- `EDIT_VENUE_INFO` e o mesmo criterio de `GetVenueLinkEditorUseCase`
- `ProtectedRoute` de `/venue/:id/settings` permanece
- cores, botao outline e aba ja existentes em `VenueSettings`

## Contratos e dados

Tabela `venue_domain`, no singular, como `venue` e `venue_link`. Isso desvia do plural em `framework-libs/database/rules/02_naming_and_conventions.md` de proposito, para nao criar um terceiro jeito de nomear tabela neste schema. Colunas no camelCase do Prisma atual (`createdAt`), nao `created_at`.

Campos: `id`, `venueId`, `hostname` (unique, chave de busca), `status` (`PENDING`, `ACTIVE`, `REMOVED`), `verificationType`, `verificationName`, `verificationValue`, `createdAt`, `updatedAt`, `activatedAt`. Relacao com `Venue` no Prisma, sem assumir FK fisica (`D-03`).

Ao remover, `hostname` unico vira `revoked:{id}` e o nome publico sai de `hostname` para nao bloquear outro espaco. A busca publica usa `hostname` igual ao `Host` e `status = ACTIVE`.

Por espaco: no maximo uma linha `ACTIVE` e uma `PENDING`. Troca cria a linha pendente e so apos verificar remove a ativa na Vercel e no banco.

Endpoints:

- `GET /venue/domain/resolve?host=` publico. 200 com `{ venueId, name }` so se `ACTIVE`. 404 no resto, corpo sem outra casa.
- `GET /venue/domain/:venueId` autenticado e membro do espaco. Devolve estado, hostname e o desafio DNS. Nao devolve token.
- `PUT /venue/domain/:venueId` com `{ hostname }`, autenticado e `EDIT_VENUE_INFO`. 400, 403 ou 409.
- `POST /venue/domain/:venueId/verify` mesma permissao. Repetivel.
- `DELETE /venue/domain/:venueId` mesma permissao. Remove o ativo, ou o pendente se nao houver ativo.

Nomes de ambiente, so nomes: `VERCEL_TOKEN`, `VERCEL_TEAM_ID`, `VERCEL_PROJECT_ID`. Entrar em `.env.example` sem valor.

Normalizacao: trim, minusculas, tirar esquema, caminho, porta, barra e ponto final. Recusar vazio, IP, `localhost` e sufixo `vercel.app`.

## Falhas, casos de borda e invariantes

- add no mesmo projeto e no mesmo hostname devolve o estado ja existente (idempotente);
- add que a Vercel recusa porque o dominio esta em outro projeto vira 409 e nao grava `ACTIVE`;
- timeout 10s; no maximo duas novas tentativas em rede ou 5xx, sem retentar 4xx;
- Vercel fora ou sem token: permanece `PENDING` ou o estado anterior, links no host padrao;
- host da requisicao em minusculas, sem porta;
- no host padrao, `/links` nao escolhe espaco.

## Decisoes arquiteturais importantes

- opcao adotada: resolver pelo hostname ativo (ADR 0001). Rewrite por espaco no `vercel.json` foi descartado porque o arquivo e estatico.
- `Venue.url` descartado como host do EventHub porque ja e o link colado do tipo SITE.
- token do analytics no browser descartado (`VITE_VERCEL_API_TOKEN`).
- apex da AR756 fora do cadastro porque ja ha 307 para `www` e o e-mail de presenca usa o apex.

## Riscos e mitigacoes

- mover `www.ar756.com` derruba o site Next.js. Mitigacao: `R-11`, nenhum task faz esse attach.
- id do projeto desconhecido. Mitigacao: registrar falso ate os tres nomes de ambiente existirem.
- `PUT /venue/update` segue sem checagem de permissao. O write novo nao copia esse atalho.

## Rollout, observabilidade e rollback

- ordem: schema no arquivo, API, tela, rota `/links`, porta Vercel. Deploy request do banco so com aprovacao, antes da API que le a tabela.
- log: `domain.add`, `domain.verify`, `domain.remove`, `domain.resolve.miss` com hostname e venueId. Nunca o token.
- rollback de aplicacao: parar de chamar a porta e ignorar a tabela devolve o comportamento atual. Rollback de linha: delete do dominio e remove na Vercel. Nao ha feature flag nova.

## Estrategia de validacao

- vitest do normalizador, do 409, do 403, do resolve 404 e do gerador com e sem host ativo;
- vitest do registrar: add repetido, 5xx com retry, 4xx sem retry, resposta sem token;
- `npx prisma validate`;
- browser, quando a API local existir: salvar hostname invalido, ver pendente sem mudar o QR, simular ativo e recarregar `/links` num host de teste que nao seja `www.ar756.com`.

## Docs determinantes

- `plans/2026-11-21-dominio-proprio-por-espaco-plan.md`
- `project/project-decisions.md` (`D-02`, `D-03`, `D-04`, `D-05`, `D-09`)
- `topics/public-pages-and-branding.md`
- `framework-libs/database/rules/02_naming_and_conventions.md` (desvio consciente de plural)
- `framework-libs/patterns/rules/06_senior_engineering_concepts.md`
- `framework-libs/security/index.md` secao de auth e segredos
