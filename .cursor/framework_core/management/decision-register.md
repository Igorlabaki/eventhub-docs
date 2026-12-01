# Decision Register

## Decisoes pendentes

- DR-01: owners e canal operacional;
- DR-02: estrategia React Query versus Zustand;
- DR-03: estados oficiais de Proposal;
- DR-04: politica monetaria e arredondamento;
- DR-05: ambientes, promocao, rollback, SLO, RPO e RTO;
- DR-06: estrategia de autorizacao por recurso;
- DR-07: permissoes de agentes no PlanetScale (padrao provisorio somente leitura, em `../project/planetscale.md`), aprovacao obrigatoria de deploy request e criacao de branch `staging`;
- DR-08: alcance da primeira entrega do dominio proprio. Premissa: so `/links`. Origem: `../plans/2026-11-21-dominio-proprio-por-espaco-plan.md`;
- DR-09: ativacao do dominio pela API da Vercel no backend ou manual no painel. Premissa: API no backend, manual so sem token. O time `igorlabakis-projects` respondeu 403 em 2026-11-21. Origem: o mesmo plano;
- DR-10: `www.ar756.com` ja serve um site Next.js e o apex redireciona para ele. Premissa: nao mover esse hostname ate confirmacao humana. Origem: o mesmo plano.

## Decisoes tomadas

As decisoes observadas D-01 a D-09 estao em `../project/project-decisions.md`. Elas descrevem estado real, nao aprovacao retroativa de alternativas.

ADR 0001 (`../project/adrs/0001-hostname-ativo-identifica-o-espaco.md`) esta proposto pela spec de dominio proprio. Nao ha dono humano; `DR-08`, `DR-09` e `DR-10` continuam pendentes.

- Dashboard administrativo: [ADR 0002](../project/adrs/0002-acesso-global-admin-dashboard.md) registra concessão explícita por usuário, implementada localmente. A ativação no ambiente depende de revisão e operação autorizada.

## Decisoes adiadas ou canceladas

Nenhuma decisao formalizada como adiada ou cancelada neste bootstrap.

## Regras

Reuniao gera candidata, nao decisao. Decisao exige dono, data, contexto, alternativa escolhida e consequencia. Decisao estrutural gera ADR.

## Operacao

- tipo: decision-register;
- status: ativo;
- proximo passo: confirmar DR-01 antes de compromissos de roadmap.
