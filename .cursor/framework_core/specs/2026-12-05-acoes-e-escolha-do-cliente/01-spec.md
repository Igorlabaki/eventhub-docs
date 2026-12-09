# Ações do cliente e escolha no orçamento com opções

## Problema

A apresentação de uma alternativa oculta **Alterar orçamento** e **Alterar serviços**. O atalho de WhatsApp usa **Pedir ajuste**, embora o orçamento comum já ofereça **Conversar com nossa equipe**. A escolha já existe no detalhe e na Visão Geral. Falta assegurar a jornada completa quando o cliente ajusta uma alternativa antes de escolher.

## Objetivos

A apresentação completa oferece as mesmas ações do orçamento comum, sob as mesmas condições aplicáveis. **Escolher esta opção** é a única ação comercial adicional da alternativa. A equipe sabe qual alternativa o cliente confirmou e com quais condições.

## User stories ou cenarios principais

O cliente abre uma alternativa, ajusta o orçamento ou os serviços, confere os valores e decide se quer confirmar. A equipe vê a opção escolhida na Visão Geral e confere a composição que será usada no fechamento.

## Criterios de aceite

| ID | Requisito | Aceite |
|---|---|---|
| R-01 | Paridade de ações | A alternativa oferece **Alterar orçamento**, **Alterar serviços**, **Agendar uma visita**, **Conversar com nossa equipe** e **Compartilhar orçamento**, nas mesmas seções e com as mesmas condições de disponibilidade do orçamento comum. Conferir desktop e celular. |
| R-02 | Alterar orçamento | O diálogo abre com a data, horários e convidados da alternativa. O recálculo mostra o novo período, convidados, serviços aplicáveis e total no detalhe. Ao abrir outra alternativa, ela conserva sua composição publicada. |
| R-03 | Alterar serviços | O diálogo abre com os serviços e quantidades da alternativa. Aplicam-se as regras de serviços obrigatórios e as validações vigentes. O detalhe mostra a composição e o total recalculados. |
| R-04 | Preservar navegação e compartilhamento | Cards continuam sem preços e abrem em **Ver orçamento**. **Voltar às opções** mantém o comportamento atual. **Compartilhar orçamento** copia a entrada da lista, sem parâmetros da alternativa ou credencial de confirmação. |
| R-05 | Escolha explícita | **Escolher esta opção** abre a confirmação com o nome e os valores em conferência. Abrir, voltar e recalcular deixam a escolha pendente. Confirmar exibe **Opção escolhida** para o cliente e preserva as proteções do fechamento. |
| R-06 | Feedback para o espaço | A Visão Geral destaca **Escolhida pelo cliente** na opção correta após atualização da página ou dos dados. Quando o cliente ajustou condições antes de confirmar, a equipe vê a composição efetivamente escolhida. Os valores respeitam a permissão do painel. |
| R-07 | Consistência e compatibilidade | A escolha e sua composição são registradas juntas. Uma confirmação em versão desatualizada pede revisão e uma repetição da mesma escolha tem resultado idempotente. O orçamento comum mantém suas ações e comportamento. |

## Fora de escopo

Redesenho dos cards e do painel, notificações por novos canais e mudanças nas regras tarifárias ou nas etapas de agenda, contrato e cobrança.

## Requisitos implicitos esperados

Aplicar a identidade visual do espaço, os diálogos atuais e as regras de disponibilidade de ações. Controles internos, como trocar fotos, continuam sujeitos à autorização própria.

## Casos de erro e borda obrigatorios

Alteração de capacidade ou serviço obrigatório, cotação indisponível, pernoite, link só de consulta, opção retirada, publicação atualizada durante a confirmação, tentativas concorrentes, confirmação repetida e fechamento iniciado.

## Impacto esperado

O cliente consegue explorar e confirmar uma alternativa no mesmo detalhe. A equipe identifica a escolha e confere o orçamento efetivamente confirmado.

## Areas impactadas

Apresentação pública, diálogos de alteração e serviços, cotação e confirmação de alternativas, Visão Geral do painel.

## Restricoes e cuidados

Aplicar no servidor as validações do orçamento e da versão vigente. A navegação e a simulação de ajuste preservam a proposta base e a publicação. O servidor controla o preço e a autorização da confirmação.

## Dependencias

[Seletor público](../2026-12-05-seletor-publico-opcoes-orcamento/00-overview.md) e [ADR 0003](../../project/adrs/0003-versoes-e-escolha-no-orcamento.md).

## Mapeamento leve requisito -> task -> prova

[Tarefas e provas](04-tasks.md).

## Perguntas em aberto

[Premissas para ajustes e confirmação](02-clarify.md).

## Operacao

- tipo: spec multi-repo
- proxima task: T-04
- execucao recomendada: na ordem de dependências
- proxima acao: alinhar ações da apresentação e validar a semântica dos ajustes
- entrada publica recomendada: [Visão geral](00-overview.md)
