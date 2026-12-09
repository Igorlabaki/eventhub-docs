# Requisitos e critérios de aceite

A grade mensal atual é a única visualização. A faixa do Google Calendar compete com a agenda, a navegação fica distante do mês e o detalhe do item selecionado aparece abaixo da grade.

| ID | Critério de aceite |
|---|---|
| R-01 | Nova data é a ação principal. Google Calendar aparece como ação ou status secundário e conserva os estados de carregamento, conexão, reconexão e permissão já existentes. A explicação sobre a sincronização fica acessível junto ao controle. Uma falha de integração não bloqueia a consulta da Agenda. |
| R-02 | O mês aparece entre as setas anterior e próxima. Hoje retorna ao mês da data atual e leva ao grupo do dia na Lista, quando houver. Alternar Mês / Lista preserva mês e filtro. A navegação cruza dezembro e janeiro corretamente. |
| R-03 | A grade usa dias da semana abreviados, destaque para hoje e tratamento distinto para o compromisso selecionado. Cada item mostra horário, título e indicação textual do tipo, inclusive quando abreviado. Dias com excesso de itens permitem acessar todos por + N compromissos. |
| R-04 | A Lista agrupa os compromissos por dia no mês visível e ordena cada grupo por horário. Todos os tipos, Evento, Visita e Outros usam a mesma filtragem nas duas visões. Um mês vazio e um filtro sem resultados apresentam mensagens distintas. |
| R-05 | O painel compartilhado mostra título, tipo, data e intervalo. Eventos exibem cliente ou empresa, categoria, status do orçamento, convidados previstos e observações quando disponíveis e permitidos. Os atalhos abrem Lista de Presença, visão geral, edição do evento e Programação. Visitas exibem visitante, contato, observações do orçamento e vínculo, com ações de reagendamento, WhatsApp e consulta do orçamento conforme acesso e dados. Alterar data e horário e Editar data reaproveitam o formulário da Agenda. |
| R-06 | Desktop abre em Mês e celular abre em Lista. A escolha manual vale enquanto a tela estiver aberta. A 360 px, a página não tem rolagem horizontal e o detalhe pode ser aberto e fechado sem perder a posição na lista. Ações têm nome acessível, foco visível e funcionam por teclado. |
| R-07 | A Agenda preserva o espaço ativo, a semântica wall-clock em ambas as visões e as regras atuais de acesso. Durante a consulta, um skeleton acompanha o formato da visão ativa. Os estados de erro e agenda vazia têm mensagens próprias. A opção Tentar novamente reaproveita a consulta existente. Trocar de espaço, ocultar um item com filtro ou excluí-lo limpa a seleção quando ela deixa de ser válida. |

## Fora de escopo

Visões Semana e Dia, arrastar compromissos, criar pelo clique na grade, redesign do formulário, novas permissões, mudanças de schema ou de sincronização.
