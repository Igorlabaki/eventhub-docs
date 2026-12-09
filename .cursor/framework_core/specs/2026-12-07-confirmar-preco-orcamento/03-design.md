# Design

Frontend bloqueia botão e envio. Backend valida os valores apresentados, usa o orçamento persistido para manter e ajusta a locação negociada respeitando serviços e extras. Contrato aditivo sem migração.

## Contrato

PUT /proposal/updatePerPerson recebe data.priceDecision opcional com action (keep ou apply), savedCents, proposedCents e manual. A API compara os centavos com a proposta persistida e com o novo total líquido antes de gravar. Uma comparação vencida retorna 400. Sem o campo, permanece o contrato anterior. Publicar primeiro o backend.

Ao editar uma proposta com cotação, o painel exige uma escolha quando o total líquido muda. Manter preserva o total e o desconto gravados. A diferença é absorvida pela locação negociada, que precisa cobrir os serviços e as horas extras sem ficar negativa. Aplicar usa a cotação atual ou o total digitado explicitamente. Espaços sem cálculo automático continuam usando o campo Total.
