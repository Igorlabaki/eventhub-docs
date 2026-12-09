# State — Preço negociado por item do orçamento

- Status: implementação local entregue para revisão e homologação.
- Delta: Preço unitário em centavos na entrada, incluindo hora extra. Serviços cotados armazenam preço efetivo e indicação de negociação.
- Provas locais: schema Prisma validado, 193 testes focados no backend e 18 no frontend.
- Próxima ação: validar painel e link em navegador desktop e celular e rodar o fluxo integrado com banco de teste.
- As migrations estão no repositório e aguardam aplicação conforme o processo do PlanetScale.
- Premissas em aberto: [02-clarify.md](02-clarify.md).
- Divisão repo-local: pendente de `fw:split`.
