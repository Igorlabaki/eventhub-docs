# Spec — Preço negociado por item do orçamento

## Problema e escopo

Permitir editar o preço unitário de uma linha da cotação no painel. A **hora extra da locação** faz parte da entrega inicial, assim como os serviços selecionados com preço unitário identificado na cotação.

O escopo cobre os orçamentos montados no painel e apresentados pelo link do cliente. A captação pelo formulário público segue o fluxo atual.

## Requisitos

- **R-01** — Exibir **Ajustar preço** na linha elegível, com preço automático de referência, unidade e campo de valor com duas casas em reais.
- **R-02** — Aplicar o valor à linha da opção aberta. Recalcular subtotal pela quantidade cobrada após cortesias. Para 2 h a R$ 250, subtotal de R$ 500.
- **R-03** — Oferecer **Restaurar preço da tabela**. A limpeza recota a linha pela regra automática vigente no painel.
- **R-04** — Preservar o ajuste salvo ao alterar quantidade, reabrir ou copiar opção. Após a cópia, alterações de preço em uma opção ficam isoladas das demais e do catálogo.
- **R-05** — Bloquear valor inválido e recusar item inexistente, removido, de outro espaço ou incompatível com a unidade atual. Ao trocar modalidade ou unidade, sinalizar ajuste incompatível antes de publicar.
- **R-06** — Aplicar a composição ao piso da locação e ao desconto percentual conforme as regras atuais. Identificar claramente quando um total manual prevalecer e oferecer aplicação do valor calculado.
- **R-07** — Mostrar no link quantidade, unidade efetiva e subtotal. Preço de referência e ação de edição ficam no painel.
- **R-08** — A API aplica ajustes apenas de operador autorizado. Publicar e recarregar preserva o preço aceito mesmo após mudanças no catálogo. Propostas antigas mantêm a composição gravada.

- **R-09** — Exibir **Ajustar preço** na linha de hora extra da locação quando houver extras apuradas. Com 2 horas extras a R$ 250/h e 1 hora de cortesia, cobrar 1 hora a R$ 250. Salvar a tarifa negociada na opção e mantê-la ao alterar a quantidade de horas extras.

## Dependências

O ajuste pode ser entregue no orçamento de uma opção. Na integração com [Várias opções](../2026-12-03-multiplas-opcoes-orcamento/00-overview.md), persistir e publicar o ajuste por opção.

## Aceite de UX e UI

- Testar a negociação e a restauração na linha **Hora extra**, incluindo 2 h com 1 h de cortesia. A referência e o valor negociado ficam identificáveis no painel. O link mostra unidade, quantidade cobrada e subtotal.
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
