# Tasks

## T-01 — Montar filtros e KPIs no padrão do painel

- Frente: `frontend`
- Requisitos: `R-01`, `R-02`, `R-03`
- Dependência: revisão pré-implementação
- Prompt: `normal`
- Reuso: container de Orçamentos, resumo de Contatos e estado de filtros das listas
- Prova: Vitest para busca, filtros combinados, ordem e contagens, incluindo tipo legado e cobrança por pessoa. Verificar container e KPIs em desktop e celular.

## T-02 — Integrar grade e estados do catálogo

- Frente: `frontend`
- Requisitos: `R-04`, `R-05`, `R-06`
- Dependência: `T-01`
- Prompt: `normal`
- Reuso: `serviceUnitLabel`, `ServiceForm`, permissões, diálogo e feedback atuais
- Prova: conferir foto presente, ausente e quebrada, nome longo, navegação por teclado, permissões e estados vazio, carga e erro. Validar criação, edição e exclusão com dados de teste, inclusive falha e troca rápida de espaço. Rodar build e lint do frontend.

A execução é sequencial porque a grade consome o resultado e o estado definidos em `T-01`.
