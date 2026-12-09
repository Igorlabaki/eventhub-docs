# State — Convidados que pagam meia na locação

## Snapshot

- status: `T-01` e `T-02` no código; `T-03` não rodou no navegador
- ultima task concluida: `T-02`
- task em andamento: nenhuma
- proxima task exata: `T-03`, depois da coluna na `main` com aprovação nomeada
- prova mais recente: Vitest back 89 nos arquivos da conta, cotação, recálculo, criação e opções; `prisma validate`; Vitest front 4 do campo e 6 de `buildQuoteInput`; `npm run build` do painel ok

## Delta da ultima task

- mudou: campo **Convidados meia** na criação, edição e opções; link mostra a frase só com meia maior que zero; divisor da referência é inteira + meia / 2
- ficou pendente: fluxo 80 / 70 / 4 no navegador, salvar e reabrir
- lacunas de prova: a API local usa a `main`, que ainda não tem `halfGuestCount`; não gravei orçamento

## Decisoes recentes

- meia é 50% fixo; `payingGuestCount` continua `convidados − isentos`
- clamp público reduz a meia antes dos isentos
- migration só no repositório: `20261204170000_add_proposal_half_guest`

## Riscos ou bloqueios

- leitura de proposta na API apontada para a `main` falha até a coluna existir
- o watcher local foi reiniciado nesta sessão e pode ainda estar subindo

## Memoria promovida

- topics atualizados: `topics/pricing-and-proposal-calculation.md#Pipeline atual`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum
- contrato: `project/api-endpoints.md#Ajustes de orçamento e opções`

## Veredito

- veredito: conta e campo prontos; navegador bloqueado para não gravar na `main`
- bloqueantes: coluna `halfGuestCount` fora da `main`
- achados: texto com meia zero permanece o de pagantes
