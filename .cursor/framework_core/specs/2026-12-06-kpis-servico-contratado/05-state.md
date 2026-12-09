# Estado

## Snapshot

- status: `T-01` e `T-02` no código; homologação visual pendente
- ultima task concluida: `T-02` — filtros removidos e cards de contratação
- task em andamento: nenhuma
- proxima task exata: nenhuma; falta a tela autenticada
- prova mais recente: Vitest back 12 (contagem, listagem e serviço) e front 9 (catálogo e markup); lint dos arquivos do painel sem erro

## Delta da ultima task

- mudou: `contractedCount` só com `VIEW_VENUE_SERVICES`; a tela ficou com a busca e os dois cards
- ficou pendente: conferir a tela logada, com a API nova no ar
- lacunas de prova: navegador parou no login; não houve prova com banco real

## Decisoes recentes

- token ausente ou inválido segue 200 e sem o campo, via `readOptionalUserId`
- `canView` não exige edição e não transforma a listagem anônima em 401
- zero no catálogo inteiro mostra **Nenhum**; campo ausente mostra **—**

## Riscos ou bloqueios

- o painel em `localhost:8080` ainda não foi aberto em Serviços
- a API local precisa reiniciar para enviar `contractedCount`; sem isso os cards ficam em **—**

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: código e testes unitários prontos; visual autenticado ainda não visto
- bloqueantes: login no navegador
- achados: a listagem pública continua sem o número
