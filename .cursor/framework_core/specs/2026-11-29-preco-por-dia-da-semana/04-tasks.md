# Tarefas

## Ordem macro

T-01 e T-02 podem avançar independentemente. T-03 consome T-02. T-04 pode usar fixtures do contrato enquanto T-03 avança. T-05 depende de T-01, T-03 e T-04.

## Tasks

### T-01 — Validar amostra e premissas
- Repo `docs`, prompt `normal`, cobre R-11.
- Minimal Read Set: [premissas](02-clarify.md#premissas-adotadas-para-implementação) e [critérios](01-spec.md#critérios-de-aceite).
- Com acesso autorizado, ler agregados de uma casa nova e uma antiga. Conferir tipos, vínculos ausentes, múltiplos eventos, remarcações, reenvios, cancelamentos, maturação e descontos em dias sem registros. Comparar histórico recente e total.
- Pronto quando a amostra sem dados pessoais documentar os resultados, validar a matriz de acesso e registrar as decisões que alteram cálculo ou ativação.

### T-02 — Implementar janelas, índice e preço
- Repo `backend`, prompt `normal`, cobre R-01 e R-05 a R-08.
- Minimal Read Set: [janelas e cálculo](03-design.md#janelas-e-cálculo) e [contrato](03-design.md#contrato-da-api).
- Entregar função determinística em `src/functions/` e testes Vitest. Cobrir limites, ano bissexto, fuso de execução, casa nova, zeros, quatro modelos unitários, `TIERED` e arredondamento.

### T-03 — Entregar leitura autorizada
- Repo `backend`, prompt `normal`, cobre R-01 a R-04 e R-09.
- Minimal Read Set: [contrato](03-design.md#contrato-da-api), [persistência](03-design.md#backend-e-persistência) e [critérios](01-spec.md#critérios-de-aceite).
- Implementar endpoint, consulta, autorização e atualização do mapa de API em `docs`. Exercitar ausência de token, acesso cruzado, permissão ausente, perfis autorizados, vínculos de mesma casa, evento atravessando meia-noite, data remarcada e proposta com dois eventos. Provar ausência de escrita e medir consulta representativa.

### T-04 — Integrar o card
- Repo `frontend`, prompt `normal`, cobre R-05, R-09 e R-10.
- Minimal Read Set: [contrato](03-design.md#contrato-da-api) e [frontend](03-design.md#frontend-e-acessibilidade).
- Entregar card, integração de filtros e atualização após mutações. Provar estados UI, troca rápida de casa/período, cache após mutações e leitura móvel. Rodar testes, lint e build.

### T-05 — Homologar e preparar ativação
- Repos `backend`, `frontend` e `docs`, prompt `smart`, cobre R-11.
- Minimal Read Set: [rollout](03-design.md#passada-transversal-rollout-e-rollback) e [estado](05-state.md#snapshot).
- Registrar evidências de T-01, testes das duas frentes e conferência do card com a operação. Preparar publicação primeiro da API e depois do front conforme o fluxo de aprovação do projeto.
