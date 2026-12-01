# Spec

## Problema

O responsavel do espaco nao consegue publicar o link tree no dominio da casa. O abrir e o QR usam `https://event-hub-dashboard.vercel.app/espaco/{nome}/links`. A rota curta `/links` nao existe na SPA.

## Objetivos

- gravar um hostname por espaco, normalizado e unico;
- so usa-lo nos links depois de verificado na Vercel, com HTTPS;
- abrir e recarregar `https://{host}/links` no link tree daquela casa, com `/links` na barra;
- sem dominio ativo, manter o host padrao;
- manter `/espaco/{nome}/links` e `/venue/{id}/links`.

## Fora de escopo

- apresentacao, formulario, regras, parceiro, colaborador, orcamento, contrato e paginas do evento no dominio curto;
- comprar dominio ou editar a zona DNS do cliente;
- associar `www.ar756.com` ou o apex `ar756.com`;
- e-mail de orcamento, e-mail de presenca, reset de senha e Google Calendar;
- reutilizar `Venue.url` ou `VITE_VERCEL_API_TOKEN`.

## User stories ou cenarios principais

- o responsavel com `EDIT_VENUE_INFO` informa `www.casa.com`, ve o DNS pendente e os links continuam no host padrao;
- depois da verificacao, abrir e o QR do link tree usam `https://www.casa.com/links`;
- o visitante abre e recarrega esse endereco e ve o link tree da casa certa;
- um segundo espaco nao consegue o mesmo hostname;
- quem nao tem a permissao recebe 403;
- ao remover, a geracao volta ao host padrao e o host deixa de abrir a casa.

## Criterios de aceite

- `R-01`: hostname invalido (vazio, com caminho ou porta, IP, `localhost` ou `*.vercel.app`) nao e gravado; o valido fica em minusculas, sem esquema nem barra
- `R-02`: o estado so vira `ACTIVE` quando a Vercel confirma o dominio verificado; antes disso, abrir e QR permanecem no host padrao
- `R-03`: com dominio ativo, abrir e recarregar `https://{host}/links` mostra o link tree dessa casa e a barra continua em `/links`
- `R-04`: o botao Abrir link tree e o QR usam `https://{host}/links` quando o dominio esta ativo
- `R-05`: sem dominio ativo, Abrir e QR usam `https://event-hub-dashboard.vercel.app/espaco/{nome}/links`
- `R-06`: `https://event-hub-dashboard.vercel.app/espaco/{nome}/links` e `/venue/{id}/links` continuam abrindo a mesma pagina
- `R-07`: hostname ja ligado a outro espaco responde 409; host desconhecido, pendente ou removido nao devolve dados de casa nenhuma
- `R-08`: write do dominio sem `EDIT_VENUE_INFO` responde 403, mesmo com usuario autenticado
- `R-09`: remover desassocia o dominio, a geracao volta ao host padrao e o host antigo deixa de resolver a casa
- `R-10`: o token da Vercel nao aparece no bundle, na resposta da API nem no log
- `R-11`: esta spec nao associa `www.ar756.com`; a prova de browser usa outro hostname ou o registrar falso

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: `EDIT_VENUE_INFO` no backend; a tela de configuracao ja usa essa permissao
- erros e mensagens esperadas: 400 no hostname invalido, 403 sem permissao, 404 na leitura publica sem casa, 409 na colisao
- observabilidade minima: log sem segredo em add, verify, remove e resolve miss
- concorrencia, idempotencia ou retry: add repetido no mesmo projeto nao cria segundo dominio; verify pode repetir; timeout na API da Vercel
- rollout, fallback ou degradacao: sem token ou com Vercel fora, o estado nao vira ativo e os links seguem no host padrao

## Casos de erro e borda obrigatorios

- caso: dois espacos pedem o mesmo hostname juntos
  impacto: um fica com o dominio e o outro recebe 409, sem attach cruzado
  cobertura esperada: teste do use case com unicidade
- caso: usuario autenticado sem `EDIT_VENUE_INFO`
  impacto: nao grava, nao chama a Vercel
  cobertura esperada: 403 no write
- caso: dominio pendente ou Vercel indisponivel
  impacto: links publicos continuam no host padrao
  cobertura esperada: teste do gerador e do estado
- caso: host aponta para a SPA mas nao esta `ACTIVE` na tabela
  impacto: a pagina nao escolhe a AR756 nem outra casa
  cobertura esperada: teste da leitura publica

## Impacto esperado

Nova tabela, quatro endpoints e uma rota publica `/links` condicionada ao host. Cards internos do link tree (apresentacao, formulario, regras) continuam no host padrao.

## Areas impactadas

- `backend`: schema Prisma, use case de dominio, porta da Vercel, permissao
- `frontend`: configuracao do espaco, `PUBLIC_ROUTES`, rota `/links`, `LinkTreeShareActions`
- Vercel: associacao do dominio no projeto da SPA, fora do hostname da AR756
- PlanetScale: migration aditiva por deploy request, nao nesta escrita da spec

## Restricoes e cuidados

- `D-02`, `D-03`, `D-05` e `D-09` em `project/project-decisions.md`
- `D-04`: o id do projeto da SPA segue lacuna (`DR-09`)
- nomes de tabela seguem o schema local (`venue`, `venue_link`), nao o plural da lib `database`
- superficie sensivel: autonomia `L2`

## Dependencias

- plano e request de origem
- token e ids `VERCEL_TOKEN`, `VERCEL_TEAM_ID`, `VERCEL_PROJECT_ID` no servidor, ainda nao confirmados
- confirmacao humana antes de qualquer attach de `www.ar756.com` (`DR-10`)
- `fw:split` da spec quando a execucao for repo-local

## Mapeamento leve requisito -> task -> prova

- `R-01` -> `T-01` -> unitario
- `R-02` -> `T-01`, `T-04` -> unitario
- `R-03` -> `T-03` -> unitario e browser
- `R-04` -> `T-03` -> unitario
- `R-05` -> `T-03` -> unitario
- `R-06` -> `T-03` -> unitario
- `R-07` -> `T-01` -> unitario
- `R-08` -> `T-01` -> unitario
- `R-09` -> `T-04` -> unitario
- `R-10` -> `T-04` -> unitario
- `R-11` -> `T-02`, `T-04` -> revisao de escopo, sem attach do hostname da AR756

## Perguntas em aberto

Ver `02-clarify.md`. A execucao segue as premissas de la.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
