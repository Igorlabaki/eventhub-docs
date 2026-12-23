# Roadmap · Logs por espaço

## Identificacao

- Status de planejamento: ativo. Execução: pendente.
- Fase inicial: F01. Liberação por piloto e `VENUE_AUDIT_SPACE_IDS` foi recusada em 22/12/2026. Correção: [Logs sem flag](../specs/2026-12-22-logs-espaco-sem-flag/00-overview.md).
- Origem: pedido de Logs por espaço com descontos e cortesias já na primeira entrega.
- [Diagnóstico e matriz de cobertura](../plans/2026-12-19-logs-espaco-diagnostico.md) · [ADR proposta](../project/adrs/logs-por-espaco-auditoria-transacional.md)

## Visao

Cada espaço terá Logs em Dia a dia. A equipe autorizada poderá reconstruir uma mudança a partir do ator, canal, horário, referência, resultado e diferenças registradas. O histórico acompanha ações do painel, da organização, do vendedor, de links públicos e do sistema.

## Fases

### Fase 01 · Primeira entrega comercial

- objetivo: Entregar primeira entrega comercial.
- entregas principais: Sidebar, linha do tempo, consulta autorizada e histórico de orçamento e ajustes comerciais. Desconto, cortesias, meia, preço negociado, permuta e recálculo verificáveis em todos os fluxos aplicáveis do painel e do link público. Piloto de ponta a ponta.
- criterio de conclusao: comprovar os aceites da spec em ambiente de teste.
- depende de: Aprovar concessão, retenção inicial e piloto.
- status: planejamento; execução pendente.
- plano e spec: [Plano](../plans/2026-12-19-logs-espaco-f01-comercial-plan.md) · [Spec](../specs/2026-12-19-logs-espaco-f01-comercial/00-overview.md)

### Fase 02 · Acessos, agenda e financeiro

- objetivo: Entregar acessos, agenda e financeiro.
- entregas principais: Acessos e vínculo com organização, datas e eventos, contratos, documentos, pagamentos, despesas, comissões e leituras sensíveis com autorização por domínio.
- criterio de conclusao: comprovar os aceites da spec em ambiente de teste.
- depende de: Contrato e persistência da F01.
- status: planejamento; execução pendente.
- plano e spec: [Plano](../plans/2026-12-19-logs-espaco-f02-criticos-plan.md) · [Spec](../specs/2026-12-19-logs-espaco-f02-criticos/00-overview.md)

### Fase 03 · Operação e cadastros

- objetivo: Entregar operação e cadastros.
- entregas principais: Tarefas, preparação, presença, programação, contatos, indicações, vendedores, candidaturas, incentivos, metas, preços e serviços.
- criterio de conclusao: comprovar os aceites da spec em ambiente de teste.
- depende de: F01. Integrar vínculos financeiros depois da F02.
- status: planejamento; execução pendente.
- plano e spec: [Plano](../plans/2026-12-19-logs-espaco-f03-operacao-plan.md) · [Spec](../specs/2026-12-19-logs-espaco-f03-operacao/00-overview.md)

### Fase 04 · Canais, histórico e liberação

- objetivo: Entregar canais, histórico e liberação.
- entregas principais: Site e marca, configuração, integrações, comunicações, relatórios, exportação autorizada e importação seletiva de históricos. Conciliação e expansão gradual entre espaços.
- criterio de conclusao: comprovar os aceites da spec em ambiente de teste.
- depende de: F01–F03. Confirmar política de exportação e histórico antes da ampliação.
- status: planejamento; execução pendente.
- plano e spec: [Plano](../plans/2026-12-19-logs-espaco-f04-canais-plan.md) · [Spec](../specs/2026-12-19-logs-espaco-f04-canais/00-overview.md)

F02 e F03 podem ser preparadas em paralelo depois de F01. F04 fecha a cobertura e registra a data inicial por categoria. Cada fase tem aceite próprio. O piloto de F01 já entrega Logs completo para o escopo comercial dessa fase.

## Fora do roadmap

Buscas, filtros, autosaves sem mudança, navegação, leituras comuns e avisos lidos ficam em telemetria quando houver necessidade. Recursos condicionais, como confirmação externa de assinatura ou entrega no WhatsApp, dependem de evidência de um provedor habilitado. A [matriz](../plans/2026-12-19-logs-espaco-diagnostico.md#matriz-de-cobertura) registra essas pendências.

## Rastreabilidade

Ver os planos, specs e matriz acima.

## Operacao

- tipo: roadmap
- status: ativo
- proximo passo: homologar a [spec de Logs sem flag](../specs/2026-12-22-logs-espaco-sem-flag/00-overview.md) com sessão autenticada. Cobertura restante da F01 segue depois.
