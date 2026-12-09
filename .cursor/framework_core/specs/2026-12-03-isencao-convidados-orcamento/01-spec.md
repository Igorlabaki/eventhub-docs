# Spec — Convidados isentos na locação

## Problema e escopo

Permitir que o dono dispense a cobrança da locação para um número de convidados em orçamentos por pessoa ou por pessoa por hora. A quantidade basta. A elegibilidade por idade é uma decisão do dono.

O escopo cobre os orçamentos montados no painel e apresentados pelo link do cliente. A captação pelo formulário público segue o fluxo atual.

## Requisitos

- **R-01** — Na criação e edição, mostrar **Convidados isentos** junto a **Convidados** em `PER_PERSON` e `PER_PERSON_HOUR`, com zero como padrão.
- **R-02** — Aceitar quantidade inteira de zero até o total de convidados. Recusar valor maior, negativo ou fracionado com erro no campo antes de salvar.
- **R-03** — Cotar a locação com `pagantes = convidados − isentos`. Em `PER_PERSON_HOUR`, aplicar os pagantes à parcela variável cobrada por hora. Em `PER_PERSON`, recalcular também a tarifa extra quando sua base depender do valor por pessoa.
- **R-04** — Manter convidados totais para lotação, agenda, serviços obrigatórios e quantidades de serviços por pessoa. Cortesias de serviço permanecem próprias da linha.
- **R-05** — Reaplicar o piso vigente e o desconto percentual na etapa prevista pelo cálculo. Mostrar quando o piso determinar o valor final.
- **R-06** — Se a quantidade mudar e ficar menor que os isentos, mostrar erro e pedir correção. Ao recotar ou trocar opção, manter a quantidade aplicável ao orçamento editado.
- **R-07** — Salvar e reabrir a quantidade. Orçamento antigo sem o campo equivale a zero. O link mostra convidados, pagantes e isentos quando houver isenção, sem campo de motivo.
- **R-08** — Somente operador autorizado do espaço define a isenção. Em link legado que permita recalcular, o servidor usa a quantidade salva e limita sua aplicação ao novo total de convidados, sem aceitar isenção enviada pelo cliente.

## Dependências

O ajuste pode ser entregue no orçamento de uma opção. Na integração com [Várias opções](../2026-12-03-multiplas-opcoes-orcamento/00-overview.md), persistir e publicar o ajuste por opção.

## Aceite de UX e UI

- Testar a troca de modalidade e um valor acima do total de convidados. O campo aparece junto a **Convidados** quando aplicável, o erro fica junto ao campo e o resumo distingue total, pagantes e isentos.
- Conferir painel e link público em desktop e celular com dados representativos. Verificar leitura do total, acesso à ação principal, foco visível, navegação por teclado, rótulos acessíveis e contraste usando as cores do espaço.
- Exercitar carregamento, erro e recuperação. A tela mantém o contexto e os valores já digitados. Ao corrigir a falha, o usuário retoma a tarefa no mesmo ponto.
- Registrar a verificação visual e funcional na entrega. Se um problema impedir entender o preço ou completar a tarefa, corrigir e repetir o cenário antes do aceite.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
