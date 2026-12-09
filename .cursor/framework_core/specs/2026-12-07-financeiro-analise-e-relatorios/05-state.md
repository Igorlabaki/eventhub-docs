# Estado · Indicadores, orçamento e relatórios

## Snapshot

- status: lote T-01 a T-04 no código; revisão de entrega pendente
- ultima task concluida: `T-04`
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta spec; a fase 8 continua bloqueada pelo aceite desta
- prova mais recente: Vitest `src/finance/analysis.spec.ts` 6 testes; painel `finance-analysis.test.tsx` 2 testes

## Delta da ultima task

- mudou: agregação por regime, meta versionada, comparação, CSV/XLSX/PDF, revogação e painel na aba Financeiro.
- ficou pendente: schema `fin_budget` e `fin_export` fora da `main`; homologação no navegador com a API no ar.
- lacunas de prova: sem prova em banco real nem jornada autenticada no navegador.

## Decisoes recentes

- piloto cobre vencido, despesa, caixa, margem e desvio; sem denominador o valor fica nulo.
- origem `ext:` deduplica pela revisão vigente antes de somar.

## Riscos ou bloqueios

- Gravar orçamento ou arquivo no banco real depende do schema aditivo, ainda sem deploy request.

## Memoria promovida

- topics atualizados: `topics/reports-and-kpis.md`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote implementado, sem review de entrega
- bloqueantes: schema fora da `main`
- achados: prova em memória e markup estático; navegador não exercitado
