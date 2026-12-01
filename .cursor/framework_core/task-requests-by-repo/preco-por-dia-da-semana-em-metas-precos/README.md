# Sugestão de preço por dia da semana em Metas/Preços

- [Request canônico](../../task-requests/preco-por-dia-da-semana-em-metas-precos-request.md), faixa B.
- [Backend](backend/preco-por-dia-da-semana-em-metas-precos-request.md) entrega o contrato sem filtros preservando o modo legado.
- [Frontend](frontend/preco-por-dia-da-semana-em-metas-precos-request.md) consome o contrato e monta o card em Metas/Preços.
- [Docs](docs/preco-por-dia-da-semana-em-metas-precos-request.md) sincroniza os artefatos compartilhados.
- Ordem de publicação: API e depois frontend. O recorte mantém a janela de 24 meses para sugerir o preço.
- Estado: implementação local e testes focados concluídos. Comparação no navegador pendente.
