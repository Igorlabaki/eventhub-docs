# Estado — Sugestões editáveis do print

## Snapshot

- Status: T-01 e T-02 implementadas. T-03 passou no OCR e na revisão automatizada.
- Publicação: frontend 1dd0669 enviado para main.
- Última task concluída: T-02.
- Próxima task exata: T-03, conferência no Novo Orçamento autenticado por dia e por pessoa.
- Provas: 590 testes do frontend. OCR real dos dois anexos confirmou nome, datas, horários, quantidade, categoria e estado de origem. Imagens sintéticas exercitaram o OCR e o patch nas duas modalidades.
- Limite de prova: modal renderizado em teste e patch verificado sem sessão autenticada. Imagens originais e dados dos contatos não foram adicionados ao Git.

## Delta

- O parser preserva alternativas de data, extrai nomes e recupera rótulos quando o OCR junta um horário da barra lateral à linha do cliente.
- O modal permite revisar sugestões e aplicar campos válidos enquanto uma data aguarda escolha.
- Memória promovida: fluxo em `flows/orcamento-por-print-whatsapp.md`.
