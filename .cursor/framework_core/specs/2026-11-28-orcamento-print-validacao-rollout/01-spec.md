# Spec — Validação e liberação

## Problema

O pedido recebido no WhatsApp é transcrito manualmente para o orçamento. Esta fase resolve a parte de validação e liberação.

## Objetivos

Medir a extração e comprovar que a importação funciona no painel sem custo de API nem regressão.

## Fora de escopo

Integração com WhatsApp, processamento remoto de imagem, alteração do cálculo de preços e mudança nos contratos de criação.

## User stories ou cenarios principais

Quem cria um orçamento interno consegue usar a etapa desta fase e voltar ao preenchimento manual em caso de dúvida ou falha.

## Criterios de aceite

- `R-01`: Executar testes unitários, build, lint e prova autenticada das duas modalidades com dados sintéticos ou anonimizados.
- `R-02`: Medir por campo acertos, campos omitidos, sugestões incorretas e tempo até a revisão. Verificar que só os dados normais do formulário chegam às rotas já existentes.
- `R-03`: Registrar evidências, limites conhecidos, como habilitar a funcionalidade e como reverter a interface preservando o fluxo manual.

## Requisitos implicitos esperados

Usar o acesso atual ao painel. Conservar os dados extraídos em memória local até a revisão. Evitar conteúdo pessoal em logs e manter a edição manual disponível.

## Casos de erro e borda obrigatorios

- Matriz esperado versus observado, com latência e falhas por campo, sem números reais de clientes.
- Build, lint e testes; prova das duas modalidades, fallback manual, inspeção de rede e instrução de reversão.

## Impacto esperado

Medir a extração e comprovar que a importação funciona no painel sem custo de API nem regressão.

## Areas impactadas

Testes Vitest do frontend, modal interno em `VenueBudgets.tsx` e evidências em `reviews/` da spec.

## Restricoes e cuidados

Manter a criação voluntária e a validação atual. Nos testes, usar dados fictícios ou anonimizados.

## Dependencias

[Revisão e aplicação no modal](../2026-11-28-orcamento-print-integracao-modal/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- R-01, R-02 → `T-01` → Matriz esperado versus observado, com latência e falhas por campo, sem números reais de clientes.
- R-01, R-02, R-03 → `T-02` → Build, lint e testes; prova das duas modalidades, fallback manual, inspeção de rede e instrução de reversão.

## Perguntas em aberto

Ver [Clarify](02-clarify.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `nao se aplica`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
