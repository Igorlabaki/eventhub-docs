# Design técnico e UX

## Tela Metas e Preços

Primeiro acesso de um espaço que começa com o catálogo vazio.

```text
Metas e Preços
Preços por categoria     Metas do espaço

Categorias de locação
Nenhuma categoria cadastrada
[+ Nova categoria]

Preço atual do espaço
[Editar preço atual]    [Criar categoria com este preço]
```

Exemplo após o cadastro de duas categorias com nomes digitados pela equipe.

```text
Metas e Preços
Preços por categoria     Metas do espaço

Categorias de locação    Filmagens                [Editar preço e dias]
Eventos · R$ 120/pessoa  R$ 350/hora · Seg a sex · Duração mínima de 3 h
Filmagens · R$ 350/hora
[+ Nova categoria]       Adicionais               [+ Adicional]
                         Sexta-feira                              +15%

                         Descontos                [+ Desconto]
                         Nenhum desconto configurado

                         Preços mínimos           [+ Preço mínimo]
                         Piso padrão                      R$ 1.050,00
```

- Desktop usa lista de categorias e detalhe. Celular coloca a seleção acima da edição. Cada regra e cada formulário mostram a categoria de destino. A aba de metas abre as metas atuais do espaço sem depender da seleção.
- Na implantação, a lista da AR756 já mostra **Eventos** e a da Guaecá House já mostra **Estadia**, com a indicação **Usa o preço atual**. A equipe pode renomear a categoria e cadastrar outras pelo mesmo formulário.
- **Nova categoria** abre com o campo **Nome da categoria** vazio. Pede formato de agenda, tipo operacional, unidade, valor e dias. Mostra a duração mínima para hora e permite copiar regras ao criar quando houver outra categoria. Os formulários aceitam qualquer combinação de nome e unidade com configuração operacional válida. Usar os padrões existentes de `VenueGoals`, com rótulos e erros associados aos campos.
- **Preço atual do espaço** dá acesso à configuração anterior enquanto ela não estiver vinculada a uma categoria. **Criar categoria com este preço** pede que a equipe escreva o nome. Após o vínculo, a categoria aparece na mesma lista das demais, com a indicação **Usa o preço atual**. O rótulo da interface para a configuração anterior fica fora da lista de categorias e do formulário público.
- O controle **Mostrar categorias no formulário público** permite colocar a lista no ar quando o espaço quiser. Se a oferta anterior também precisar aparecer na lista, a equipe a inclui pelo cadastro com nome próprio. A tela mantém os cadastros disponíveis para uso interno antes dessa escolha.
- A categoria selecionada permanece ao navegar entre abas. Salvar atualiza apenas o painel daquela categoria. Ao trocar de contexto com dados alterados, oferecer voltar à edição ou descartar. Renderizar estados de carregamento e erro no bloco afetado. Atualizações concorrentes de configuração exibem conflito e permitem recarregar a versão atual.

## Cadastro e persistência

| Registro | Dados e invariantes |
|---|---|
| `VenueRentalCategory` | Identificador estável, `venueId`, nome informado pelo espaço, chave de unicidade por espaço, unidade, tipo de proposta, formato de agenda, preço em centavos, dias permitidos, duração mínima em minutos, piso padrão em centavos, versão e `archivedAt`. Uma categoria vinculada ao preço atual usa um adaptador para os campos comerciais existentes. |
| `Venue` | `legacyRentalCategoryId` opcional, preenchido no vínculo com o preço atual. A criação com vínculo é transacional. `rentalCategoriesPublicEnabled` controla a apresentação pública e começa desabilitado para espaços existentes. |
| `SeasonalFee` e `MinimumPricePeriod` | `rentalCategoryId` opcional. Regra sem categoria explícita pertence à configuração atual do espaço. Uma categoria com preço próprio consulta somente regras do próprio ID e espaço. Incluir índices de acesso por espaço e categoria conforme as consultas implementadas. |
| `Proposal` e opções | `rentalCategoryId` opcional e cópia comercial versionada da locação. No rascunho e na publicação com opções, incluir no JSON existente. O aceite grava o mesmo detalhamento na proposta na transação já usada para a opção escolhida. |

A migração acrescenta o schema. A configuração de preços anterior segue em `Venue` e nas regras sem categoria explícita. A categoria vinculada e as APIs legadas leem e gravam essa única configuração pelo adaptador. Os orçamentos históricos continuam usando o preço e os campos gravados na época.

Validar nome preenchido e unicidade por espaço, sem inferir regra pelo texto digitado. Validar unidade, dias, duração e propriedade do espaço no servidor. A cópia lê e grava regras em uma transação. Arquivamento é lógico. Se houver vínculo com o preço atual, limpá-lo na mesma transação e preservar os dados comerciais antigos. A configuração legada conserva o modelo existente, inclusive nos espaços sem cotação automática.

## Vínculos iniciais de preço

| Espaço | Categoria inicial | Fluxo compatível | Configuração aplicada |
|---|---|---|---|
| AR756 | Eventos | Proposta operacional `EVENT` no período compatível | Preço, disponibilidade, ajustes e pisos atuais da AR756 |
| Guaecá House | Estadia | Proposta operacional `OVERNIGHT` em estadia | Diária e condições atuais de pernoite, incluindo mínimo de noites e horários de entrada e saída |

Aplicar o cadastro inicial somente aos IDs estáveis dos dois espaços. Confirmar os IDs no ambiente da implantação. O nome comercial é dado de cadastro e a resolução usa o vínculo por ID. Fazer a criação da categoria e do vínculo na mesma transação, com identidade de cadastro inicial estável por espaço. Usar essa identidade também ao consultar registros arquivados, para que uma nova execução preserve vínculos já resolvidos, renomeações e arquivamentos manuais. Se já houver outro vínculo, preservá-lo. Uma colisão com categoria preexistente requer conciliação pelo ID antes de gravar. Os demais espaços continuam com o catálogo inicial vazio.

## Contrato e autorização

| Fluxo | Entrada | Saída |
|---|---|---|
| Painel de categorias | `venueId`, nome, categoria de destino, versão esperada ao editar, configuração, eventual ID de origem para copiar ou opção de vincular ao preço atual | Categorias do espaço, vínculo com o preço atual, configuração e regras do item selecionado |
| Formulário público | Referência pública do espaço | Para categorias habilitadas, ID, nome escolhido pelo espaço, unidade, formato de agenda e dias disponíveis. Com a lista vazia, exibir o formulário atual. |
| Cotação, criação e edição | `rentalCategoryId` opcional e os campos de período, presença e serviços da rota atual | ID e nome da categoria, unidade, tarifa de referência, quantidade cobrada, ajustes, piso aplicado, subtotal da locação e totais existentes |
| Publicação, leitura e aceite | Revisão e chave da cotação, quando o fluxo existente as suporta | Composição versionada e os valores efetivamente publicados ou aceitos |

Usar o padrão Express → controlador → caso de uso → repositório. Propor `GET/POST /venue/:venueId/rental-categories` e `PATCH /venue/:venueId/rental-categories/:categoryId` para o cadastro administrativo. A edição parcial e o arquivamento respeitam a versão esperada. Reaproveitar os casos de uso de taxas e mínimos por rotas autenticadas vinculadas à categoria. Limitar as rotas legadas de taxas e mínimos à configuração padrão. Usar `VIEW_VENUE_PRICES` na leitura administrativa e `EDIT_VENUE_PRICES` nas escritas, por meio do autorizador de preços.

O endpoint de apresentação do espaço pode retornar a lista pública limitada. A criação pública calcula no servidor nas rotas existentes. Se for necessária uma nova rota pública, registrá-la na allowlist e no mapa de API. O servidor resolve o tipo operacional pela configuração da categoria selecionada. Em requisições legadas sem categoria, mantém o tipo aceito pelo fluxo atual. O frontend usa IDs e mostra os nomes cadastrados.

A escrita de `rentalCategoriesPublicEnabled` verifica a permissão de edição de preços. Na criação pública com categoria explícita, o servidor valida também a exibição habilitada. Os links de propostas já emitidos seguem as regras de leitura e ajuste das respectivas revisões.

As rotas atuais aceitam `rentalCategoryId` opcional. Em cotação ou criação, uma seleção explícita tem precedência. Quando o campo faltar, usar o vínculo ativo com o preço atual se o tipo da proposta e o formato do período forem compatíveis. Se faltar vínculo ou houver outro tipo, manter o caminho legado com o preço atual e sem categoria. Assim, o `POST /proposal/createPerDay` com tipo `OVERNIGHT` usado pelo site da Guaecá pode registrar **Estadia** sem alteração no payload. Na edição, a omissão preserva a categoria gravada ou a ausência dela. Erros esperados incluem `403` para falta de permissão, `404` para categoria fora do espaço, `400` para parâmetros ou regras inválidas e `409` para conflito de versão, agenda ou publicação. Preço manual, desconto e cortesia continuam respeitando as permissões dos fluxos existentes.

## Motor de cotação e versões

1. Resolver período civil, tipo operacional, categoria e permissões no backend. Validar dias e duração antes de calcular. Considere o fim exclusivo ao validar os dias realmente ocupados.
2. O preço atual, inclusive quando vinculado a uma categoria, usa o cálculo legado correspondente ao fluxo, com piso, sazonalidade, meta, diárias e pernoite. O cálculo de adicionais e descontos de uma categoria com preço próprio soma os percentuais ativos de suas regras. Se a combinação produzir uma tarifa negativa, rejeitar a cotação e identificar a configuração que precisa de revisão.
3. Em categoria nova, calcular a base pela unidade. Por hora, calcular `arredondar(tarifaBaseEmCentavos × (1 + ajustePercentual/100) × minutos / 60)` no subtotal, com meio centavo arredondado para cima. Por pessoa, considerar o número cobrável e as regras de meias e isenções autorizadas. Por diária, usar uma unidade na locação de um dia e a contagem de noites do fluxo de estadia quando aplicável. A locação por hora é uma linha única de horas cobradas, com serviços calculados à parte.
4. Aplicar o piso da categoria com preço próprio sobre a locação calculada antes de somar serviços. Usar o maior piso aplicável quando houver sobreposição de períodos, ou o piso padrão na ausência de faixa. Preservar as regras específicas de total negociado, desconto geral e permuta dos caminhos em que já funcionam. O preço atual do espaço mantém a precedência legada.
5. Persistir ID, nome, unidade, tarifa base, quantidade, ajustes aplicados, piso, subtotal e versão da política de preço. Guardar a quantidade inteira em minutos para hora. Manter `basePrice` e `totalAmount` atuais alimentados pela mesma cotação para agenda, pagamentos e relatórios. Converter na fronteira dos valores legados do Prisma.
6. Prévia, criação, edição e publicação usam o mesmo resolvedor. Quando uma publicação depender de prévia revisada, alteração de preço ou regra invalida a chave e pede nova revisão. A proposta comum lê a cópia gravada em `Proposal`. Opções publicadas e aceites leem a cópia da respectiva revisão. Recalcular data ou duração no link exige ação explícita, prévia da diferença e confirmação da nova composição. A categoria fica fixa e a operação segue as restrições de proposta aberta e sem pagamento, incluindo `amountPaid > 0` como bloqueio. Categoria arquivada mantém a leitura do link e bloqueia cotação nova.
7. Manter `EventCategory` nos relatórios existentes. As sugestões de tarifa por dia continuam sobre o preço atual do espaço, com propostas operacionais do tipo `EVENT` sem categoria ou vinculadas a esse preço. Contratos PF/PJ e o link exibem a unidade da locação categorizada. Emitir o detalhamento por hora a partir da quantidade e tarifa da revisão. A disponibilidade na confirmação vem da agenda, mesmo quando a cotação já foi publicada.

Exemplos de cálculo. Terça de 9h a 13h30 a R$ 350 por hora = R$ 1.575. A mesma duração na sexta com adicional de 15% = R$ 1.811,25. Se um piso de R$ 2.000 se aplicar na terça, a locação vai a R$ 2.000 e R$ 500 de serviços elevam o subtotal a R$ 2.500.

## Agenda e consistência do fechamento

- Em criação e edição, corrigir a passagem invertida de início e fim para `checkAvailability`. Usar sobreposição `existente.inicio < solicitado.fim && existente.fim > solicitado.inicio`. Ao editar, excluir apenas a reserva que está sendo atualizada. Reservas de qualquer categoria competem pelo mesmo `venueId`, junto dos bloqueios já considerados.
- Revalidar a disponibilidade e a revisão comercial no fechamento. Usar transação curta para verificar intervalo, gravar agenda e aprovação, serializando as gravações do mesmo espaço. Validar o bloqueio da linha do espaço na branch de teste do PlanetScale. Se o provedor não garantir a serialização prevista, escolher e provar um controle de concorrência equivalente antes da liberação.
- Manter e-mail e sincronização externa fora da transação. Uma falha no envio pós-gravação não permite gravar uma segunda reserva sobre o mesmo período. O aceite das opções continua pelo fluxo existente e a aprovação comercial continua associada ao agendamento.

## Frontend de orçamento e contrato

- `VenueBudgets` e `ProposalForm` recebem a categoria selecionada antes de escolher os campos. O seletor mostra os nomes informados pelo espaço. O formato de agenda define o formulário de sessão ou estadia. Para categorias por hora, usar início e fim, duração calculada, equipe e serviços. A equipe é informação de capacidade e de serviços, independentemente da cobrança de locação.
- `ProposalEdit`, `ProposalOptionEditor` e a prévia pública usam a categoria e o detalhamento retornados, com o cache de cotação chaveado pela categoria. Mudanças de categoria em rascunho revisam meias, isenções, horas, preço manual e serviços vinculados antes de gravar. `ProposalView` e os geradores de contrato PF/PJ mostram a unidade publicada. Para documentos antigos e modelos de contrato legados, preservar o comportamento histórico.
- Usar o padrão de estado já adotado em cada tela. O preço exibido na prévia é o retornado pelo servidor. Serviços fixos, por pessoa ou por hora continuam sendo linhas do catálogo do espaço.

## Rollout, observabilidade e rollback

- Aplicar schema aditivo numa branch de teste, conferir o contrato com os consumidores legados e publicar backend retrocompatível antes do frontend. Validar os dois vínculos iniciais com dados de teste e confirmar que o catálogo dos demais espaços começa vazio. Ativar criação e oferta pública primeiro em um espaço de teste. A ativação por espaço deve manter a leitura das novas propostas quando a criação estiver desativada.
- Observar erros de cotação por motivo, divergência entre prévia e gravação, falhas de vínculo com o preço atual e conflitos de agenda. Reusar logs estruturados com identificadores técnicos e códigos de erro. Excluir dados de clientes, valores de credenciais e detalhes sensíveis dos logs.
- Se houver regressão, desabilitar criação de categorias novas e oferta pública adicional para o espaço. Manter a versão do backend capaz de ler categorias e revisões novas, e permitir o acesso aos orçamentos já emitidos. A reversão é operacional e aditiva, sem remoção de tabelas ou regravação do histórico.
- Homologar comparação de totais legados, 4h30, escolha de opções, PDF, alterações concorrentes e o formulário de diária do Guaecá. Alterações de schema em produção seguem [PlanetScale](../../project/planetscale.md).

## Referências para implementação

- [Schema Prisma](../../../../../art56_server_v3/prisma/schema.prisma) · [Cálculo de preços](../../../../../art56_server_v3/src/functions/proposal-amounts.ts) · [Opções publicadas](../../../../../art56_server_v3/src/use-cases/proposal/proposal-options.ts)
- [Metas e Preços](../../../../../eventhub-vista-dashboard/src/pages/VenueGoals.tsx) · [Formulário público](../../../../../eventhub-vista-dashboard/src/pages/ProposalForm.tsx) · [Formulário do Guaecá](../../../../../guaeca-house-escapade/src/components/sections/BookingSection.tsx)
- [Persistência e migrações](../../topics/data-and-migrations.md) · [Arquitetura da API](../../topics/backend-api.md) · [Arquitetura do frontend](../../topics/frontend-application.md)

A mudança cruza API e interface dentro dos módulos existentes. Persiste categorias e versões com schema aditivo, usa tokens e estados existentes na UI, registra resultados da cotação e do fechamento em produção, verifica escopo e permissões nos endpoints e trata concorrência na gravação da agenda e das revisões. A decisão de versionamento se apoia no [ADR de orçamento](../../project/adrs/0003-versoes-e-escolha-no-orcamento.md).
