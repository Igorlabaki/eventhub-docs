# Estado

## Snapshot

- status: T-01 a T-05 implementadas localmente. Schema e dois vínculos iniciais aplicados na `main` em 2026-12-06. T-06 depende de homologação em ambiente de teste.
- ultima task concluida: T-05, formulários de orçamento, links e contratos com a unidade gravada.
- task em andamento: T-06, validação local e preparação de homologação.
- proxima task exata: homologar a jornada e o cadastro inicial com os IDs verificados da AR756 e da Guaecá House em ambiente de teste.
- prova mais recente: A consulta na `main` confirmou Eventos na AR756 e Estadia na Guaecá House, ambas ativas e vinculadas ao preço atual do respectivo espaço.

## Delta da ultima task

- mudou: cadastro, regras e migração aditiva; cotação e revisões; validação transacional da agenda; painel e formulários.
- ficou pendente: homologação do cadastro inicial e da jornada. A branch PS-DEV foi removida após a janela de reversão.
- lacunas de prova: bloqueio da agenda com duas conexões reais do PlanetScale, paridade Guaecá/AR756 e navegador autenticado com dados de teste.

## Implantação de teste

1. Aplicar `20261206140000_add_rental_categories` na branch de teste e iniciar o backend com a conexão dessa branch.
2. Com os dois IDs confirmados, executar `npx --no-install tsx src/scripts/seed-rental-categories.ts ID_AR756 ID_GUAECA`. Conferir os vínculos e repetir para validar a execução idempotente.
3. Conferir as propostas novas pelo painel e pelo formulário da Guaecá. Testar as duas reservas concorrentes no mesmo horário antes de habilitar a oferta pública por espaço.

## Implantação do schema

- 2026-12-06 · A migration `20261206140000_add_rental_categories` entrou na `main` de `igorlabakig/ar756` às 10h50 de São Paulo. [Deploy request #62](https://app.planetscale.com/igorlabakig/ar756/deploy-requests/62)
- Diff aditivo de cinco tabelas. O PlanetScale removeu a branch temporária `add-rental-categories` após o fechamento da janela de reversão. A verificação final encontrou apenas `main`.

## Cadastro inicial em produção

- 2026-12-06 · Eventos (AR756) foi vinculada ao preço atual por pessoa. Estadia (Guaecá House) foi vinculada ao preço atual por pessoa por dia. Os dois vínculos foram verificados na `main`.

## Decisões recentes

- As premissas da primeira versão estão em [decisões de produto](02-clarify.md).
- Nomes livres para todos os espaços. Implantação com dois vínculos iniciais solicitados, Eventos na AR756 e Estadia na Guaecá House. Os demais começam com a lista vazia.

## Riscos ou bloqueios

- A correção de agenda tem prova local do predicado de sobreposição. O bloqueio concorrente precisa ser exercitado no banco de teste.
- A implantação usa a regra de minutos e os reajustes por meta definidos nesta spec.

## Memória promovida

- Registro atualizado no [Board](../../BOARD.md), no [mapa da API](../../project/api-endpoints.md) e no [tópico de cálculo](../../topics/pricing-and-proposal-calculation.md#categorias-de-locação).
