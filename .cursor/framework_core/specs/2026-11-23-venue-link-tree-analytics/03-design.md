# Design

## Fronteiras e reuso

Manter o fluxo na SPA e na API Express existentes. O backend segue router, controller/use case e repositório Prisma. O frontend usa o serviço do espaço e a estrutura de consulta do dashboard. Para gravar, resolver a chave pública com o mesmo lookup do espaço usado na lista de links e persistir sempre o ID canônico. Em ProposalForm, usar o espaço já resolvido pelo fluxo de `venueIdForPublicForm`. `HostVenueLinks` já delega a `VenueLinks`. As rotas curtas encaminhadas pelo provedor chegam aos mesmos componentes.

No redirect, reaproveitar a resolução de `publicVenueLinks`, com visibilidade, validação de destino e `shareHostname` iguais aos da lista. O GET de lista mantém o payload e a finalidade atuais. A UI preserva o comportamento de abertura existente, incluindo o tratamento próprio de e-mail, e limita a troca de href aos cards públicos.

## Dados e janela

- `PublicSurfaceDaily`: `venueId`, `day` como data sem hora, `subject` (`LINKS`, `FORM` ou kind), `opens` e `clicks` iniciados em zero. Chave única `(venueId, day, subject)`.
- `PublicSurfaceVisitor`: `venueId`, `month` no formato `YYYY-MM`, `surface` (`LINKS`) e `visitorKey` com SHA-256 do ID aleatório. Chave única nos quatro campos. A área pública transmite o ID validável no campo opcional `visitorKey`. Apenas o hash é persistido.
- Incremento diário com `INSERT ... ON DUPLICATE KEY UPDATE` e chave mensal com `ON DUPLICATE KEY UPDATE id = id`, gravada depois da abertura. A colisão da chave não cancela o incremento. As tabelas entraram na `main` pelo deploy request `#56`. A sentença de incremento ainda não foi executada no PlanetScale.
- Derivar dia e mês da mesma referência temporal no servidor. Usar intervalo fechado no início e aberto no fim, com limites locais convertidos em instantes para comparar `History.createdAt`. Limite inferior dos históricos é o maior entre início do mês e ativação. Contar `Proposal` por espaço com existência de histórico correspondente, de modo que múltiplos históricos da mesma proposta não multipliquem envios. Usar os índices atuais `Proposal.venueId` e `History.proposalId` como ponto de partida e aferir o plano antes de adicionar índice ao histórico.
- Usar migração aditiva e o fluxo de deploy request definido em `project/planetscale.md`. Preservar o mesmo instante de início entre deploys, sem backfill.

## Contratos e falhas

| Rota | Contrato |
|---|---|
| `POST /venue/links/:venueId/view` | Público. JSON pequeno com `surface: LINKS ou FORM` e `visitorKey?`. Usar beacon com JSON textual compatível com o CORS dos hosts suportados e parser limitado à rota. Rejeitar payload malformado e espaço inexistente. Responder 204 quando aceito e 429 quando limitado. FORM ignora qualquer chave de visitante. |
| `GET /venue/links/:venueId/go/:kind` | Público. Validar kind e resolver o href pelo catálogo público do espaço. Contar e responder 302 com `Cache-Control: no-store`. Responder 404 para destino indisponível. Se apenas a gravação falhar e o destino já estiver resolvido, registrar erro operacional e redirecionar. |
| `GET /venue/links/:venueId/stats?month=YYYY-MM` | Autenticado e autorizado no backend para o espaço, com `VIEW_VENUE_SITES`. Validar mês, sem cache compartilhado. Retornar `month`, `dataSince` quando parcial, `linksOpens`, `linksPeople`, `clicksByKind`, `formOpens`, `proposalsCreated` e `formRate` como razão ou `null`. Usar o envelope comum da API. |

O beacon é disparado uma vez por carga que chega ao estado público pronto, após resolver o espaço. A proteção local contra efeitos repetidos e refetches deve resetar para uma nova navegação ou recarga. Sem repetição deliberada do POST após falha, pois cada pedido aceito representa uma abertura. Gerar ID aleatório com API criptográfica do navegador, cookie de primeira parte por host com `Path=/`, `SameSite=Lax` e `Secure` em HTTPS. Sem cookie, contar aberturas. Navegadores e hosts distintos podem contar separadamente.

## Interface

Em `VenueLinkTree`, carregar stats do espaço e do mês de São Paulo sem bloquear a lista. Acima dela, usar os componentes e tokens existentes para quatro KPIs. Exibir contagens explícitas, espaço para carregamento e mensagem discreta de indisponibilidade. Nos cards da lista, associar por `kind`; em “Fazer orçamento”, identificar as três etapas em texto acessível. Exibir a razão em percentual na localidade pt-BR, acompanhada do denominador. Mostrar “Dados desde” na janela parcial. Preservar ações e ordenação.

## Passada transversal

- architecture: sim, novos contratos SPA–API no domínio existente. As decisões de fronteira estão nesta spec e seguem D-01/D-02. Sem novo ADR para topologia.
- database: sim, novas chaves únicas, migração aditiva e retenção descrita nas clarificações.
- design: sim, hierarquia dos KPIs, estados de carregamento, erro e acessibilidade.
- observability: sim, acompanhar resultado e latência por rota, erros de persistência e 429 com agregação operacional existente. Verificar o painel/logs de deploy e definir alerta de erro sustentado conforme os sinais disponíveis. Sem logar cookie, chave ou IP.
- security: sim, allowlist para coleta e redirect, validação de entrada, destino resolvido no servidor e autorização por espaço para stats.
- patterns: sim, incremento concorrente, deduplicação mensal e sem retry cego do beacon, conforme `patterns/rules/06_senior_engineering_concepts.md`.

## Rollout e validação

Validar localmente e com banco de desenvolvimento, aplicar schema pelo fluxo autorizado, disponibilizar API e depois publicar o cliente. O corte fica em `PUBLIC_SURFACE_ACTIVATED_AT` (`art56_server_v3/src/functions/public-surface.ts`) e permanece nulo até o deploy autorizado que liga a coleta. Nesse momento o valor passa a ser o instante do deploy e não muda nos deploys seguintes. Conferir títulos, contagens e janela parcial e reverter a aplicação se necessário, preservando as tabelas aditivas. `project/api-endpoints.md` já descreve as três rotas. A documentação duradoura de produto espera a prova no banco autorizado.

Fontes determinantes: `product/05-functional-flows.md`, `topics/public-pages-and-branding.md`, `topics/reports-and-kpis.md`, `topics/data-and-migrations.md`, `project/project-decisions.md`, `project/planetscale.md` e índices das libs descritas nas tasks. A [spec de URLs públicas no domínio do espaço](../2026-11-21-urls-publicas-no-dominio-do-espaco/03-design.md) documenta o caminho via provedor.
