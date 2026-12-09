# Estado

## Snapshot

- status: API e painel implementados localmente, homologação pendente
- ultima task concluida: `T-02` — painel e paginação na Agenda
- task em andamento: `T-03` — prova integrada
- proxima task exata: `T-03` — executar o benchmark e o fluxo autenticado no ambiente de teste
- prova mais recente: testes focados do backend e frontend e build de produção do painel
- lacunas de prova: executar a consulta em MySQL de homologação, registrar EXPLAIN e p95, e percorrer a grade autenticada em desktop e celular

## Prova de desempenho

- Script em `backend/scripts/benchmark-schedule-opportunities.mjs`, executado pela raiz do backend com `node scripts/benchmark-schedule-opportunities.mjs`.
- Informar `SCHEDULE_BENCH_URL`, `SCHEDULE_BENCH_TOKEN`, `SCHEDULE_BENCH_VENUE` e `SCHEDULE_BENCH_DATE` de homologação. Rodar para as duas massas do design e guardar os planos de consulta com a latência do servidor. A medição do script é HTTP e inclui a rede.
- Primeiro ensaio visual local interrompido porque a sessão do navegador de teste expirou. O painel foi verificado por testes de renderização com dados sintéticos.

## Decisões recentes

- painel sob demanda em dia livre, cinco orçamentos por página e botão **Ir para o orçamento**
- prioridade por visita, recência, preço e perfil, com tratamento de casos para revisão
- medir a janela exata e a consulta opcional de datas próximas antes de liberar

## Memória promovida

- entrada em **Em execução** no Board e endpoint registrado em `project/api-endpoints.md`

## Veredito

- veredito: implementação local pronta para homologação
- bloqueantes: ambiente MySQL de homologação com migrations de opções e categorias de locação aplicadas e massa sintética
