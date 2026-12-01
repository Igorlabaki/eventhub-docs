# Solicitacao da Tarefa

## Nome sugerido da tarefa

Dominio proprio do espaco, com a primeira pagina em `/links`

## Resumo da solicitacao

O responsavel pelo espaco cadastra um dominio, por exemplo `www.ar756.com`. Depois da ativacao, `https://www.ar756.com/links` abre o link tree que hoje esta em `https://event-hub-dashboard.vercel.app/espaco/AR756/links`, e a barra permanece em `/links`. O abrir e o QR desse link tree usam o dominio ativo. Sem dominio ativo, o EventHub continua no host padrao. Os enderecos antigos continuam abrindo.

O levantamento, a comparacao entre ativacao manual e API e o inventario dos links estao em `plans/2026-11-21-dominio-proprio-por-espaco-plan.md`. Este request nao reabre essas escolhas.

## Context Pack

- frente principal: contrato entre `frontend` e `backend` para cadastrar, ativar e resolver o dominio do espaco, com a pagina publica `/links`
- superficie sensivel: sim — rota publica nova, autorizacao de escrita e token da Vercel no servidor
- risco principal: associar `www.ar756.com` ao dashboard substitui o site Next.js que ja responde nesse host; um host desconhecido nao pode abrir outro espaco
- repos tocados: `backend` (`art56_server_v3/`) e `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: apresentacao, formulario, regras, parceiro, colaborador, orcamento, contrato e paginas do evento no dominio curto; compra ou edicao de DNS; attach real de `www.ar756.com`; reutilizar `VITE_VERCEL_API_TOKEN`
- prova minima desta execucao: a spec, nao este request. Na execucao futura, abrir e recarregar `/links` num dominio de teste ativo mostra o link tree certo, o QR usa esse host, o endereco antigo no host padrao continua, e o write sem `EDIT_VENUE_INFO` responde 403
- criterio de escalada: este request ja e faixa C; nao executar por `fw:run`
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `plans/2026-11-21-dominio-proprio-por-espaco-plan.md#Decisoes tomadas`
- libs obrigatorias: `node`, `react`, `database`, `security`, `patterns`, `design`, `observability`
- documentos obrigatorios: `plans/2026-11-21-dominio-proprio-por-espaco-plan.md#Abordagem`; `project/project-decisions.md#D-04`; `project/project-decisions.md#D-05`; `project/project-decisions.md#D-09`; `topics/public-pages-and-branding.md#Demais paginas publicas`
- caminhos candidatos: `art56_server_v3/src/functions/venue-link.ts`; `art56_server_v3/src/functions/venue-public-key.ts`; `art56_server_v3/prisma/schema.prisma` (`model Venue`); `eventhub-vista-dashboard/src/lib/public-venue-links.ts`; `eventhub-vista-dashboard/src/components/venue/LinkTreeShareActions.tsx`; `eventhub-vista-dashboard/src/App.tsx`; `eventhub-vista-dashboard/vercel.json`; `eventhub-vista-dashboard/src/lib/axios.ts` (`PUBLIC_ROUTES`)
- palavras-chave ou simbolos de busca: `PUBLIC_HOST`, `publicVenueLinksShareUrl`, `venuePublicKeyWhere`, `EDIT_VENUE_INFO`, `LinkTreeShareActions`, `VITE_VERCEL_API_TOKEN`
- testes provaveis: vitest do normalizador e do gerador de URL; vitest de 403 e de host desconhecido; `npx prisma validate`; browser de `/links` so com dominio de teste que nao seja o site atual da AR756
- nao ler por padrao: valores de `.env`; specs de link tree ja concluidas, salvo o gerador de URL citado no plano

## Contexto informado na entrada

Pedido em chat, modo plano. O resultado nomeado e o responsavel da AR756 cadastrar `www.ar756.com` e, apos a ativacao, ver o link tree em `https://www.ar756.com/links`. Links compartilhados e QR usam o dominio ativo. Sem dominio, permanece o endereco padrao. Links antigos continuam. A sessao para no plano e no request.

## Problema atual

Nao ha cadastro de dominio do espaco. Os links publicos nascem com o host fixo `event-hub-dashboard.vercel.app`. A SPA nao tem rota `/links` solta. `www.ar756.com` ja e outro site Next.js na Vercel, e `/links` nesse host responde 404. O time da Vercel nao foi lido: o MCP devolveu 403 para `igorlabakis-projects`.

## Objetivo da mudanca

Com um dominio ativo, o link tree daquele espaco abre em `https://{dominio}/links` no acesso direto e no recarregamento, e o abrir e o QR usam esse endereco; sem dominio ativo, a geracao continua no host padrao e os links antigos seguem validos.

## Escopo inicial percebido

Capacidade nova em dois repositorios, com schema, permissao, integracao Vercel e roteamento por `Host`. A primeira fatia visivel e o cadastro mais `/links`. O detalhe de estados, DNS, HTTPS, colisao e paginas fora da fatia esta no plano.

## Itens incluidos neste request

- cadastro, normalizacao, unicidade e estados do dominio, com write autorizado no backend;
- associacao, verificacao, troca e remocao no projeto da SPA, pelo caminho recomendado no plano;
- leitura publica hostname para espaco apenas quando ativo;
- rota `/links` no dominio ativo, incluindo acesso direto e recarregamento, sem trocar a barra;
- abrir e QR do link tree no dominio ativo, e no host padrao quando nao houver dominio ativo;
- preservacao de `/espaco/{nome}/links` e `/venue/{id}/links`;
- testes negativos de autorizacao, dominio desconhecido, pendente, removido e colisao entre espacos.

## Requisitos implicitos ja visiveis

- nao ler nem gravar valores de `.env`; o token da Vercel e nome novo de servidor;
- migration aditiva, aplicada na `main` do PlanetScale so por deploy request aprovado;
- permissao nova ou reutilizada existe no backend, no enum, na rota e na sidebar quando a tela exigir, com backfill se for permissao nova;
- a premissa atual reutiliza `EDIT_VENUE_INFO` e passa a checar essa permissao no write do dominio;
- `PUBLIC_ROUTES` precisa aceitar `/links` no host proprio para um 401 nao ir ao login;
- dois espacos com dominios distintos nao compartilham pagina;
- remover o dominio devolve a geracao ao host padrao.

## Casos de erro e borda ja percebidos

- hostname vazio, com caminho, com porta, IP, `localhost` ou `*.vercel.app`: recusa, sem gravar;
- o mesmo hostname em dois espacos: 409 e sem chamada que roube o dominio do outro;
- usuario sem `EDIT_VENUE_INFO`: 403 no write;
- dominio pendente ou removido: links e QR no host padrao; o host nao mostra o espaco;
- host apontando para a Vercel mas ausente na tabela: nao escolhe a AR756 nem outro espaco;
- `www.ar756.com` ja serve o site institucional; attach nesse nome fica no gate humano do plano;
- cards de Apresentacao, Formulario e Regras dentro do link tree continuam no host padrao nesta fatia.

## Dependencias

- plano `plans/2026-11-21-dominio-proprio-por-espaco-plan.md`;
- confirmacao humana antes de mover `www.ar756.com` (`DR-10`);
- token e projeto da Vercel do dashboard, ainda nao lidos (`DR-09`);
- deploy request do PlanetScale quando a spec for executada e aprovada; nao nesta sessao;
- `fw:split` depois da spec, com `repo-id` `backend` e `frontend`.

## Restricoes e cuidados

- nao alterar codigo, schema aplicado, DNS, projeto Vercel nem ambiente nesta demanda;
- nao promover este request para spec nesta sessao;
- nao usar o token do analytics no navegador para criar dominio;
- nao tratar `Venue.url` como dominio do EventHub;
- superficie sensivel: autonomia no maximo `L2`.

## Perguntas em aberto

1. A primeira entrega fica restrita a `/links`? Premissa: sim.
2. A ativacao usa a API da Vercel a partir do backend? Premissa: sim; o painel manual so cobre a falta do token.
3. O site Next.js de `www.ar756.com` pode ser substituido? Premissa: nao, ate confirmacao. O mecanismo nasce sem esse attach.
4. O apex entra no cadastro? Premissa: nao.
5. A permissao de gravar e `EDIT_VENUE_INFO`? Premissa: sim, com checagem no backend.

## Prioridade sugerida

Alta para o desenho. A prova em `www.ar756.com` espera o gate do site que ja esta no ar.

## Faixa sugerida para task workflow

- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

Faixa C porque cria uma capacidade de negocio, atravessa `backend`, `frontend`, schema e a Vercel, tem ordem interna e rollout com gate.

## Candidato a spec

- `sim`
- motivo: fluxo novo de dominio, dados, autorizacao, roteamento publico e integracao externa. Nao cabe numa task isolada.

## Sugestao de slug da spec

- `framework_core/specs/2026-11-21-dominio-proprio-por-espaco/`

## Sugestao de nome do arquivo

- `dominio-proprio-por-espaco-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-11-21-dominio-proprio-por-espaco/`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `necessaria`
- origem: `plans/2026-11-21-dominio-proprio-por-espaco-plan.md`
