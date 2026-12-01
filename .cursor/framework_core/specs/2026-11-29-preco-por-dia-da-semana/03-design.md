# Design técnico

## Janelas e cálculo

- Construir limites civis inclusivo/exclusivo e agrupar pelos componentes literais do ISO da agenda. Usar o fuso operacional apenas para determinar mês corrente e converter o instante de cadastro em data civil. Injetar relógio e parâmetros no cálculo. Para casa sem início de operação confirmado, usar o limite de cadastro descrito nas [premissas](02-clarify.md).
- Histórico termina no primeiro dia do mês corrente. O início é o mais recente entre o limite de 24 meses e o início comparável. Se a janela for vazia, devolver `recommendationPeriod: null`.
- Por dia, calcular `taxa = eventos / datas do calendário` e `índice = taxa / média simples das sete taxas`. As taxas podem exceder 1 evento por data. Se algum denominador for zero ou a média for zero, o índice é indisponível. Os mínimos de 24 eventos e oito datas controlam a publicação do ajuste.
- Faixas do índice bruto: `≤ 0,50 → −15%`, `(0,50; 0,80) → −8%`, `[0,80; 1,20) → 0%`, `[1,20; 1,50) → +8%`, `≥ 1,50 → +15%`. Testar as fronteiras sem deixar erro de ponto flutuante reclassificar valores matematicamente iguais ao limite, por exemplo com comparações racionais.
- Mapear `PER_DAY` para `pricePerDay`, `PER_PERSON` para `pricePerPerson`, `PER_PERSON_DAY` para `pricePerPersonDay` e `PER_PERSON_HOUR` para `pricePerPersonHour`. Usar preço finito e positivo em reais e arredondar cada valor monetário de saída para centavos ao final, com meio centavo para cima. Calcular a sugestão sobre a base original antes do arredondamento. `TIERED` usa apenas o ajuste percentual no MVP.

## Contrato da API

`GET /venue/analytics/:venueId/weekday-pricing` agrega todo o histórico registrado da casa. A chamada legada `?year=2026&month=all` segue disponível. Zod aceita os dois parâmetros juntos ou nenhum. Responder no envelope de analytics com `data` contendo:

- `selectedPeriod` e `recommendationPeriod` seguem `{ startDate, endDateExclusive }`, com datas civis ISO `YYYY-MM-DD`. `selectedPeriod: null` indica acumulado. `recommendationPeriod: null` indica janela histórica vazia.
- `denominatorBasis: CALENDAR_DATES`, `conversionMaturityDays`, `minimumHistoricalEvents`, `minimumHistoricalDatesPerWeekday` e `historicalClosedEvents`.
- `pricingModel` com o enum de Venue, `basePriceInCents` inteiro ou `null` e `currency: BRL`.
- `days` inclui `isoWeekday` (1–7), `closedEvents`, `recordedQuotes`, `matureQuotes`, `convertedMatureQuotes`, `conversionRate`, `historicalClosedEvents`, `historicalDates`, `historicalEventsPerDate`, `historicalIndex`, `adjustmentPercent`, `suggestedPriceInCents` e `unavailableReason`.
- Taxas e índice sem base de cálculo são `null`. Priorizar `INSUFFICIENT_HISTORY` com ajuste e preço nulos. Com ajuste disponível e preço ausente, usar `TIER_REQUIRED` ou `MISSING_BASE_PRICE` e preço nulo. Com cálculo completo, o motivo é `null`.
- Seguir convenções de erro `400`, `401`, `403` e `404` do projeto, sem enviar agregados ao negar acesso. Período sem registros em casa autorizada devolve sete linhas, com histórico e sugestão avaliados independentemente.

## Backend e persistência

Seguir router de Venue → controller/factory → use case → repositório Prisma. Usar o authorizer de relatórios como referência para verificar vínculo casa–organização–usuário e a política de preços desta spec. Consultar campos mínimos, limitar os recortes por casa e data e verificar vínculos de propostas maduras em lote. A elegibilidade do evento de conversão segue R-02 independentemente da janela do evento. Medir latência, volume e plano de execução antes de propor índice. Atualizar `project/api-endpoints.md` na implementação e manter a rota fora das allowlists públicas.

## Frontend e acessibilidade

Card em `VenueGoals.tsx` com `ReportBlock`, o componente compartilhado pelos Relatórios. Usar `venue.service.ts`, tipo em `types/venue.ts` e React Query com chave por casa e usuário. Invalidar o prefixo da casa ao atualizar o preço e garantir refetch ao retornar à página em fluxos legados. Exibir eventos fechados, orçamentos registrados, conversão com a indicação **orçamentos com 30 dias ou mais**, ajuste e preço sugerido com unidade. Rotular a taxa histórica como **eventos por data de calendário**. Usar sinal e texto além de cor, detalhe navegável por teclado e tabela com rolagem horizontal em telas pequenas.

## Passada transversal, rollout e rollback

- Arquitetura: contrato novo entre os repositórios, dentro do monólito Express e da SPA atuais.
- Dados: leitura do schema atual, com medição antes de decidir sobre índice ou migration.
- Design: card com estados independentes dos KPIs, incluindo erro com retry, zeros e indisponibilidade.
- Segurança: autorização de casa e de preço, resposta agregada, sem dados pessoais.
- Padrões: considerar cache e retry de leitura. A operação é idempotente e não altera preço ou agenda.
- Observabilidade: medir latência e erros por status nos sinais disponíveis. Conferir motivos de indisponibilidade em amostra autorizada.
- Publicar API antes do consumidor. O card fica disponível para todas as casas autorizadas. `WEEKDAY_PRICING_TIME_ZONE` define o fuso IANA da implantação e tem padrão `America/Sao_Paulo`. Para rollback, reverter primeiro o consumidor.
