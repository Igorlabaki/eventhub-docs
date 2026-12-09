# Estado · Descoberta e decisões financeiras

## Snapshot

- status: corte de despesas decidido; aceite do restante da fase em aberto
- ultima task concluida: decisão de produto em 07/12/2026, fora das tasks `T-01` e `T-02`
- task em andamento: nenhuma
- proxima task exata: nenhuma conversão de `expense`. A execução seguinte é a Fase 01, com agenda vazia
- prova mais recente: auditoria de produção e [D-10](../../project/project-decisions.md)

## Delta da ultima task

- mudou: registrado o corte das 6 despesas e a preservação dos demais registros.
- ficou pendente: permissão efetiva, restauração de backup antes da `main` e as regras de produto que não são despesa.
- lacunas de prova: ensaio de restauração e teste de acesso em pagamentos.

## Decisoes recentes

- corte de despesas em [D-10](../../project/project-decisions.md) e [clarificações](02-clarify.md).

## Riscos ou bloqueios

- Aplicar schema na `main` sem backup restaurado. Qualquer escrita em tabela que não seja a agenda nova de despesas.

## Memoria promovida

- topics atualizados: `reports-and-kpis.md`
- project-decisions atualizados: `D-10`
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: corte de despesas aceito para a Fase 01; fase 0 não fechada por inteiro
- bloqueantes: backup restaurado antes da `main`; permissão efetiva de pagamento
- achados: as 6 despesas não entram; os demais registros do recorte de 07/12/2026 permanecem
