# Clarify — Horas extras de cortesia na locação

## Premissas

| Pergunta | Proposta para revisão | Risco |
|---|---|---|
| Qual é a regra para `PER_PERSON_HOUR` puro? | Propor que duração padrão configurada delimite as extras, ainda que o cálculo atual cobre todas as horas na mesma linha. Sem duração padrão válida, ocultar o controle. | O espaço pode interpretar toda a duração como uma tarifa única sem pacote. |
| Horas fracionadas são permitidas? | Reutilizar o passo e a precisão praticados pela locação na modalidade. Conferir a precisão aceita pelo formulário e pela API na implementação. | Arredondar a cortesia para inteiro pode cobrar uma parte negociada. |
| E se houver piso ou total manual? | O piso segue a política atual com efeito explícito. Identificar modo manual e permitir ao dono aplicar o total calculado ou confirmar o manual. | A composição e o valor oferecido podem dar mensagens diferentes. |
