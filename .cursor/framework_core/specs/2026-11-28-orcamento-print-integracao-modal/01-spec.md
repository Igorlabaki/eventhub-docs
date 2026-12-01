# Spec — Revisão e aplicação no modal

## Problema

O pedido recebido no WhatsApp é transcrito manualmente para o orçamento. Esta fase resolve a parte de revisão e aplicação no modal.

## Objetivos

Aplicar sugestões compatíveis aos formulários internos e preservar o fluxo atual de criação.

## Fora de escopo

Integração com WhatsApp, processamento remoto de imagem, alteração do cálculo de preços e mudança nos contratos de criação.

## User stories ou cenarios principais

Quem cria um orçamento interno consegue usar a etapa desta fase e voltar ao preenchimento manual em caso de dúvida ou falha.

## Criterios de aceite

- `R-01`: Oferecer importação e revisão no modal interno, nas duas modalidades. Aplicar sugestões somente após confirmação, preservando valores escolhidos ou digitados pelo operador.
- `R-02`: Mapear sugestões aos campos de cada formulário e respeitar seus schemas, capacidade, horários e categoria. Datas parciais e campos incompatíveis ficam destacados para ação manual.
- `R-03`: Usar o submit existente para criar orçamento. O print e o texto integral ficam fora do payload, e falhas da importação deixam o formulário manual disponível.

## Requisitos implicitos esperados

Usar o acesso atual ao painel. Conservar os dados extraídos em memória local até a revisão. Evitar conteúdo pessoal em logs e manter a edição manual disponível.

## Casos de erro e borda obrigatorios

- Duas modalidades, navegação por teclado, foco contido, progresso acessível e valores manuais preservados.
- Data sem ano, diária com 23h, EVENT versus outros tipos, capacidade, estimativa existente e único POST de criação após salvar.

## Impacto esperado

Aplicar sugestões compatíveis aos formulários internos e preservar o fluxo atual de criação.

## Areas impactadas

`src/pages/VenueBudgets.tsx`, `src/components/proposal/forms/PerPersonProposalForm.tsx`, `PerDayProposalForm.tsx` e `src/lib/proposal-quote-input.ts`.

## Restricoes e cuidados

Manter a criação voluntária e a validação atual. Nos testes, usar dados fictícios ou anonimizados.

## Dependencias

[Extração e validação das sugestões](../2026-11-28-orcamento-print-extracao-campos/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- R-01 → `T-01` → Duas modalidades, navegação por teclado, foco contido, progresso acessível e valores manuais preservados.
- R-02, R-03 → `T-02` → Data sem ano, diária com 23h, EVENT versus outros tipos, capacidade, estimativa existente e único POST de criação após salvar.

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
