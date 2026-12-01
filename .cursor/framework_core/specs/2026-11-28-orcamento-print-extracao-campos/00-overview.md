# Fase 2 — Extração e validação das sugestões

## Identificacao

- nome da feature: Extração e validação das sugestões
- slug: `orcamento-print-extracao-campos`
- status: rascunho para revisão
- origem: [Fluxo de orçamento por print](../../flows/orcamento-por-print-whatsapp.md)
- owner: a definir

## Objetivo rapido

Transformar os blocos de texto em sugestões de campos com regras determinísticas.

## Contexto base

- fase anterior: [Captura do print e OCR local](../2026-11-28-orcamento-print-captura-ocr/00-overview.md)
- topics: [Frontend](../../topics/frontend-application.md), [Preços](../../topics/pricing-and-proposal-calculation.md) e [Segurança](../../topics/auth-and-security.md)
- decisões: `project/project-decisions.md#D-06` para horário civil

## Estado atual da feature

- fase atual: parser implementado, sem tela
- task em andamento: nenhuma
- próxima task recomendada: nenhuma nesta fase

## Observacoes

Mensagens misturadas, múltiplos pedidos e datas alternativas aumentam a chance de falso positivo.
