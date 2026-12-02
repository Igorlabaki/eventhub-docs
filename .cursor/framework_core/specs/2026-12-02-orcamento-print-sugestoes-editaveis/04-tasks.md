# Tasks — Sugestões editáveis do print

### T-01 — Extrair respostas variadas e preservar candidatos

- Objetivo e requisitos — entregar o contrato interno de nome, candidatos e conflitos conforme R-01 a R-07.
- Dependências — nenhuma. T-02 consome o contrato desta task.
- Reuso — parser de rótulos, leitura livre, normalização e mapeamentos existentes.
- Prompt recomendado — `normal`.
- Estratégia e cenários — testes unitários dos dois formatos, valores quebrados, questionário vazio, alternativas de data, nome com acento, mensagem de terceiro e regressões do parser.
- Definition of done — candidatos preservam valores e motivos. Perguntas vazias não alimentam sugestões. O contrato está pronto para o modal.
- Context Pack — frontend, sensível por nome, L2. Risco de cruzar balões. Fora de escopo: motor OCR e tela. Prova mínima: `npm test -- src/lib/print-ocr/suggest-print-fields.test.ts src/lib/print-ocr/extraction-matrix.test.ts`. Escalar se for necessária alteração na captura ou leitura fora do navegador.
- Minimal Read Set — iniciar por [Extração](03-design.md#extração) e [Requisitos](01-spec.md#requisitos-verificáveis). Lib `security/index.md`. Caminhos e testes: `src/lib/print-ocr/`, procurar `suggestPrintFields`, `collectDates` e `peelLabeled`. Dispensar API e banco.

### T-02 — Revisar e aplicar sugestões nos dois formulários

- Objetivo e requisitos — integrar R-01 e R-05 a R-08 ao modal e ao patch.
- Dependências — T-01.
- Reuso — layout, controles, validações e formulário existentes.
- Prompt recomendado — `normal`.
- Estratégia e cenários — testar escolha entre datas, confirmação de ano, edição de nome, campo já digitado, aplicação parcial e horário fora das opções. Exercitar teclado e início de nova captura.
- Definition of done — nome pode ser aplicado nos dois formulários e o patch inclui apenas os campos selecionados ou confirmados elegíveis.
- Context Pack — frontend, sensível por nome, L2. Risco de sobrescrever valor manual ou aplicar data arbitrária. Fora de escopo: parser do OCR e contratos externos. Prova mínima: `npm test -- src/lib/print-ocr/review-print.test.ts src/components/proposal/PrintReview.test.tsx`. Escalar se a mudança exigir relaxar validação de negócio.
- Minimal Read Set — iniciar por [Revisão](03-design.md#revisão-e-aplicação) e [Premissas](02-clarify.md#premissas--sugestões-editáveis-do-print). Libs `react/index.md`, `design/rules/06_forms_and_input_ux.md` e `security/index.md`. Caminhos: `review-print.ts`, `PrintReview.tsx`, `PrintImport.tsx` e `PerDayProposalForm.tsx` e `PerPersonProposalForm.tsx`. Procurar `editedReviewPatch` e `completeClientName`. Dispensar API e banco.

### T-03 — Verificar fluxo de importação com imagens

- Objetivo e requisitos — comprovar R-02 a R-09 no fluxo do painel.
- Dependências — T-01 e T-02.
- Reuso — captura existente, matriz de extração e testes de revisão.
- Prompt recomendado — `smart`.
- Estratégia e cenários — verificar os dois formatos com imagens de teste anonimizadas, conferir aplicação de sugestões e registrar em qual etapa houve eventual perda de campo.
- Definition of done — evidência dos dois formulários, com limitações registradas se houver, e atualização do fluxo documentado com o comportamento validado.
- Context Pack — frontend, L2. Risco de confundir falha no OCR com falha no parser. Fora de escopo: tuning do OCR e publicação. Prova mínima: `npm test`, `npm run build` e execução da importação no Novo Orçamento por dia e por pessoa. Escalar se um cenário falhar por segmentação.
- Minimal Read Set — iniciar por [Verificação](03-design.md#fronteiras-verificação-e-liberação) e [Requisitos](01-spec.md#requisitos-verificáveis). Libs adicionais: nenhuma. Caminhos: `PrintCapture.tsx`, `extraction-matrix.test.ts` e [fluxo documentado](../../flows/orcamento-por-print-whatsapp.md#fluxo-do-operador). Procurar `recognizePrint`. Dispensar API e banco.
