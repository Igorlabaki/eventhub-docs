# Clarify

## Perguntas criticas

- A primeira entrega fica so em `/links`? Premissa: sim (`DR-08`). Risco se errada: a spec precisa de novas rotas curtas antes de executar `T-03`.
- A ativacao usa a API da Vercel no backend? Premissa: sim (`DR-09`). Risco se errada: `T-04` vira instrucao manual e o estado ativo passa a ser marcado por uma pessoa.
- `www.ar756.com` pode sair do site Next.js atual? Premissa: nao (`DR-10`). Risco se errada: a prova nomeada no chat continua bloqueada ate uma spec de corte.
- O apex entra no cadastro? Premissa: nao. Risco se errada: o 307 ja existente de `ar756.com` para `www` passa a ser redesenhado.
- A permissao de gravar e `EDIT_VENUE_INFO`? Premissa: sim. Risco se errada: trocar para `EDIT_VENUE_SITE` no write e na rota.

## Respostas confirmadas

- o host publico hoje e fixo em `publicVenueLinksShareUrl` e em `PUBLIC_HOST` de `venue-link.ts`;
- a SPA reescreve qualquer caminho para `index.html` em `eventhub-vista-dashboard/vercel.json`;
- `www.ar756.com` respondeu Next.js em 2026-11-21 e `/links` nesse host respondeu 404;
- `https://ar756.com/` respondeu 307 para `https://www.ar756.com/`;
- a lista de projetos do time `igorlabakis-projects` voltou 403;
- `PUT /venue/update` nao checa permissao de negocio (`D-05`).

## Requisitos implicitos confirmados

- nao ler `.env`;
- migration aditiva so entra na `main` por deploy request aprovado;
- `PUBLIC_ROUTES` tem de incluir `/links` para um 401 nao ir ao login;
- cards de apresentacao, formulario e regras dentro do link tree ficam no host padrao nesta fatia.

## Premissas assumidas

- um espaco tem no maximo um dominio `ACTIVE` e um `PENDING`;
- HTTPS entra junto com `verified: true` na API da Vercel; a spec nao espera um segundo sinal de certificado se a API nao devolver;
- o registrar real so e ligado quando `VERCEL_TOKEN`, `VERCEL_TEAM_ID` e `VERCEL_PROJECT_ID` existirem; sem eles, `T-04` deixa a porta pronta e nao chama a rede;
- prova de browser nao usa `www.ar756.com`;
- o bloco Dominio fica na aba `geral` de `VenueSettings`, nao na aba Redes.

## Perguntas de erro e borda ainda abertas

- qual e o limite de dominios do plano da Vercel? Premissa: tratar 403 ou 402 da API como erro visivel e nao ativar. Risco: o segundo espaco pode falhar so na conta.
- a Vercel devolve o certificado no mesmo payload de verify? Premissa: `verified: true` basta para `ACTIVE`. Risco: DNS ok e HTTPS ainda emitindo; o visitante ve falha de certificado por alguns minutos.

## Itens bloqueantes

- nenhum para escrever `T-01` a `T-03`;
- attach real na Vercel, inclusive qualquer hostname, espera token e id do projeto (`DR-09`);
- `www.ar756.com` espera confirmacao (`DR-10`) e nao e task desta spec.

## O que pode seguir mesmo com lacunas

- schema, normalizacao, unicidade, 403, leitura publica e a rota `/links` com registrar falso;
- a UI de pendente, ativo e removido contra a API local;
- `T-04` com a porta e os testes do cliente HTTP, sem chamada de producao.
