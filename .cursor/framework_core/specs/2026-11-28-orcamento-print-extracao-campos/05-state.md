# State — Extração e validação das sugestões

## Snapshot

- status: tasks da fase executadas; sem review de entrega
- ultima task concluida: `T-02`
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta fase
- prova mais recente: vitest 13 em `src/lib/print-ocr/suggest-print-fields.test.ts`

## Delta da ultima task

- mudou: `T-01` e `T-02` no parser `suggestPrintFields` (data, início, fim, quantidade, categoria, WhatsApp e origem)
- ficou pendente: aplicar as sugestões no modal (fase 3)
- lacunas de prova: sem browser; esta fase não tem tela. Fase 1 segue com o diário em rascunho, mas `OcrPage` já existe no frontend e os testes usam blocos sintéticos

## Decisoes recentes

- Contrato por campo em `03-design.md`. Horário depois das 22h continua sugerido, com motivo `depois-das-22h`.
- WhatsApp só do cabeçalho individual, mascarado por `formatWhatsapp`. Grupo não sugere número.
- Categoria pronta leva `somente-tipo-evento` porque o enum só vale para o tipo Evento.

## Riscos ou bloqueios

- Mensagem misturada, grupo ou dois autores derruba sugestão pronta para `ambiguo`.
- Layout real do print ainda não foi medido; a fase 4 cobre as amostras.

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: pendente
- bloqueantes: nenhum para o parser; review de entrega não foi executada
- achados: prova unitária dos cenários de `T-01` e `T-02`
