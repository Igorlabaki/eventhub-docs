# Clarify — Edição de pernoite

| Pergunta | Premissa | Risco |
|---|---|---|
| O que identifica o fluxo de pernoite? | Usar `hasOvernightStay` do espaço da proposta, como na criação. Preservar também um intervalo multidiário válido já gravado quando a configuração do espaço tiver mudado. | Usar apenas `type` esconderia checkout de propostas `EVENT`. |
| Como tratar checkout antigo ausente ou inválido? | Exibir o erro e pedir uma data explícita, sem reparo em lote ou data presumida. | Uma data inferida pode alterar noites ou preço. |
| Como tratar desconto e valor manual? | Preservar as regras atuais da edição e recalcular os componentes automáticos quando o período mudar. | O orçamento pode perder desconto ou trocar o preço definido manualmente. |
| Como comprovar a entrega? | Usar proposta fictícia e comparar o que o painel cotou com a leitura após o salvamento. | A interface pode parecer correta mesmo com gravação incorreta. |
