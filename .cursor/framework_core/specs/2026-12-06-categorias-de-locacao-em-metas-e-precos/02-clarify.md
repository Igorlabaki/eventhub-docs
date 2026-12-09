# Decisões de produto

## Requisitos do pedido

- O espaço cria e nomeia suas categorias com um campo de texto livre. Filmagens é um exemplo de configuração. Os únicos nomes criados na implantação são **Eventos na AR756** e **Estadia na Guaecá House**, vinculados ao preço que cada espaço já usa.
- Cada categoria tem seus próprios adicionais, descontos e mínimos. A configuração é feita em Metas e Preços.
- O protótipo apresenta um seletor de categorias, um detalhe com as regras da categoria e uma área de metas gerais. A criação permite começar sem regras ou copiar as de outra categoria.

## Premissas para a primeira entrega

| Decisão | Comportamento proposto |
|---|---|
| Configuração atual | Continua acessível na tela em `Preço atual do espaço` quando estiver sem vínculo. A equipe pode criar uma categoria com nome livre e vinculá-la a esse preço. A AR756 e a Guaecá House já recebem o vínculo inicial solicitado. |
| Categoria quando o orçamento chega sem escolha | Eventos cobre o fluxo de evento da AR756. Estadia cobre o fluxo de pernoite da Guaecá House. A escolha explícita de outra categoria vence. Pedidos legados de outros tipos continuam com seu comportamento atual e o histórico permanece como foi gravado. |
| Nome, unidade e tipo | O nome de locação é independente do cálculo, do formato de agenda e do tipo técnico da proposta. Duas categorias podem ter o mesmo tipo ou unidade. A classificação de eventos usada nos relatórios continua no fluxo operacional correspondente. |
| Cobrança parcial de hora | Cobrar proporcionalmente aos minutos. Duração mínima significa o menor intervalo aceito. O piso em reais define o menor valor de locação. Esses campos podem ser configurados separadamente. |
| Regra por dia | Disponibilidade e preço são controles distintos. A cotação por hora da primeira versão deve caber em um dia civil, com término à meia-noite permitido como limite desse dia. Os fluxos legados de pernoite seguem o calendário atual. |
| Metas | Consolidam as propostas fechadas do espaço. O reajuste por meta continua na configuração atual e pode ser influenciado pelo faturamento das categorias cadastradas. Categorias com preço próprio usam os próprios adicionais, descontos e mínimos. |
| Cópia de regras | Copia adicionais, descontos e pisos, inclusive intervalos. A nova categoria define os próprios dias. Uma regra exclusiva de um dia indisponível permanece identificada como sem efeito até a equipe revisar a condição. |
| Arquivamento | Remove a categoria do cadastro de novas propostas. Propostas e revisões existentes mantêm sua cópia comercial. Se a categoria usava o preço atual do espaço, arquivar retira esse vínculo e mantém a configuração atual disponível para fluxos legados. |
| Versões | Todas as opções de uma proposta compartilham a categoria. O vendedor pode trocá-la enquanto monta o rascunho, com recotação e revisão. Após a primeira publicação, outra categoria entra por um novo orçamento. |
| Choque de agenda | Início inclusivo e fim exclusivo, permitindo reservas contíguas. A aprovação confirma a disponibilidade do mesmo espaço e considera os tipos que hoje bloqueiam a agenda. |
| Exposição pública | Ao habilitar categorias no formulário, a equipe oferece as categorias ativas com os nomes que cadastrou. Pode nomear a oferta atual para incluí-la ou usar as categorias novas. Com a lista vazia ou a exibição desabilitada, o formulário segue o fluxo atual. A configuração de ajustes e metas fica no painel autorizado. |

## Pontos para revisão

- Confirmar a cobrança proporcional aos minutos. Se a operação exigir blocos de meia hora ou hora cheia, a mudança fica restrita ao cálculo da locação por hora e ao texto da prévia.
- Confirmar o reajuste do preço atual sobre a receita consolidada. Se alguma origem de faturamento ficar fora desse gatilho, explicitar o recorte mantendo a meta do espaço consolidada.
- Homologar a configuração de teste de pernoite e os consumidores legados antes de habilitar categorias em um espaço real. O cadastro, os contratos e os testes podem avançar com as premissas registradas.
