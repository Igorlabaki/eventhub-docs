# State

## Snapshot

- status: `T-01` a `T-04` escritas; nao promovida a producao
- ultima task concluida: `T-04`
- task em andamento: nenhuma
- proxima task exata: nenhuma
- prova mais recente: vitest back dominio 14+5 e links 15+31; vitest front geradores 24 e `VenueSettings` 8

## Delta da ultima task

- mudou: save, verify e delete nao chamam a Vercel; hrefs de apresentacao, formulario e regras e os geradores do dashboard usam o hostname `PENDING` ou `ACTIVE`; a aba geral lista os redirects
- ficou pendente: o redirect no provedor de cada espaco, fora desta spec
- lacunas de prova: nenhum browser; dominio real nao foi aberto

## Decisoes recentes

- a porta `VercelVenueDomainRegistrar` ficou no repositorio e saiu dos use cases
- orcamento sem codigo continua em `/proposal/{id}/...`

## Riscos ou bloqueios

- sem o redirect no provedor, a URL curta nao abre o EventHub
- dominio ja anexado na Vercel antes desta fatia nao e removido

## Memoria promovida

- topics atualizados: `topics/public-pages-and-branding.md#Riscos`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote executado em L2; review de entrega nao rodou
- bloqueantes: nenhum
- achados: hostname salvo basta para a URL; a pagina segue no host padrao
