# Design de interface e implementação

## Hierarquia

1. Cabeçalho Agenda com Nova data no botão primário e Google Calendar em ação secundária. Ao conectar, informar que a integração cria e atualiza os compromissos gerenciados pelo EventHub.
2. Barra do período com anterior, mês e ano, próximo, Hoje, filtro de tipo e alternância Mês / Lista. Em telas estreitas, quebrar os controles em linhas.
3. Conteúdo com grade ou grupos por dia. Mostrar primeiro os horários e os títulos. O detalhe fica ao lado quando há largura suficiente e abre em sobreposição acessível em telas estreitas.

## Sistema visual e acessibilidade

Reaproveitar DashboardLayout, Button, Card, Badge, controles de seleção e o componente de painel ou diálogo já usado pelo projeto. Seguir Eventos e Contatos como referências de densidade e espaçamento. Usar tokens do tema para fundo, borda, texto, contraste de foco e ação primária. O roxo representa ação e seleção. Evento usa azul, Visita usa verde e Outros usa tom neutro. O tipo também aparece em texto.

Dar nome às setas de mês e expor o estado dos botões Mês / Lista. Manter foco inicial, fechamento por Escape e devolução do foco ao item acionador quando o detalhe abrir como diálogo. Diferenciar hoje de selecionado visualmente e na semântica acessível.

## Integração com a tela atual

- Entrada em VenueSchedule.tsx, no frontend. Manter react-big-calendar para Mês e usar a mesma coleção de DateEvent como origem da Lista e dos detalhes.
- Controlar mês, modo, tipo e seleção na própria tela. Reaproveitar lib/wall-clock-datetime.ts para converter e apresentar datas e horários, sem interpretar datas de evento como instantes UTC.
- Preservar o calendário correto em pt-BR, incluindo os dias vizinhos de outros meses. A captura mensal da análise tem numeração incorreta na última semana e serve como referência de composição visual.
- Reutilizar a integração existente e seus tratamentos de permissão. O trabalho de Google Calendar nesta spec abrange a posição e a apresentação dos controles.
- Topologia e dados persistidos seguem os contratos atuais. Não há nova rota, API, migração, dependência externa ou mudança no fluxo OAuth.
