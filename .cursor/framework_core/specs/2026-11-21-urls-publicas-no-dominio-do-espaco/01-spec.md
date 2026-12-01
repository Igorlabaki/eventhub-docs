# Spec

## Problema

Cada espaco precisa que os links publicos nascam no dominio dele, sem entregar esse dominio inteiro ao dashboard. Hoje o host esta fixo em `event-hub-dashboard.vercel.app`. O cadastro que ja existe so troca `/links` quando o dominio fica `ACTIVE`, e o save chama a API da Vercel para associar o hostname ao projeto da SPA.

## Objetivos

- com hostname valido salvo, gerar os caminhos publicos deste recorte em `https://{hostname}/{caminho}`;
- sem hostname, manter o host padrao e o prefixo `/espaco/{nome}`;
- mostrar na configuracao a lista de redirects que o responsavel cria no provedor dele;
- o save, a verificacao e a remocao no EventHub nao chamam a Vercel.

## Fora de escopo

- criar redirect, editar DNS ou apontar nameserver;
- anexar, verificar ou remover o hostname no projeto da Vercel;
- servir a SPA no dominio do espaco, inclusive a rota `/links` por `Host`;
- e-mail de orcamento, presenca, senha e Google Calendar;
- WhatsApp, e-mail, mapa, tour, site colado e demais links externos;
- contratos PF/PJ e paginas autenticadas do painel;
- schema novo ou migration.

## User stories ou cenarios principais

- o responsavel salva `www.casa.com` e ve, para cada caminho, a URL curta e o destino no host padrao;
- abrir, QR, copia e os cards internos desses caminhos usam `https://www.casa.com/{caminho}`;
- um espaco sem hostname continua em `https://event-hub-dashboard.vercel.app/espaco/{nome}/...`;
- o endereco antigo no host padrao continua abrindo;
- quem nao tem `EDIT_VENUE_INFO` recebe 403 e a Vercel nao e chamada.

## Criterios de aceite

- `R-01`: hostname vazio, com caminho ou porta, IP, `localhost` ou `*.vercel.app` nao e gravado; os links ficam no host padrao
- `R-02`: save, verify e delete do dominio nao chamam `VenueDomainRegistrar`
- `R-03`: hostname `PENDING` ou `ACTIVE` entra nas URLs; `REMOVED` ou ausente nao entra
- `R-04`: os caminhos gerados sao `/links`, `/apresentacao`, `/formulario`, `/regras`, `/parceiro`, `/colaborador`, `/orcamento/{ref}` e `/orcamento/{ref}/{evento|convidados|colaboradores|programacao|indicacoes|contrato}`
- `R-05`: sem hostname, a URL continua `https://event-hub-dashboard.vercel.app/espaco/{nome}/...` com o mesmo sufixo de hoje
- `R-06`: orcamento sem codigo publico permanece em `/proposal/{id}/...` no host padrao
- `R-07`: o mesmo hostname em outro espaco responde 409 e nao grava
- `R-08`: write sem `EDIT_VENUE_INFO` responde 403 e nao grava
- `R-09`: a aba geral lista cada caminho curto e o destino absoluto no host padrao, e nao mostra desafio DNS
- `R-10`: `https://event-hub-dashboard.vercel.app/espaco/{nome}/...` continua abrindo as mesmas paginas
- `R-11`: remover o hostname devolve a geracao ao host padrao sem chamar a Vercel

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: `EDIT_VENUE_INFO` no write; a leitura do hostname para montar link publico usa a linha do proprio espaco
- erros e mensagens esperadas: 400 hostname invalido, 403 sem permissao, 409 hostname de outro espaco
- observabilidade minima: nenhum log novo com token; o save nao emite chamada a `api.vercel.com`
- concorrencia, idempotencia ou retry: salvar de novo o mesmo hostname nao cria outra linha nem chama a Vercel
- rollout, fallback ou degradacao: sem hostname, o comportamento visivel volta ao host padrao; redirects no provedor ficam fora do deploy

## Casos de erro e borda obrigatorios

- caso: hostname ja salvo como `PENDING` por uma verificacao antiga
  impacto: os links desta fatia usam esse hostname mesmo sem `ACTIVE`
  cobertura esperada: teste do gerador e do use case de leitura do hostname
- caso: orcamento sem `publicCode` ou sem nome do espaco
  impacto: nao nasce URL curta em `/orcamento`
  cobertura esperada: teste de `proposalClientUrl`
- caso: card de WhatsApp, mapa ou URL colada
  impacto: o href nao ganha o hostname do espaco
  cobertura esperada: teste de `venueLinkHref`
- caso: dominio ja anexado na Vercel antes desta fatia
  impacto: esta spec nao remove esse anexo; tambem nao cria outro
  cobertura esperada: teste de que delete nao chama `registrar.remove`

## Impacto esperado

Os geradores de URL e o bloco Dominio mudam. A tabela `venue_domain` permanece. As rotas publicas do dashboard permanecem. O visitante so cai no EventHub pelo caminho curto depois que o provedor do espaco redireciona para o destino mostrado na tela.

## Areas impactadas

- `backend`: use cases de dominio e `venueLinkHref` de apresentacao, formulario e regras
- `frontend`: geradores de URL publica, abrir/QR do link tree e `VenueDomainBlock`
- `topics/public-pages-and-branding.md#Riscos`, na task que fecha a tela

## Restricoes e cuidados

- `Venue.url` nao e hostname dos links
- a AR756 nao tem ramo especial
- nao ler nem gravar `.env`
- a barra do visitante termina no host padrao so depois do redirect externo; sem esse redirect, o caminho curto nao abre o EventHub

## Dependencias

- tabela e normalizador de hostname da spec `2026-11-21-dominio-proprio-por-espaco`
- redirects no provedor de cada espaco, fora desta spec
- `fw:split` antes da execucao repo-local, com `backend` e `frontend`

## Mapeamento leve requisito -> task -> prova

- `R-01`, `R-02`, `R-03`, `R-07`, `R-08`, `R-11` -> `T-01` -> unitario
- `R-03`, `R-04`, `R-05`, `R-10` -> `T-02` -> unitario
- `R-03`, `R-04`, `R-05`, `R-06` -> `T-03` -> unitario
- `R-09` -> `T-04` -> unitario

## Perguntas em aberto

Nenhuma bloqueante. As premissas estao em `02-clarify.md#Premissas assumidas`.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `dividir por repo`
- entrada publica recomendada: `fw:split`
