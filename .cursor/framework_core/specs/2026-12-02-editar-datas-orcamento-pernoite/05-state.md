# State — Edição de pernoite

- Status: T-01 a T-03 implementadas e verificadas localmente, prontas para revisão.
- Última task concluída: T-03.
- Task em andamento: nenhuma.
- Próxima task exata: nenhuma. Próxima ação: revisão de entrega.
- Prova em Edge local: a UI chamou os schemas e use cases reais via HTTP com persistência em memória. Salvar descrição e reabrir preservou duas noites. Alterar checkout produziu três noites e R$ 1.500 na prévia e na leitura após salvar. Checkout inválido foi rejeitado e o evento convencional manteve data única.
- Testes focados: 44 no backend e 13 no frontend. TypeScript do backend, lint dos arquivos alterados e build do frontend aprovados.
- Suíte completa do backend: 727 passaram, um foi ignorado e dois falharam em outros fluxos. As falhas estão em `image-show-on-proposal.spec.ts` (visibilidade de foto) e `use-case-list-permitted-venue.spec.ts` (marca dos espaços).
- Delta: contrato aditivo de intervalo, dois campos de data no painel e documentação das rotas.
- Publicação: commits na main, API f79e72ca antes do painel 09b0895. O fluxo autenticado e o banco de produção não foram usados no teste funcional.
- Decisão recente: identificar o modo pelo espaço e intervalo gravado, independentemente da categoria comercial.
- Riscos: preservar preço manual e descontos e impedir perda de checkout em chamadas legadas.
- Memória promovida: contrato em `project/api-endpoints.md`.
