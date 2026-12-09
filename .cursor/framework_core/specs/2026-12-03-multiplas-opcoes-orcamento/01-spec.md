# Spec — Várias opções no mesmo orçamento

## Problema e escopo

Agrupar alternativas do mesmo cliente e espaço em um orçamento público. O painel edita uma opção por vez. No link publicado, o cliente compara as opções e confirma uma para fechamento.

O escopo cobre os orçamentos montados no painel e apresentados pelo link do cliente. A captação pelo formulário público segue o fluxo atual.

## Requisitos

- **R-01** — Criar o orçamento com uma opção e dados de cliente compartilhados. **Adicionar opção** copia a opção atual como rascunho independente. A quantidade de opções não tem limite comercial fixo.
- **R-02** — Cada opção tem nome, período, convidados, serviços, valores e condições da própria cotação. Mostrar lista com nome, data e total, destaque da opção aberta e suporte a ordenar e excluir rascunhos. Exigir pelo menos uma opção publicável.
- **R-03** — Mostrar um formulário por vez. Preservar edições ao alternar opções e deixar claro quais mudanças estão no rascunho. No desktop, exibir a composição junto ao formulário. No celular, oferecer **Ver valores**.
- **R-04** — **Prévia do cliente** reflete o rascunho completo. **Publicar alterações** substitui atomicamente a versão visível no mesmo link. Erro mantém a versão anterior disponível.
- **R-05** — No link, mostrar opções antes de fotos, com nome, data, horário, total e diferenças úteis. **Ver detalhes** expande itens da opção. No celular, usar lista vertical. Mostrar fotos, localização e apresentação do espaço uma vez.
- **R-06** — Com uma opção, apresentar o resumo diretamente. Em várias opções, usar **Pedir ajuste** como ação secundária e preservar as ações legadas de orçamentos anteriores.
- **R-07** — **Escolher esta opção** abre etapa de confirmação com nome, data, horário e total. Somente uma opção por versão publicada pode ser confirmada. Atualizar a página com o estado escolhido e informar ao painel qual segue para fechamento.
- **R-08** — Confirmação usa a versão visualizada e é idempotente. Se o link mudou, pedir a recarga da proposta. Escolhas simultâneas distintas não podem prevalecer juntas.
- **R-09** — Exibir **Horário proposto** enquanto a reserva estiver pendente. A escolha não muda `approved`, não cria pagamento, contrato ou evento. O fechamento usa os dados da opção escolhida.
- **R-10** — Se o dono mudar condições comerciais após a escolha e antes do fechamento, pedir confirmação explícita para publicar e reabrir a escolha. Preservar histórico do aceite anterior. Bloquear revisão comercial pelo fluxo de opções quando houver evento fechado, pagamento ou contrato já emitido.
- **R-11** — Orçamentos antigos seguem abrindo nos links existentes. A lista de orçamentos conta um orçamento por cliente e negociação, e agenda e relatórios de receita contabilizam apenas a opção efetivamente fechada.

## Dependências

O fluxo pode publicar opções com a cotação atual. Integrar cópia, isolamento e publicação dos ajustes conforme cada spec for entregue. [Convidados isentos na locação](../2026-12-03-isencao-convidados-orcamento/00-overview.md), [Horas extras de cortesia na locação](../2026-12-03-horas-extras-cortesia-orcamento/00-overview.md), [Preço negociado por item do orçamento](../2026-12-03-preco-negociado-item-orcamento/00-overview.md).

## Aceite de UX e UI

- Testar uma opção, três opções e uma lista longa. O dono identifica qual opção está editando e quais mudanças estão em rascunho. No celular, o cliente percorre a lista sem rolagem horizontal, abre detalhes e confere data, horário e total antes de confirmar. Uma versão desatualizada informa como recuperar a escolha.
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
