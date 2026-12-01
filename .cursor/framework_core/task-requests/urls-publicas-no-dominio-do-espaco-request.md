# Solicitacao da Tarefa

## Nome sugerido da tarefa

URLs publicas no dominio de cada espaco, so nos caminhos

## Resumo da solicitacao

Cada espaco informa o proprio hostname. Os links publicos que o EventHub gera passam a nascer em `https://{hostname}/{caminho}`. Sem hostname, continuam em `https://event-hub-dashboard.vercel.app/espaco/{nome}/...`. O dominio nao e associado ao projeto do dashboard: a home e o resto do site ficam onde ja estao. A tela mostra a lista de redirects que o responsavel cria no provedor dele. A AR756 e so um exemplo.

## Context Pack

- frente principal: geracao das URLs publicas do espaco no hostname cadastrado, e a lista de redirects na configuracao
- superficie sensivel: sim — links publicos compartilhados; gravar o hostname nao pode anexar o dominio ao projeto da Vercel
- risco principal: tratar o hostname como dominio inteiro da SPA e tirar do ar o site que ja responde nesse host
- repos tocados: `backend` (`art56_server_v3/`) e `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: criar redirect ou DNS no provedor do espaco; anexar o hostname ao projeto Vercel; servir a SPA no dominio do espaco; e-mail de orcamento, presenca, senha e Google Calendar
- prova minima desta execucao: a spec, nao este request. Na execucao futura, com hostname salvo, link tree, apresentacao, formulario, regras, parceiro, colaborador, orcamento e listas nascem em `https://{hostname}/{caminho}`; sem hostname, nascem no host padrao; a tela lista os redirects e nao chama a API de dominio da Vercel; o endereco antigo no host padrao continua abrindo
- criterio de escalada: este request ja e faixa C; nao executar por `fw:run`
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `task-requests/dominio-proprio-por-espaco-request.md#Resumo da solicitacao`
- libs obrigatorias: `node`, `react`, `design`, `patterns`
- documentos obrigatorios: `project/project-decisions.md#D-04`; `project/project-decisions.md#D-05`; `topics/public-pages-and-branding.md#Demais paginas publicas`
- caminhos candidatos: `eventhub-vista-dashboard/src/lib/public-venue-links.ts`; `eventhub-vista-dashboard/src/lib/proposal-public-url.ts`; `eventhub-vista-dashboard/src/lib/venue-link.ts`; `eventhub-vista-dashboard/src/components/venue/VenueDomainBlock.tsx`; `art56_server_v3/src/functions/venue-link.ts`; `art56_server_v3/src/use-cases/venue/venue-domain/`
- palavras-chave ou simbolos de busca: `PUBLIC_HOST`, `PROPOSAL_PUBLIC_HOST`, `publicVenueLinksShareUrl`, `VenueDomainBlock`, `VenueDomainRegistrar`
- testes provaveis: vitest dos geradores com hostname e sem hostname; vitest de que salvar o dominio nao chama a Vercel; vitest do markup da lista de redirects
- nao ler por padrao: `security`, valores de `.env`, `framework-libs/`

## Contexto informado na entrada

Pedido em chat. A AR756 foi o exemplo: a home continua no site que ja esta no ar e so os caminhos publicos do EventHub devem usar o dominio. Cada espaco cadastra o seu. O DNS nao separa caminho; o redirect fica no provedor do espaco. Este request cobre so o codigo.

## Problema atual

Os links publicos nascem com o host fixo `event-hub-dashboard.vercel.app`. O cadastro de dominio que ja existe associa o hostname ao projeto da SPA e, quando ativo, so troca o link tree para `https://{hostname}/links`. Apresentacao, formulario, regras, parceiro, colaborador, orcamento e listas continuam no host padrao. Anexar o dominio inteiro substitui o site que ja responde naquele host.

## Objetivo da mudanca

Com um hostname salvo, todo link publico deste request nasce em `https://{hostname}/{caminho}`; sem hostname, nasce no host padrao; a tela mostra os redirects correspondentes e o save nao anexa o dominio a Vercel.

## Escopo inicial percebido

Mudanca nos geradores de URL dos dois repositorios e no bloco de dominio da configuracao. O hostname ja gravado por espaco e reutilizado. Nao ha redirect dentro do EventHub.

## Itens incluidos neste request

- usar o hostname salvo do espaco em todos os links publicos abaixo, no dashboard e no backend;
- caminhos: `/links`, `/apresentacao`, `/formulario`, `/regras`, `/parceiro`, `/colaborador`, `/orcamento/{codigo}`, `/orcamento/{codigo}/evento`, `/orcamento/{codigo}/convidados`, `/orcamento/{codigo}/colaboradores`, `/orcamento/{codigo}/programacao`, `/orcamento/{codigo}/indicacoes`, `/orcamento/{codigo}/contrato`;
- sem hostname salvo, manter `https://event-hub-dashboard.vercel.app/espaco/{nome}/...`;
- manter os enderecos antigos do host padrao abrindo;
- no bloco Dominio, depois de salvar, listar cada caminho curto e o destino no host padrao, com o nome do espaco;
- o save do hostname nao chama a API de dominio da Vercel;
- testes dos geradores com e sem hostname, e da tela que lista os redirects sem oferecer o attach.

## Requisitos implicitos ja visiveis

- um hostname por espaco; a AR756 nao e caso especial no codigo;
- a permissao de gravar continua `EDIT_VENUE_INFO`, checada no backend;
- hostname invalido nao e gravado e nao troca os links;
- dois espacos nao ficam com o mesmo hostname;
- a barra do visitante termina no host padrao, porque o redirect e do provedor dele;
- publicar este codigo antes de divulgar os links novos.

## Casos de erro e borda ja percebidos

- hostname vazio, com caminho, porta, IP, `localhost` ou `*.vercel.app`: recusa, links no host padrao;
- hostname salvo e redirect ainda nao criado no provedor: o caminho curto nao abre o EventHub; o endereco antigo continua;
- espaco sem hostname: nenhum link deste request usa dominio de outro espaco;
- orcamento sem codigo publico: nao inventar a URL curta;
- o bloco nao mostra desafio DNS que aponte o dominio inteiro para a Vercel.

## Dependencias

- o hostname por espaco ja gravado em `specs/2026-11-21-dominio-proprio-por-espaco/`;
- os redirects em si ficam fora deste request, no provedor de cada espaco;
- `fw:split` depois da spec, com `repo-id` `backend` e `frontend`.

## Restricoes e cuidados

- nao criar redirect, nao editar DNS e nao anexar dominio na Vercel nesta demanda;
- nao ler nem gravar valores de `.env`;
- nao tratar `Venue.url` como hostname dos links publicos;
- nao promover este request para spec nesta sessao;
- superficie sensivel: autonomia no maximo `L2`.

## Perguntas em aberto

1. O hostname ja salvo vale para gerar as URLs mesmo se o estado ainda estiver pendente de uma verificacao antiga da Vercel? Premissa: sim. Hostname valido salvo basta; a verificacao da Vercel nao entra neste fluxo.
2. Parceiro e colaborador entram na mesma leva dos outros caminhos? Premissa: sim.
3. A lista de redirects substitui o desafio DNS na tela? Premissa: sim.

## Prioridade sugerida

Alta para o desenho. Nenhum espaco deve cadastrar o dominio no fluxo antigo enquanto os geradores so trocam `/links` e o save ainda pode anexar o host inteiro.

## Faixa sugerida para task workflow

- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

Faixa C porque muda uma capacidade que ja existe, atravessa `backend` e `frontend`, troca varios geradores e a tela, e se quebra em mais de uma task.

## Candidato a spec

- `sim`
- motivo: o comportamento do dominio proprio muda de "host inteiro da SPA, so `/links`" para "hostname so na URL, todos os caminhos publicos, sem attach". Nao cabe numa task isolada.

## Sugestao de slug da spec

- `framework_core/specs/2026-11-21-urls-publicas-no-dominio-do-espaco/`

## Sugestao de nome do arquivo

- `urls-publicas-no-dominio-do-espaco-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-11-21-urls-publicas-no-dominio-do-espaco/`
- entrada publica recomendada: `fw:spec`
- derivacao repo-local: `necessaria`
- origem: chat de 2026-11-21; o request `task-requests/dominio-proprio-por-espaco-request.md` fica como contexto, nao como escopo a repetir
