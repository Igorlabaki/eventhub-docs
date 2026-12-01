# Decision Register

## Decisoes pendentes

- DR-01: owners e canal operacional;
- DR-02: estrategia React Query versus Zustand;
- DR-03: estados oficiais de Proposal;
- DR-04: politica monetaria e arredondamento;
- DR-05: ambientes, promocao, rollback, SLO, RPO e RTO;
- DR-06: estrategia de autorizacao por recurso;
- DR-07: permissoes de agentes no PlanetScale (padrao provisorio somente leitura, em `../project/planetscale.md`), aprovacao obrigatoria de deploy request e criacao de branch `staging`.

## Decisoes tomadas

As decisoes observadas D-01 a D-09 estao em `../project/project-decisions.md`. Elas descrevem estado real, nao aprovacao retroativa de alternativas.


- Dashboard administrativo: [ADR 0002](../project/adrs/0002-acesso-global-admin-dashboard.md) registra concessão explícita por usuário, implementada localmente. A ativação no ambiente depende de revisão e operação autorizada.

## Decisoes adiadas ou canceladas

Nenhuma decisao formalizada como adiada ou cancelada neste bootstrap.

## Regras

Reuniao gera candidata, nao decisao. Decisao exige dono, data, contexto, alternativa escolhida e consequencia. Decisao estrutural gera ADR.

## Operacao

- tipo: decision-register;
- status: ativo;
- proximo passo: confirmar DR-01 antes de compromissos de roadmap.
