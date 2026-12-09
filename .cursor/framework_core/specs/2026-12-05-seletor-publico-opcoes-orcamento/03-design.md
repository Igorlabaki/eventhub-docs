# Design

## Criação interna

Usar os formulários `PerPersonProposalForm` e `PerDayProposalForm` da base atual. A ação comum reproduz o comportamento observado na `main` em `98564ea`, inclusive o caminho para detalhes e o reset. A ação de opções usa os mesmos dados mínimos e segue para o editor existente. Evitar que cliques concorrentes criem duas propostas. Manter a entrada do editor nas propostas já criadas.

## Lista pública

O endereço público existente atua como entrada. O estado de publicação determina a tela. Um rascunho mantém a entrada direta no orçamento comum. Uma publicação ativa abre uma lista própria, com identidade visual da casa e cards compactos. Exibir apenas informações específicas de cada opção disponíveis no snapshot, com data e horários na semântica wall-clock. Acessibilidade por teclado, links com nomes descritivos e cards adaptados a telas estreitas.

## Apresentação da opção

O detalhe usa `?opcao=<id>&versao=<revisão>` no endereço da proposta, inclusive na rota por UUID. A mesma página aceita dados do orçamento comum ou da opção publicada. A apresentação combina conteúdo compartilhado da casa com período, convidados, serviços, ajustes e valores da alternativa. Em pernoite, mostra check-in e checkout da alternativa. O investimento aparece no detalhe com a composição publicada.

Quando um snapshot for insuficiente para um detalhe equivalente, evoluir a projeção pública de forma aditiva e tratar publicações já gravadas com os dados disponíveis. Validar pertencimento à proposta e à versão antes de renderizar. Manter a confirmação explícita existente no detalhe, a autorização existente e a composição materializada para o fechamento.

## Retorno e prévia

Usar um link para a lista no topo do desktop e uma ação flutuante no mobile, reaproveitando o padrão visual de `ManageProposalButton` e verificando colisão com ações fixas. Recuperar posição e foco por ID de card. Preservar o contexto autorizado de confirmação ao navegar dentro da mesma publicação sem persistir credenciais em URLs de consulta, storage ou logs. O roteamento deve prever acesso direto e atualização do navegador.

A prévia usa a mesma lista e o mesmo detalhe com ações simuladas. A lista sem preço vale também na prévia pública simulada. Validar desktop e mobile em ambiente de teste com opções de conteúdo distinto.
