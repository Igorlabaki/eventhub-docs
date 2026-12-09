# Estado da spec

- Data: 2026-12-05
- Status: T-01 a T-03 implementadas localmente. T-04 com validação local e homologação da integração pendente
- Frente: frontend
- Próxima etapa: homologar com autenticação, API e conta Google de teste
- Verificação local: build e 628 testes do frontend passaram. Lint dos arquivos tocados passou. O lint geral acusa erros em outros arquivos.
- Edge com dados fictícios em 360, 768 e 1280 px: padrão de cada largura, alternância de visão, navegação, Hoje, lista de excedentes, detalhe e restauração de foco.
- Edge com serviços simulados: criação, atualização e confirmação de exclusão de datas e status conectado do Google Calendar. OAuth e persistência em ambiente autenticado ficam para homologação.
- Durante a implementação, o formulário de edição passou a enviar o ID da data exigido pelo contrato de atualização existente.
- A consulta inicial e os recarregamentos exibem um skeleton de Mês ou Lista. O aviso de carregamento continua disponível para leitores de tela.
- O painel de eventos e visitas usa `GET /dateEvent/list?venueId=…&includeDetails=true`. A API aplica permissões do espaço à projeção do orçamento. A Lista de convidados abre `/proposal/:id/attendance-list`, a tela interna de Lista de Presença.
- O reagendamento de datas vinculadas segue as permissões de Datas da proposta. Eventos que dependem do período do orçamento ou da opção publicada seguem as regras de alteração do orçamento. Visitas sem orçamento usam o título e o intervalo registrados, com reagendamento pela permissão de edição da Agenda.
- Verificação da ampliação do painel em 2026-12-06: build e 22 testes focados passaram. A rodada de navegador para os novos atalhos ficou pendente após limites de tempo do Edge headless e do navegador integrado.
- Artefatos relacionados: análise de UI/UX e duas imagens conceituais apresentadas no chat

