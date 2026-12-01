# State

## Snapshot

- status: `T-01` a `T-04` no codigo; review de entrega nao rodada
- ultima task concluida: `T-04`
- task em andamento: nenhuma
- proxima task exata: nenhuma; o humano decide `fw:review` entrega
- prova mais recente: vitest back 18 no dominio e 5 na porta HTTP; `npx prisma validate`; vitest front 8 na aba geral e 4 no gerador de `/links`

## Delta da ultima task

- mudou: porta HTTP da Vercel com timeout, retry so em 5xx e add idempotente; verify marca `ACTIVE`; delete devolve o resolve a 404
- ficou pendente: nenhum attach real
- lacunas de prova: em `127.0.0.1:8080/links` o reload fica na rota e mostra que o host padrao nao abre espaco; falta o mesmo reload num host de teste com dominio `ACTIVE`

## Decisoes recentes

- sem `VERCEL_TOKEN`, `VERCEL_TEAM_ID` e `VERCEL_PROJECT_ID` a porta fica desligada e nao chama a rede
- hostname `PENDING` ou `REMOVED` nao entra no Abrir, no QR nem no resolve

## Riscos ou bloqueios

- `DR-10`: nao associar `www.ar756.com`
- `DR-09`: sem token a porta real fica desligada
- tabela `venue_domain` na `main` pelo deploy request `#55`; a branch `add-venue-domain` foi apagada

## Memoria promovida

- topics atualizados: `topics/public-pages-and-branding.md` (rota `/links` e host do QR)
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: nenhum
- bloqueantes: nenhum de execucao
- achados: nenhum
