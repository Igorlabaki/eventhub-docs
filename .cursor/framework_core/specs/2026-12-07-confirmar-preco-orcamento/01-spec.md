# Confirmar preço na edição

## Problema
Uma alteração de convidados pode substituir o preço combinado sem confirmação.

## Objetivos
Permitir salvar os dados e escolher o total final.

## Fora de escopo
Criação, revisão de opções, pagamentos e recálculo público.

## User stories ou cenarios principais
Ao alterar de 12 para 15 convidados, o vendedor pode preservar o acordo ou aplicar a nova cotação.

## Criterios de aceite
- **R-01** Mostrar os dois totais diferentes antes do desconto no card, sem seleção inicial. Bloquear envio até responder e invalidar resposta antiga.
- **R-02** Salvar os demais dados nas duas escolhas, preservar o acordo ou aplicar o novo preço e dispensar a pergunta se os centavos coincidirem.

## Requisitos implicitos esperados
Comparar valores líquidos em reais e impedir envio durante o cálculo.

## Casos de erro e borda obrigatorios
Recusar comparação vencida e locação negativa. Preservar permutas e edição geral.

## Impacto esperado
Evitar mudança involuntária do total negociado.

## Areas impactadas
Dashboard, atualização por pessoa e documentação do contrato.

## Restricoes e cuidados
Respeitar permissões, serviços, extras e desconto. Sem migração.

## Dependencias
Publicar a API antes do painel.

## Mapeamento leve requisito -> task -> prova
R-01 → T-02 → teste do resumo. R-02 → T-01 e T-02 → testes do caso de uso e interface.

## Perguntas em aberto
Nenhuma para a implementação local.

## Operacao
- tipo: spec
- proxima task: nenhuma local
- execucao recomendada: normal
- repo-local: divisão por frente em 04-tasks.md
- review pre-implementacao: análise no chat
- proxima acao: homologar
- entrada publica recomendada: 05-state.md
