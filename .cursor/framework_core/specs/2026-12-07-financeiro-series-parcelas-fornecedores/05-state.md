# Estado · Séries, parcelas e fornecedores

## Snapshot

- status: lote T-01 a T-04 no código; schema na `main` (deploy request 64)
- ultima task concluida: `T-04`, Apresentar série, parcelas e comprovantes
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta spec; a fase 3 segue após review
- prova mais recente: Vitest backend calendário 4, série 7 e fase 1 7; Vitest painel 3 e prévia 2; `prisma validate` ok

## Delta da ultima task

- mudou: série com âncora civil e chave nominal, parcelas com soma exata, fornecedor da organização, comprovante em quarentena e prévia no painel.
- ficou pendente: homologar no navegador. A migration `20261207180000_add_fin_series` está na `main` (deploy request 64).
- lacunas de prova: inspeção sem arquivo real no S3; o teste confere a assinatura dos primeiros bytes.

## Decisoes recentes

- geração automática começa em max(âncora, hoje) e para em 90 dias; exceção e baixa não são reescritas.
- baixa parcial passa a caber no saldo; o excesso continua recusado.

## Riscos ou bloqueios

- o schema novo está na `main`; a gravação da agenda deixa de depender da tabela ausente.
- comprovante limpo usa URL `example.invalid`, não um bucket.

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: implementado localmente, review de entrega não rodou
- bloqueantes: nenhum de schema; a review de entrega não rodou
- achados: dois workers convergem na chave série + data nominal
