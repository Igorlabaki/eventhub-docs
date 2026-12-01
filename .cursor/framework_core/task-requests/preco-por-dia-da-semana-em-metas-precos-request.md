# Sugestão de preço por dia da semana em Metas/Preços

## Resumo da solicitação

Mover o card de sugestão de preço da Visão geral para Metas/Preços, seguir o padrão visual dos cards de Relatórios, exibir os indicadores de todo o histórico da casa sem filtro mensal e explicar a regra da conversão em linguagem direta.

## Context Pack

- Frente principal: frontend e contrato de leitura do backend.
- Repos tocados: `frontend`, `backend` e `docs`.
- Superfície sensível: acesso a preço por casa. Manter autenticação, vínculo com casa e organização e permissões efetivas.
- Risco principal: confundir o período das contagens com a janela usada para sugerir o preço.
- Fora de escopo operacional: recalibrar faixas de ajuste, alterar a regra dos 30 dias e aplicar preços automaticamente.
- Prova mínima: card em Metas/Preços com comparação visual aos cards de Relatórios em desktop e tela pequena, agregados de vários meses e anos, texto de conversão e teste de acesso cruzado.
- Critério de escalada: decisão de ampliar a fórmula além dos 24 meses ou de alterar as permissões efetivas.
- Nível de autonomia: `L2`.

## Minimal Read Set

- Ler primeiro: [contrato atual](../specs/2026-11-29-preco-por-dia-da-semana/03-design.md#contrato-da-api).
- Documentos obrigatórios: [regras atuais](../specs/2026-11-29-preco-por-dia-da-semana/01-spec.md#critérios-de-aceite) e [integração do card](../specs/2026-11-29-preco-por-dia-da-semana/03-design.md#frontend-e-acessibilidade).
- Libs: React, design, Node e patterns. Consultar security se a execução alterar a autorização.
- Pontos de código: `VenueDashboard.tsx`, `VenueGoals.tsx`, `VenueWeekdayPricing.tsx`, hook e rota `weekday-pricing`.
- Referências visuais: `src/components/reports/ReportsChartCard.tsx` (cards de Eventos e Orçamentos) e `src/components/reports/FinancialReportCard.tsx`.
- Testes: `VenueWeekdayPricing.test.tsx`, `weekday-pricing.spec.ts` e integração em Metas/Preços.

## Escopo e critérios de aceite

1. Exibir o card em **Metas/Preços** (`/venue/:id/goals`) e remover a montagem da Visão geral. Manter os estados de carregamento, erro e falta de dados.
2. Exibir eventos fechados, orçamentos registrados e conversão acumulados em todo o histórico registrado da casa. O card funciona sem selecionar mês ou ano e seus números independem do filtro da Visão geral. Provar com registros de meses e anos diferentes.
3. Exibir **Orçamentos com 30 dias ou mais** na explicação da conversão. Mostrar, por exemplo, **3 de 10 orçamentos com 30 dias ou mais**. A idade é contada desde a criação do orçamento. Pedidos recentes continuam no total de orçamentos registrados.
4. Identificar separadamente o histórico das contagens e o intervalo efetivo da sugestão enquanto as janelas forem diferentes.
5. Manter a leitura consultiva e a proteção nos dois lados. Testar acesso autorizado, acesso cruzado e ausência de permissão. Se o contrato mudar, manter compatibilidade entre a API publicada e o frontend durante a transição e atualizar o mapa de endpoints.
6. Em Metas/Preços, seguir o padrão visual dos cards de Relatórios para contêiner, borda, cabeçalho, tipografia e espaçamento. Reaproveitar os componentes e estilos existentes quando couber. Manter a tabela por dia legível e os detalhes acessíveis por teclado em desktop e tela pequena.

## Pergunta em aberto

O pedido de usar todo o histórico vale também para a **fórmula do preço sugerido**? A premissa para iniciar é aplicar o acumulado aos indicadores e manter os **24 meses completos** da fórmula até confirmação. Resolver essa decisão antes de mudar a janela da recomendação.

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: nao, extensão da [spec existente](../specs/2026-11-29-preco-por-dia-da-semana/00-overview.md)
- execucao recomendada: `normal`
- proximo passo: revisar
- promovida para: nao se aplica
- entrada publica recomendada: `fw:review`
- derivacao repo-local: [backend, frontend e docs](../task-requests-by-repo/preco-por-dia-da-semana-em-metas-precos/README.md)

## Execução

- Card transferido para Metas/Preços com `ReportBlock`. Indicadores acumulados, conversão reescrita e janela de 24 meses preservada.
- API aceita chamada sem mês e ano e mantém o par de filtros para consumidores legados. Publicar API primeiro.
- 21 testes focados do backend e nove do frontend aprovados. Conferência autenticada em desktop e tela pequena pendente porque o acesso do navegador ao localhost foi recusado.
