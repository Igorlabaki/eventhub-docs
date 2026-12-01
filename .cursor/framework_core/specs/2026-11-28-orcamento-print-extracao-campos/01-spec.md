# Spec — Extração e validação das sugestões

## Problema

O pedido recebido no WhatsApp é transcrito manualmente para o orçamento. Esta fase resolve a parte de extração e validação das sugestões.

## Objetivos

Transformar os blocos de texto em sugestões de campos com regras determinísticas.

## Fora de escopo

Integração com WhatsApp, processamento remoto de imagem, alteração do cálculo de preços e mudança nos contratos de criação.

## User stories ou cenarios principais

Quem cria um orçamento interno consegue usar a etapa desta fase e voltar ao preenchimento manual em caso de dúvida ou falha.

## Criterios de aceite

- `R-01`: Reconhecer dia e mês, ano explícito, intervalos de horário e quantidade inteira positiva em respostas do cliente.
- `R-02`: Mapear categorias reconhecidas e origem de contato explícita aos enums atuais. Sugerir WhatsApp somente de cabeçalho individual legível e inequívoco.
- `R-03`: Marcar dados ausentes ou ambíguos. Ignorar mensagem padrão, horários das mensagens, links e lista de opções da pergunta. Conservar a data sem ano como parcial.

## Requisitos implicitos esperados

Usar o acesso atual ao painel. Conservar os dados extraídos em memória local até a revisão. Evitar conteúdo pessoal em logs e manter a edição manual disponível.

## Casos de erro e borda obrigatorios

- Casos com ano ausente, datas inválidas, quantidade em faixa, horários do chat e alternativas conflitantes.
- Caso do briefing com telefone fictício, resposta de origem ausente, grupo, número duplicado e opções da pergunta.

## Impacto esperado

Transformar os blocos de texto em sugestões de campos com regras determinísticas.

## Areas impactadas

Parser novo em `src/lib/`; reusar `src/lib/event-category.ts`, `src/lib/whatsapp-mask.ts` e `src/types/proposal.ts`.

## Restricoes e cuidados

Manter a criação voluntária e a validação atual. Nos testes, usar dados fictícios ou anonimizados.

## Dependencias

[Captura do print e OCR local](../2026-11-28-orcamento-print-captura-ocr/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- R-01, R-03 → `T-01` → Casos com ano ausente, datas inválidas, quantidade em faixa, horários do chat e alternativas conflitantes.
- R-02, R-03 → `T-02` → Caso do briefing com telefone fictício, resposta de origem ausente, grupo, número duplicado e opções da pergunta.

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
