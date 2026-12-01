# Design — Extração e validação das sugestões

## Visao geral da solucao

Implementar um parser TypeScript puro. Separar cabeçalho e grupos de mensagens com base em coordenadas e layout. Excluir blocos identificados como mensagem padrão por marcadores da pergunta. Diante de layout desconhecido, cabeçalho de grupo ou trechos sem autoria clara, reduzir as sugestões. Não usar apenas a posição horizontal para inferir autoria.

Normalizar espaços, caixa e acentos para comparação. Aceitar formatos explícitos como `16/12`, `18h às 23h`, `18:30 até 22:00` e `30 pessoas`. Validar calendário e hora, deduplicar candidatos idênticos e deixar conflitos para revisão. Não arredondar “30 a 40”. Se fim anteceder início sem data final explícita, sinalizar possível virada de dia. Operar com componentes civis, sem conversão UTC.

Contrato sugerido por campo: `{ status: "pronto" | "parcial" | "ambiguo" | "ausente", value?, reason? }`. Campos do MVP: data, início, fim, quantidade, categoria, WhatsApp e origem. “Confraternização” corresponde a `EventCategory.CORPORATE` pelo catálogo atual; só será aplicada com tipo compatível. A origem deve vir de resposta explícita e representável em `TrafficSource`. Se a opção citada não existir no enum, pedir seleção manual. Nome, empresa e e-mail ficam para preenchimento manual nesta versão.

## Componentes e modulos impactados

Parser em `eventhub-vista-dashboard/src/lib/print-ocr/suggest-print-fields.ts`. Reusa `src/lib/event-category.ts`, `src/lib/whatsapp-mask.ts` e `src/types/proposal.ts`.

## Reuso previsto

Enums, máscaras e convenção de datas civis do frontend.

## Contratos e dados

O contrato local descrito acima é interno ao frontend. `suggestPrintFields` devolve data, início, fim, quantidade, categoria, WhatsApp e origem, cada um com `{ status, value?, reason? }`. A data é civil (`dia`, `mês`, `ano?`), sem `Date` e sem conversão UTC. Motivos estáveis: `ano-ausente`, `data-invalida`, `datas-conflitantes`, `horario-invalido`, `horarios-conflitantes`, `possivel-virada-de-dia`, `depois-das-22h`, `quantidade-em-faixa`, `quantidades-conflitantes`, `autoria-incerta`, `somente-tipo-evento`, `categorias-conflitantes`, `cabecalho-de-grupo`, `numeros-distintos`, `numero-invalido`, `origens-conflitantes`, `selecao-manual`. Os DTOs de criação e estimativa permanecem os atuais. O material bruto deve ser descartado ao encerrar a importação.

## Falhas, casos de borda e invariantes

- Casos com ano ausente, datas inválidas, quantidade em faixa, horários do chat e alternativas conflitantes.
- Caso do briefing com telefone fictício, resposta de origem ausente, grupo, número duplicado e opções da pergunta.

## Decisoes arquiteturais importantes

- architecture: sem mudança de topologia. OCR executado em worker do navegador.
- database: sem mudança de persistência ou migration.
- design: consome sugestões na fase 3.
- observability: medir resultado e tempo na validação com amostras sintéticas ou anonimizadas.
- security: PII em memória local, sem envio do print e sem logs de conteúdo.
- patterns/06: preservar o ciclo de vida da leitura e evitar aplicação de resultados de execução anterior.

## Riscos e mitigacoes

Mensagens misturadas, múltiplos pedidos e datas alternativas aumentam a chance de falso positivo. Preservar a operação manual sempre que faltar evidência.

## Rollout, observabilidade e rollback

Liberar a interface após a fase 4. Registrar as evidências de teste e reverter a entrada de importação se a regressão atingir o fluxo de orçamento.

## Estrategia de validacao

- R-01, R-03 → `T-01` → Casos com ano ausente, datas inválidas, quantidade em faixa, horários do chat e alternativas conflitantes.
- R-02, R-03 → `T-02` → Caso do briefing com telefone fictício, resposta de origem ausente, grupo, número duplicado e opções da pergunta.
