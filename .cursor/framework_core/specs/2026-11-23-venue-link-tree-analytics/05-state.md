# Estado

- snapshot: `T-01` a `T-04` implementadas; `T-05` documental feita e bloqueada na prova de banco
- última task concluída: `T-04`
- task em andamento: `T-05`, sem escrita em produção
- próxima task: aplicar a migração no fluxo autorizado e gravar `PUBLIC_SURFACE_ACTIVATED_AT`
- prova mais recente: `prisma validate`; vitest back `use-case-public-surface-stats` 5 e `use-case-record-public-surface` 3; vitest front `public-surface` 4 e `VenueLinkTree` 11
- delta: tabelas aditivas no schema, stats com `VIEW_VENUE_SITES`, beacon e redirect, coleta nas páginas públicas e KPIs na tela interna
- lacunas de prova: `ON DUPLICATE KEY` não executado no PlanetScale; browser autenticado e domínio próprio não percorridos; branch `add-public-surface` some ao fechar a janela do `#56`
- decisões recentes: incremento por SQL atômico; corte de ativação permanece nulo até o deploy autorizado
- risco atual: publicar o cliente antes da API e da migração conta janelas diferentes
- memória promovida: nenhum
