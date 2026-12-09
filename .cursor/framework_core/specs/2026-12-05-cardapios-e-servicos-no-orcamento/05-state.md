# Estado

- 2026-12-05 — Cadastro, proposta comum, opções, apresentação pública, arquivamento, ficha imprimível e revisão de serviços aprovada por link implementados nos repos backend e frontend.
- As artes ficam no S3 e são lidas por escopo de catálogo publicado, proposta ou revisão. O upload aceita uma seleção de vários arquivos e envia cada arte em uma requisição de até 4 MB. Seções, itens ordenados, adicionais e vínculos de mídia usam JSON.
- Revisões preservam a versão anterior, exigem confirmação no link vigente e atualizam serviços e totais. Documentos assinados e cobranças emitidas continuam registrados para revisão pela equipe.
- Limpeza de uploads abandonados disponível em `src/scripts/prune-unlinked-service-artwork.ts`, com retenção padrão de 7 dias, argumento `--days=N` e execução efetiva via `--apply`. Arquivos que tiveram vínculo são preservados para o histórico.
- 2026-12-05 — As três migrations desta entrega foram aplicadas na branch `main` de `igorlabakig/ar756` pelo deploy request [#61](https://app.planetscale.com/igorlabakig/ar756/deploy-requests/61). A leitura do schema confirmou as duas novas tabelas e as nove novas colunas nas tabelas existentes.
- Homologação da jornada completa com a aplicação e o S3 ainda pendente.
- A modernização visual de Serviços é antecedente de frontend. Esta spec acrescenta comportamento ao cadastro e à proposta.
