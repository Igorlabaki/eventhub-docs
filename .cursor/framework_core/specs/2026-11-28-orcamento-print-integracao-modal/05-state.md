# State — Revisão e aplicação no modal

## Snapshot

- status: tasks da fase executadas; sem review de entrega
- ultima task concluida: `T-02`
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta fase
- prova mais recente: vitest 14 em `review-print.test.ts`, `PrintReview.test.tsx` e `PrintCapture.test.tsx`

## Delta da ultima task

- mudou: `T-01` encaixa a revisão nos dois formulários; `T-02` aplica só o que cabe no schema e deixa o submit atual
- ficou pendente: review de entrega e a fase 4
- lacunas de prova: sem browser; o painel pede login. Foco, progresso e contratos foram provados em Vitest com dados sintéticos

## Decisoes recentes

- Data isolada na diária preenche o check-in e deixa o check-out manual.
- 23:00 entra no evento por pessoa e fica pendente na diária. Categoria não muda o tipo.
- A revisão abre em portal para não ficar presa no `scale` do formulário. O print não vai no POST nem na estimativa.

## Riscos ou bloqueios

- Horário inválido, capacidade e valor digitado ficam de fora do patch. Amostra real do print continua na fase 4.

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: pendente
- bloqueantes: nenhum para o código desta fase; review de entrega não foi executada
- achados: prova unitária de `T-01` e `T-02`; `VenueBudgets` segue escolhendo o formulário pela modalidade
