# API Endpoints — EventHub

Catalogo da superficie HTTP do `backend` (`art56_server_v3/src/router/`), observado em 2026-11-10. Estado atual, nao alvo. Contratos de payload detalhados: `docs/referencias/API_CONTRACTS.md`.

## Tarefas do espaço

Implementação local de 08/12/2026. Todas as rotas em `/venues/:venueId/tasks` exigem autenticação e permissão no espaço. O servidor determina o autor pela sessão.

| Método e sufixo | Contrato |
|---|---|
| GET / | Tarefas, vínculos autorizados, membros, eventos permitidos e data civil de São Paulo. O painel filtra e pagina localmente |
| GET /summary | Contagem de abertas, atrasadas e até cinco próximos prazos para o painel |
| GET /eligible-expenses | Busca por q e page a partir de zero. Até 21 itens para páginas de 20 |
| GET /:id | Histórico e metadados dos anexos autorizados |
| GET /:id/files/:file | Download autenticado |
| POST / | operation (UUID) e fields com título obrigatório |
| POST /:id/actions | operation, version e action. Edição, transições, conclusão, revisão, vínculo, desvínculo e remoção de anexo. Retorna id |
| POST /:id/files | Multipart com file e command JSON. Até 3 MB por arquivo |

Conclusão aceita answer NONE, LINKED ou REVIEW. expenseIds aponta para lançamentos existentes. expenses cria registros Expense pontuais com cents e paymentDate civil. Operação e histórico são transacionais. A listagem atual de Despesas inclui linkedToTask e, mediante permissão, task. Edição e exclusão verificam acesso pelo espaço do lançamento.

## Ajustes de orçamento e opções

Mudança local de 2026-12-04, pendente de homologação. A prévia `POST /proposal/quote` e os fluxos por pessoa autenticados para ajustes recebem `exemptGuestCount`, `halfGuestCount`, `extraHourCourtesyQuantity`, `extraHourPriceCents` e `negotiatedServicePrices`. `halfGuestCount` é a quantidade que paga metade do unitário da locação. `payingGuestCount` na resposta continua `convidados − isentos` e, quando a meia ou a isenção vem no corpo, a resposta também inclui `halfGuestCount`. O preço negociado em centavos pode ser limpo com `null` na hora extra. O recálculo público reaplica os ajustes elegíveis já gravados e ignora `halfGuestCount` do corpo. A resposta de `POST /proposal/quote` inclui `serviceLines: { serviceId, name, amount }[]`, com o valor líquido de cada serviço; sem serviço, o array vem vazio.

| Rota | Acesso | Contrato |
|---|---|---|
| `GET /proposal/options/:proposalId` | auth e permissão de edição no espaço | Retorna rascunho, revisão e estado da publicação. |
| `PATCH /proposal/options/:proposalId/general-details` | auth e permissão de edição no espaço | Atualiza os dados gerais de um orçamento com opções salvas. Aceita nome, empresa, e-mail, WhatsApp, descrição, conhecimento do espaço, categoria e origem. Retorna 204. |
| `PUT /proposal/options/:proposalId` | auth e permissão de edição no espaço | Com `review: false`, salva rascunho parcial sem cotar. Com `review: true`, retorna prévia, pendências por opção e `reviewKey` quando todas passam. A nova publicação exige `reviewKey` correspondente, grava snapshots e devolve a credencial. |
| `POST /proposal/options/:proposalId/confirmation-link` | auth e permissão de edição no espaço | Recebe `revision` publicada e `revoke`. Emite uma nova credencial ou revoga a anterior antes da escolha. |
| `GET /proposal/presentation/:proposalId/options` | PUB | Retorna a versão publicada, a escolha, o modo de confirmação e a composição usada no detalhe. Inclui percentual de desconto e, quando presentes no snapshot, ID, imagem e descrição de cada serviço. O seletor não exibe preços. A credencial segue no fragmento do link individual. |
| `POST /proposal/presentation/:proposalId/options/choose` | código da publicação | Recebe revisão, ID da opção e código. Conflito de versão retorna 409. |
| `POST /proposal/presentation/:proposalId/options/quote` | PUB | Projeta a composição de uma opção da publicação vigente e cota mudanças sem gravar. A confirmação recebe opcionalmente os parâmetros do ajuste e a chave da composição revisada. |
| `POST /proposal/presentation/:proposalId/options/poll` | PUB pelo link do orçamento | Cria, consulta resultados, encerra ou reabre a enquete. Recebe a revisão e, para encerrar ou reabrir, o ID da enquete. |
| `POST /proposal/option-polls/:pollId/read` | link da enquete | Consulta a cédula e o voto do navegador. Projeta totais somente quando a enquete foi criada com preços. |
| `POST /proposal/option-polls/:pollId/vote` | link da enquete | Registra ou troca o voto do navegador. Não altera a escolha comercial. |

## Totais do inventário anterior

| Metrica | Valor |
|---|---|
| routers | 34 |
| endpoints | 198 + `GET /` (197 alcancaveis; segundo `GET /person/list` nunca roda) |
| com `ensureAuthenticate` | 112 |
| com `ensurePermission` | 6 (Google Calendar) |
| publicos | 86 + `GET /` |
| com upload multer (`single("file")`, memoria) | 17, sendo 12 publicos; so `contact` e `service` limitam tamanho. `POST /venue/create` e `PUT /venue/update` aceitam `file` (logo) e `favicon` (icone da aba). `POST /venue-photo/upload` e multipart `files` (1 a 20, 5 MB), autenticado |
| routers 100% publicos | 13: text, email, token, person, clause, payment, contact, contract, question, document, schedule, seasonalFee, emailConfig |

Legenda: **PUB** = sem auth; `auth` = `ensureAuthenticate`; `auth+P` = auth + `ensurePermission(P)`; `up` = upload. Padroes Express do tipo `/list?:x?/:y?` sao chamados na pratica como `/list` com query string.

## Prefixos

| Prefixo | Arquivo | Auth no router inteiro |
|---|---|---|
| `/admin` | `admin.ts` | sim, com concessão global |
| `/auth` | `auth.ts` | nao |
| `/token` | `token.ts` | nao |
| `/user` | `user.ts` | sim |
| `/organization` | `organization.ts` | parcial |
| `/userOrganization` | `userOrganization.ts` | sim |
| `/userOrganizationPermission` | `useOrganizationPermission.ts` | sim |
| `/userVenuePermission` | `userVenuePermission.ts` | sim |
| `/owner` | `owner.ts` | sim |
| `/venue` | `venue.ts` | parcial |
| `/proposal` | `proposal.ts` | parcial |
| `/dateEvent` | `dateEvent.ts` | sim |
| `/payment` | `payment.ts` | nao |
| `/document` | `document.ts` | nao |
| `/person` | `person.ts` | nao |
| `/schedule` | `schedule.ts` | nao |
| `/contract` | `contract.ts` | nao |
| `/clause` | `clause.ts` | nao |
| `/attachment` | `attachment.ts` | sim |
| `/service` | `service.ts` | parcial |
| `/seasonalFee` | `seasonal-fee.ts` | nao |
| `/minimumPricePeriod` | `minimum-price-period.ts` | sim |
| `/goal` | `goal.ts` | sim |
| `/expense` | `expense.ts` | sim |
| `/venue-rule` | `venue-rule.ts` | sim, exceto `/public/:venueId` |
| `/venue-amenity` | `venue-amenity.ts` | sim |
| `/venue-photo` | `venue-photo.ts` | sim |
| `/contact` | `contact.ts` | nao |
| `/question` | `question.ts` | nao |
| `/text` | `text.ts` | nao |
| `/image` | `image.ts` | parcial: escritas do venue autenticadas; leituras e rotas de organizacao publicas |
| `/emailConfig` | `email-config.ts` | nao |
| `/email` | `email.ts` | nao |
| `/notification` | `notification.ts` | parcial |
| `/integrations/google-calendar` | `integrations-google-calendar.ts` | parcial |

## Identidade e acesso

| Metodo | Caminho | Auth | Handler |
|---|---|---|---|
| POST | `/auth/register` | PUB | registerUser |
| POST | `/auth/register/google` | PUB | registerGoogleUser (login e cadastro Google) |
| POST | `/auth/authenticate` | PUB | authenticateUser |
| GET | `/auth/refresh` | PUB | refreshToken (usado pelo Axios) |
| PUT | `/auth/reset-password` | PUB | resetPassword |
| POST | `/auth/forgot-password` | PUB | forgotPassword |
| PUT | `/auth/update-password` | auth | updateUserPassword |
| POST | `/token/refresh` | PUB | refreshToken (mesma factory, contrato alternativo) |
| PUT | `/user/update` | auth, up | updateUser |
| PUT | `/user/updatePassword` | auth | updateUserPassword |
| POST | `/user/createNewUser` | auth | createNewUser |
| GET | `/user/getById?:userId?` | auth | getByIdUser |
| GET | `/user/getByEmail?:email?` | auth | getByEmailUser |
| DELETE | `/user/delete/:userId` | auth | deleteUser |
| GET | `/user/list?:organizationId?/:email?` | auth | listUser |
| GET | `/userOrganization/list?:userId?/:username?` | auth | listUserOrganization |
| POST | `/userOrganization/create` | auth | createUserOrganization |
| PUT | `/userOrganization/update` | auth | updateUserOrganization |
| GET | `/userOrganization/byOrganizationlist/:organizationId?/:username?` | auth | listByOrganization |
| GET | `/userOrganization/getById/:organizationId?` | auth | getUserOrganizationById |
| DELETE | `/userOrganization/delete/:userOrganizationId?` | auth | deleteUserOrganization |
| GET | `/userOrganizationPermission/list?:id?` | auth | list |
| GET | `/userOrganizationPermission/byId?:organizationId?/:userId?` | auth | getById |
| POST | `/userOrganizationPermission/create` | auth | create |
| PUT | `/userOrganizationPermission/update` | auth | update |
| DELETE | `/userOrganizationPermission/delete/:id?` | auth | delete |
| GET | `/userVenuePermission/list?:id?` | auth | list |
| GET | `/userVenuePermission/get?:venueId?/:organizationId?/:userId?` | auth | get |
| POST | `/userVenuePermission/create` | auth | create |
| PUT | `/userVenuePermission/update` | auth | update |
| DELETE | `/userVenuePermission/delete/:id?` | auth | delete |

### Dashboard de Administrador Geral

Estas rotas foram adicionadas localmente em 2026-12-01 e ainda não entram nos totais do levantamento acima. Todas exigem JWT e concessão global ativa.

| Método | Caminho | Uso |
|---|---|---|
| GET | `/admin/access` | Verifica a capacidade de abrir o dashboard |
| GET | `/admin/venues` | Consulta espaços, com busca e paginação na query string |
| POST | `/admin/users/search` | Consulta usuários, com busca e paginação no corpo JSON |


## Organizacao, proprietarios e contratos

| Metodo | Caminho | Auth | Handler |
|---|---|---|---|
| POST | `/organization/create` | auth, up | createOrganization |
| GET | `/organization/list?:userId?:name` | auth | listOrganization |
| GET | `/organization/getHubData?:organizationId` | PUB | getHubData (site) |
| GET | `/organization/getById?:organizationId?:venueName` | auth | getOrganizationById |
| DELETE | `/organization/delete/:organizationId` | auth | deleteOrganization |
| GET | `/organization/getOrganizationWebData/:organizationId?` | PUB | getOrganizationWebData (site) |
| PUT | `/organization/update` | auth, up | updateOrganization |
| PUT | `/organization/update-venue-organization-images` | auth | updateVenueOrganizationImage |
| POST | `/owner/createOrganizationOwner` | auth + membro da org (`OwnerAuthorizer`) | createOrganizationOwner; `venueIds` so da org (403) |
| POST | `/owner/createVenueOwner` | auth + membro da org | createVenueOwner; `venueId` so da org (403) |
| GET | `/owner/listByOrganization/:organizationId?/:venueName?` | auth + membro da org | listOwner |
| GET | `/owner/listByVenue/:organizationId?/:venueId?/:venueName?` | auth + membro da org | listOwnerByVenue; espaco de outra org 403 |
| PUT | `/owner/update` | auth + membro da org do registro (senao 404) | updateOwner; edicao parcial, `venueIds` omitido preserva vinculos, `[]` remove; `data.organizationId` descartado |
| DELETE | `/owner/delete/:ownerId` | auth + membro da org do registro (senao 404) | deleteOwner |

Corpo de escrita de `/owner` (2026-11-11): alem dos campos de sempre, `personType` (`PF`/`PJ`, ausente = `PF` na criacao e o gravado na edicao), `companyName`, `cnpj` (14 posicoes, 12 letras ou digitos + 2 digitos, com ou sem pontuacao, gravado normalizado) e `companySize` (`MEI`/`ME`/`EPP`/`DEMAIS` ou `null`). Em PJ, `completeName`/`cpf`/`rg` sao do representante (titular no MEI). Duplicidade: PJ por CNPJ dentro da org, criacao e edicao (409 "Proprietario com este CNPJ ja registrado."); PF por `completeName` exato entre os PF da org, so na criacao. Membro = linha em `userOrganization`; negativa sai 403 "Você não tem acesso a esta organização." com `console.error` sem PII.
| POST | `/contract/create` | PUB | createContract |
| GET | `/contract/list/:venueId?/:venueId?/:name?` | PUB | listContract (param repetido) |
| DELETE | `/contract/delete/:contractId` | PUB | deleteContract |
| PUT | `/contract/update` | PUB | updateContract |
| GET | `/contract/getById/:contractId` | PUB | getContractById |
| POST | `/clause/create` | PUB | createClause |
| GET | `/clause/list?:organizationId?/:title?` | PUB | listClause |
| DELETE | `/clause/delete/:clauseId` | PUB | deleteClause |
| PUT | `/clause/update` | PUB | updateClause |
| POST | `/attachment/create` | auth | createAttachment |
| GET | `/attachment/list/:venueId?/:name?` | auth | listAttachment |
| DELETE | `/attachment/delete/:attachmentId` | auth | deleteAttachment |
| PUT | `/attachment/update` | auth | updateAttachment |

## Venue, precos e configuracao

| Metodo | Caminho | Auth | Handler |
|---|---|---|---|
| POST | `/venue/create` | auth, up | createVenue (concede todas as permissoes ao criador); multipart `file` (logo) e `favicon` (icone da aba) |
| GET | `/venue/list?:organizationId?/:name?` | auth | listVenue |
| GET | `/venue/permittedVenueList?:organizationId?/:name?/:userId?` | auth | listPermittedVenue |
| GET | `/venue/trafficCount?:venueId/:year?/:approved?` | auth | trafficCount (origem e categorias; cada categoria traz `count` e `amount`, soma de `totalAmount`) |
| GET | `/venue/analysisByMonth?:venueId/:year?/:approved?` | auth | analysisByMonth (`average=true` opcional) |
| GET | `/venue/analytics/:venueId` | auth | getVenueAnalytics (KPIs da visao geral) |
| GET | `/venue/analytics/:venueId/weekday-pricing` | auth + `VIEW_VENUE_INFO` e `VIEW_VENUE_PRICES` da casa | Card de Metas/Precos. Sem query, agrega todo o historico (`selectedPeriod: null`). `year` e `month` juntos preservam o recorte legado. A janela da sugestao e independente |
| GET | `/venue/:venueId/rental-categories` | auth + `VIEW_VENUE_PRICES` | Cadastro e regras por categoria, versão e vínculo com o preço atual |
| POST, PATCH | `/venue/:venueId/rental-categories[/:categoryId]` | auth + `EDIT_VENUE_PRICES` | Criação, cópia, edição e arquivamento com escopo do espaço |
| GET | `/venue/:venueId/rental-categories/choices` | auth + permissão de preço ou orçamento do espaço | Seleção de categoria no painel |
| GET | `/venue/:venueId/rental-categories/public` | PUB | Categorias ativas e campos do formulário quando habilitados |
| PUT | `/venue/:venueId/rental-categories/public` | auth + `EDIT_VENUE_PRICES` | Visibilidade das categorias no formulário público |
| GET | `/venue/reports/occupancy?venueId&year&month?` | auth + `VIEW_VENUE_ANALYSIS` (use case) | ocupacao da agenda: 84 celulas dia x faixa de 2 h, minutos por grupo |
| GET | `/venue/reports/lead-time?venueId&year&eventCategory?` | auth + `VIEW_VENUE_ANALYSIS` (use case) | antecedencia dos pedidos: mediana e faixas 0–7/8–30/31–90/90+ |
| GET | `/venue/reports/service-adherence?venueId&year&eventCategory?` | auth + `VIEW_VENUE_ANALYSIS` (use case) | aderencia dos servicos adicionais nas aprovadas |
| GET | `/venue/reports/event-profile?venueId&year` | auth + `VIEW_VENUE_ANALYSIS` (use case) | porte (faixas de convidados), categorias e uso da capacidade |
| GET | `/venue/reports/event-origin?venueId&year` | auth + `VIEW_VENUE_ANALYSIS` (use case) | cidade, estado e bairro dos eventos aprovados do ano (`type: "EventOriginReport"`); `month` e `eventCategory` nao filtram |
| GET | `/venue/reports/visits?venueId&year` | auth + `VIEW_VENUE_ANALYSIS` (use case) | estudo de visitas: taxa, volume, comparacao e mediana (`type: "VisitStudyReport"`); `month` e `eventCategory` nao filtram |
| GET | `/venue/:venueId/schedule/opportunities?date&mode&cursor` | auth + `VIEW_VENUE_CALENDAR`, `VIEW_VENUE_PROPOSALS` e `VIEW_PROPOSAL_INFO` no espaço | até cinco sugestões para a data civil `YYYY-MM-DD`, `mode=exact` por padrão, consulta opcional `nearby` e `nextCursor` assinado. `availability=unavailable` para data ocupada e `409 CURSOR_EXPIRED` para reiniciar a lista. |
| GET | `/venue/reports/ads?venueId&year` | auth + `VIEW_VENUE_ANALYSIS` (use case) | investimento em anuncios por canal: investido, orcamentos, eventos, receita, custos e retorno (`type: "AdsReport"`) |
| GET | `/venue/getById?:venueId?/:userId?` | PUB | getVenueById (formularios publicos); sem `userId` a chave e nome ou UUID; com `userId` so o id; `ownerVenue` so com `ownerId` e `venueId`, sem o objeto `owner` |
| GET | `/venue/getWebData/:venueId?` | PUB | getWebData (site) |
| GET | `/venue/presentation/:venueId` | PUB (+ user opcional) | getVenuePresentation (casa, fotos da proposta, caracteristicas, servicos sem preco, preco do modelo ativo, `links` visiveis com kind, label e href); a chave e nome ou UUID; `canReorder` e `catalog` so com `EDIT_VENUE_SITE`; colunas de rede podem continuar no JSON |
| GET | `/venue/domain/resolve?host=` | PUB | resolveVenueDomain (200 `{ venueId, name }` so com hostname `ACTIVE`; 404 sem outra casa) |
| GET | `/venue/domain/:venueId` | auth + membro | getVenueDomain (hostname, estado e desafio DNS; sem token) |
| PUT | `/venue/domain/:venueId` | auth + `EDIT_VENUE_INFO` | saveVenueDomain (`{ hostname }`; 400, 403 ou 409; grava `PENDING`) |
| POST | `/venue/domain/:venueId/verify` | auth + `EDIT_VENUE_INFO` | verifyVenueDomain (so `ACTIVE` com verificacao verdadeira) |
| DELETE | `/venue/domain/:venueId` | auth + `EDIT_VENUE_INFO` | deleteVenueDomain (tira o ativo, ou o pendente se nao houver ativo) |
| GET | `/venue/links/:venueId` | PUB (+ user opcional) | getVenueLinks (logo, slogan, cores e os links visiveis com destino); rede nao criada nao entra; cada item traz `subtitle` fixo do tipo; `canReorder` so com `EDIT_VENUE_SITE`; `usedKinds` so com `canReorder`, inclusive o link oculto; link oculto nao entra; coluna verde de site, Instagram, Facebook ou TikTok sem linha vira linha visivel (insert idempotente, sem escrever as quatro colunas) |
| PUT | `/venue/links/:venueId/order` | auth + `EDIT_VENUE_SITE` | orderVenueLinks (`{ kinds }` exatamente os botoes mostrados; oculto fica no intervalo) |
| PUT | `/venue/links/:venueId/hide` | auth + `EDIT_VENUE_SITE` | hideVenueLink (`{ kind }` so marca `visible` falso; a linha fica) |
| PUT | `/venue/links/:venueId/visible` | auth + `EDIT_VENUE_SITE` | setVenueLinkVisible (`{ kind, visible }` grava o valor pedido; o mesmo valor nao grava; nao escreve as quatro colunas) |
| PUT | `/venue/links/:venueId/create` | auth + `EDIT_VENUE_SITE` | createVenueLink (`{ kind, url?, visible? }`; rede colada grava o `visible` recebido, default visivel; so com URL verde; rede do sistema sem destino responde 400 e nao grava; tipo repetido, inclusive oculto, responde 400) |
| POST | `/venue/links/:venueId/view` | PUB | beacon de abertura (`text/plain` ou JSON `{ surface: LINKS\|FORM, visitorKey? }`); 204 aceito, 400 payload, 404 espaco, 429 por origem; FORM ignora a chave; so o hash SHA-256 fica no banco |
| GET | `/venue/links/:venueId/go/:kind` | PUB | conta o clique do card visivel e responde 302 `Cache-Control: no-store` para o mesmo href da lista; 404 se o destino nao esta publicado; se so a gravacao falha, redireciona mesmo assim |
| GET | `/venue/links/:venueId/stats?month=YYYY-MM` | auth + `VIEW_VENUE_SITES` | mes em `America/Sao_Paulo`; `linksOpens`, `linksPeople`, `clicksByKind`, `formOpens`, `proposalsCreated`, `formRate` (razao ou null) e `dataSince` na janela parcial; sem cache compartilhado |
| PUT | `/venue/presentation/:venueId/image-order` | auth | reorderVenueImages |
| PUT | `/venue/presentation/:venueId/image-choice` | auth | chooseVenueImage |
| PUT | `/venue/update` | auth, up | updateVenue (logo em `file`, icone da aba em `favicon`, cores, tour, slogan); ignora `url`, `instagramUrl`, `facebookUrl` e `tiktokUrl`; WhatsApp e tour com valor criam a linha desligada, e vazios apagam a linha |
| PUT | `/venue/update/payment-info` | auth | updateVenuePaymentInfo (modelo e precos) |
| PUT | `/venue/update/info` | auth | updateVenueInfo; ignora `url`, `instagramUrl`, `facebookUrl` e `tiktokUrl` |
| DELETE | `/venue/delete/:venueId` | auth | deleteVenue |
| POST | `/service/create` | auth, up (limite) | createService (authorizer) |
| GET | `/service/list/:venueId?/:name?` | PUB | listService. Sem `VIEW_VENUE_SERVICES` no espaço, o item segue sem `contractedCount`. Com a permissão, cada serviço traz `contractedCount`: propostas aprovadas distintas daquele espaço que incluem o serviço, ou 0 |
| DELETE | `/service/delete/:serviceId` | auth | Arquiva o serviço e preserva linhas do orçamento |
| PUT | `/service/update` | auth, up (limite) | updateService |
| POST | `/service/artwork/:venueId` | auth, up (4 MB) | Envia imagem ou PDF com permissão de edição de serviços ou de um orçamento do espaço |
| GET | `/service/artwork/:venueId/:id` | PUB com escopo | Entrega arte pública do catálogo ou da composição publicada via query `proposal` |
| GET | `/service/artwork/:venueId/:id/preview` | auth | Prévia de arte do mesmo espaço para editor do catálogo ou do orçamento |
| POST | `/proposal/service-revisions/:proposalId` | auth | Publica uma revisão de serviços de orçamento aprovado com permissão de edição |
| GET | `/proposal/presentation/:proposalId/service-revisions/:revisionId` | PUB com escopo | Compara revisão e versão anterior do orçamento |
| POST | `/proposal/presentation/:proposalId/service-revisions/:revisionId/accept` | PUB com escopo | Aceita a revisão vigente e atualiza serviços e totais sem alterar pagamentos ou documentos |
| POST | `/seasonalFee/create` | PUB | createSeasonalFee |
| GET | `/seasonalFee/list/:venueId?/:title?` | PUB | listSeasonalFee |
| DELETE | `/seasonalFee/delete/:seasonalFeeId` | PUB | deleteSeasonalFee |
| PUT | `/seasonalFee/update` | PUB | updateSeasonalFee |
| POST | `/minimumPricePeriod/create` | auth | create (authorizer de precos) |
| GET | `/minimumPricePeriod/list/:venueId` | auth | list |
| PUT | `/minimumPricePeriod/update` | auth | update |
| DELETE | `/minimumPricePeriod/delete/:id` | auth | delete |
| POST | `/goal/create` | auth | createGoal |
| GET | `/goal/list/:venueId?/:minValue?` | auth | listGoal |
| DELETE | `/goal/delete/:goalId` | auth | deleteGoal |
| PUT | `/goal/update` | auth | updateGoal |
| POST | `/expense/create` | auth | createExpense; `trafficSource?` (INSTAGRAM, FACEBOOK, TIKTOK, GOOGLE, OTHER ou `null`) obrigatorio em `ADVERTISING` (400 "Informe o canal da despesa de Publicidade."), `null` nas demais; create e update devolvem e a listagem traz `trafficSource` |
| GET | `/expense/list/:venueId?/:name?` | auth | listExpense |
| DELETE | `/expense/delete/:expenseId` | auth | deleteExpense |
| PUT | `/expense/update` | auth | updateExpense |
| GET | `/expense/analysis?:venueId?/:year?` | auth | analysisExpense |
| GET | `/venue-rule/public/:venueId` | PUB | listPublicVenueRule; `:venueId` aceita o nome unico ou o id; a resposta continua so `id`, `title`, `text` e `position` |
| POST | `/venue-rule/create` | auth | createVenueRule |
| GET | `/venue-rule/list/:venueId` | auth | listVenueRule |
| PUT | `/venue-rule/update` | auth | updateVenueRule |
| DELETE | `/venue-rule/delete/:ruleId` | auth | deleteVenueRule |
| POST | `/venue-amenity/create` | auth, multipart `payload` + `files` (ate 3, na ordem) | createVenueAmenity |
| GET | `/venue-amenity/list/:venueId` | auth; cada item com `images` ordenadas | listVenueAmenity |
| PUT | `/venue-amenity/update` | auth, multipart `payload` (`images?`: lista final `{ id }` / `{ newIndex }`) + `files` | updateVenueAmenity |
| DELETE | `/venue-amenity/delete/:amenityId` | auth | deleteVenueAmenity |
| GET | `/venue-photo/list?venueId=` | auth, `VIEW_VENUE_PHOTOS` | listVenuePhoto (`createdAt` desc) |
| POST | `/venue-photo/upload` | auth, `EDIT_VENUE_PHOTOS`, multipart `files` (1 a 20) + `venueId` | uploadVenuePhoto (WebP, key `venues/{venueId}/photos/{uuid}.webp`) |
| PUT | `/venue-photo/:id` | auth, `EDIT_VENUE_PHOTOS`, corpo `{ description }` | updateVenuePhotoDescription |
| GET | `/venue-photo/:id/usages` | auth, `VIEW_VENUE_PHOTOS` | listVenuePhotoUsages |
| DELETE | `/venue-photo/:id` | auth, `EDIT_VENUE_PHOTOS`; 409 com a lista de usos se ainda referenciada | deleteVenuePhoto |
| POST | `/contact/create` | PUB, up (limite) | createContact (tambem formularios de parceiro e equipe) |
| GET | `/contact/list/:venueId?/:name?/:type?` | PUB | listContact (paginado, `summary`) |
| DELETE | `/contact/delete/:contactId` | PUB | deleteContact |
| PUT | `/contact/update` | PUB, up (limite) | updateContact |
| POST | `/emailConfig/create` | PUB, up | createEmailConfig |
| GET | `/emailConfig/list/:venueId` | PUB | listEmailConfig |
| GET | `/emailConfig/getByType/:venueId?/:type?` | PUB | getEmailConfigByType |
| DELETE | `/emailConfig/delete/:id` | PUB | deleteEmailConfig |
| PUT | `/emailConfig/update` | PUB, up | updateEmailConfig |

## Proposta e operacao do evento

`createPerPerson`, `createPerDay`, `quote`, `updatePerPerson` e `updatePerDay` aceitam `rentalCategoryId` opcional. Propostas por categoria armazenam `rentalPricing`. A revisão no link recebe `preview: true` para gerar a cotação com `reviewKey` e exige a chave na confirmação.

| Metodo | Caminho | Auth | Handler |
|---|---|---|---|
| POST | `/proposal/createPerPerson` | PUB | createProposalPerPerson (formulario publico e painel) |
| POST | `/proposal/createPerDay` | PUB | createProposalPerDay |
| POST | `/proposal/quote` | auth (authorizer no use case) | quoteProposal (nao grava) |
| GET | `/proposal/byId/:proposalId` | PUB | getProposalById (proposta completa, com PII) |
| GET | `/proposal/presentation/:proposalId` | PUB (+ user opcional) | getProposalPresentation (inclui o slogan do espaco; nao devolve dono, contrato nem pagamento) |
| PUT | `/proposal/presentation/:proposalId/image-order` | auth | reorderProposalImages |
| PUT | `/proposal/presentation/:proposalId/image-choice` | auth | chooseProposalImage |
| PUT | `/proposal/presentation/:proposalId/recalculate` | PUB intencional | recalculatePublicProposal |
| GET | `/proposal/presentation/:proposalId/services` | PUB intencional | listPublicProposalServices |
| PUT | `/proposal/presentation/:proposalId/services` | PUB intencional | updatePublicProposalServices |
| GET | `/proposal/indications/:proposalId` | PUB intencional | listProposalIndications |
| PUT | `/proposal/indications/:proposalId` | auth (SEND_PROPOSAL_INFO no use case) | replaceProposalIndications |
| PUT | `/proposal/updatePerPerson` | auth | updateProposalPerPerson |
| PUT | `/proposal/updatePerDay` | auth | updateProposalPerDay |
| PUT | `/proposal/updatePersonalInfo` | PUB | updateProposalPersonalInfo (contrato PF/PJ) |
| GET | `/proposal/list?:venueId?/:name?/:month?/:year?/:approved?` | auth | listProposal (paginado 10, `summary=true`; `whatsapp` opcional; cada linha traz `createdAt`; `createdWithinDays` 7, 15, 30 ou 60 corta a idade na lista e nos KPIs; `maxAmount` corta a lista, o total e a conversao e nao entra no Valor no mes) |
| DELETE | `/proposal/delete/:proposalId` | auth | deleteProposal |
| POST | `/dateEvent/createSameDay` | auth | createDate (aprova proposta; sync Google) |
| POST | `/dateEvent/createOvernigth` | auth | createOvernightDate (grafia do backend) |
| POST | `/dateEvent/updateSameDay` | auth | updateSameDayDateEvent |
| POST | `/dateEvent/updateOverNight` | auth | updateOvernightDateEvent |
| GET | `/dateEvent/list/:venueId?/:proposalId?` | auth. `includeDetails=true` exige `venueId` e `VIEW_VENUE_CALENDAR` no espaço. | A Agenda pede detalhes da proposta com `includeDetails=true`. Campos pessoais, contato para WhatsApp e disponibilidade do reagendamento seguem as permissões de proposta do espaço. |
| DELETE | `/dateEvent/delete/:dateEventId` | auth | deleteDateEvent (desaprova proposta) |
| POST | `/payment/create` | PUB, up | createPayment (atualiza `amountPaid`) |
| GET | `/payment/list?:venueId?/:proposalId?` | PUB | listPayment |
| DELETE | `/payment/delete/:paymentId` | PUB | deletePayment |
| PUT | `/payment/update` | PUB, up | updatePayment |
| POST | `/document/create` | PUB, up | createDocument |
| GET | `/document/list?:proposalId?/:title?` | PUB | listDocument |
| DELETE | `/document/delete/:documentId` | PUB | deleteDocument (apaga no S3) |
| PUT | `/document/update` | PUB, up | updateDocument |
| POST | `/person/create` | PUB | createPerson (envia confirmacao por e-mail) |
| POST | `/person/createMany` | PUB | createManyPerson |
| GET | `/person/list?:proposalId?/:type?/:name?` | PUB | listPerson |
| GET | `/person/list?...` (duplicado) | PUB | listWebPerson, inalcancavel |
| DELETE | `/person/delete/:personId` | PUB | deletePerson |
| PUT | `/person/update` | PUB | updatePerson |
| PUT | `/person/getById/:personId` | PUB | getByIdPerson (leitura como PUT) |
| POST | `/schedule/create` | PUB | createSchedule |
| GET | `/schedule/list?:proposalId?/:name?` | PUB | listSchedule |
| DELETE | `/schedule/delete/:scheduleId` | PUB | deleteSchedule |
| PUT | `/schedule/update` | PUB | updateSchedule |
| GET | `/schedule/getById/:scheduleId` | PUB | getByIdSchedule |
| GET | `/notification/list/:venueId` | PUB | listNotification (paginado, `summary`; item `PROPOSAL` pode trazer `dateAvailability`: `available` ou `occupied`) |
| PATCH | `/notification/read-by-proposal/:proposalId` | auth | readNotificationsByProposal |
| PATCH | `/notification/read-all/:venueId` | auth | readAllNotifications |
| POST | `/email/proposal` | PUB | sendProposalEmail |
| POST | `/email/contract` | PUB | sendContractEmail (PDF base64 do cliente) |

### Cortesia em servicos

- corpos com `serviceCourtesy?: { serviceId: string; quantity: int 0..100000 }[]` (ate 100 itens, sem `serviceId` repetido): `POST /proposal/createPerPerson`, `POST /proposal/createPerDay`, `PUT /proposal/updatePerPerson` (`data`), `PUT /proposal/updatePerDay` (`data`) e `POST /proposal/quote`;
- cortesia maior que zero exige token e `VIEW_VENUE_PROPOSALS` ou `EDIT_VENUE_INFO` no Venue: sem token 401, sem permissao 403 ("Você não tem permissão para dar cortesia neste espaço."); na edicao vale o Venue gravado da proposta;
- cortesia acima da quantidade do servico responde 400 ("Informe uma cortesia inteira, de 0 até a quantidade do serviço.");
- rotas publicas nunca leem cortesia do corpo: `GET` e `PUT /proposal/presentation/:proposalId/services` devolvem `courtesyQuantity` e `courtesyAmount` por servico (0 quando nao marcado), nunca `unitPrice`; o `PUT` mantem a cortesia gravada e a reduz ate as horas novas.

### Desconto em %

- corpos com `discountPercent?: number` (0..100, ate 2 casas; omitido vale 0): `POST /proposal/createPerPerson` e `PUT /proposal/updatePerPerson` (`data`, inclusive edição de pernoite por intervalo); `/proposal/updatePerDay`, `/quote` e rotas públicas não têm o campo;
- % maior que zero exige token e `VIEW_VENUE_PROPOSALS` ou `EDIT_VENUE_INFO` no Venue: sem token 401, sem permissao 403 ("Você não tem permissão para dar desconto neste espaço."); fora do limite 400 ("Informe um desconto de 0 a 100%, com até duas casas decimais."); espaco sem preco de catalogo 400; na edicao vale o Venue gravado;
- a proposta devolvida ganha `discountPercent` e `discountAmount`; `totalAmount` e o liquido;
- `PUT /proposal/presentation/:proposalId/recalculate` recebe `date`, `guestNumber`, `startHour` e `endHour` (`HH:mm` em 00 ou 30). Nao aceita `hours`.
- `PUT /proposal/presentation/:proposalId/services` e `PUT /proposal/presentation/:proposalId/recalculate` ignoram `discountPercent` no corpo e devolvem `discountPercent` e `discountAmount` em `data` (0 quando o cliente mudou algo).

### Intervalo na edição de pernoite

- `POST /proposal/quote` recebe o período no corpo e `PUT /proposal/updatePerPerson` recebe o período em `data`. Ambos aceitam `date` no fluxo de uma data ou `startDay` e `endDay` em `YYYY-MM-DD` no fluxo de pernoite. Os dois formatos recebem `startHour` e `endHour`. O intervalo explícito exige horas em `HH:mm`, datas válidas e checkout posterior ao check-in.
- O update do intervalo exige `EDIT_VENUE_PROPOSALS` no espaço vinculado à proposta e rejeita um `venueId` divergente do espaço gravado. Para a prévia por intervalo também é aceita a permissão de edição, além das permissões atuais de cotação.
- Prévia e update usam as mesmas datas wall-clock para a duração e as noites e preservam as regras de desconto e total manual da edição. A atualização grava `startDate` e `endDate` e protege pernoites existentes de perder o checkout por uma chamada legada de data única.

## Site e conteudo

| Metodo | Caminho | Auth | Handler |
|---|---|---|---|
| POST | `/text/create` | PUB | createText |
| POST | `/text/create-text-organization` | PUB | createTextOrganization |
| GET | `/text/list/:venueId?/:area?` | PUB | listText |
| GET | `/text/list-text-organization/:organizationId?/:area?` | PUB | listTextOrganization |
| DELETE | `/text/delete/:textId` | PUB | deleteText |
| PUT | `/text/update` | PUB | updateText |
| PUT | `/text/update-text-organization` | PUB | updateTextOrganization |
| POST | `/image/upload` | auth, up | createImage (sharp); `photoId` copia a URL e nao sobe arquivo |
| POST | `/image/upload/image-organization` | PUB, up | createImageOrganization |
| GET | `/image/list?:venueId?/:description?` | PUB | listImage |
| GET | `/image/organization/list?:organizationId?/:description?` | PUB | listImageOrganization |
| DELETE | `/image/delete/:imageId` | auth | deleteImage (apaga no S3) |
| GET | `/image/getByTag?:venueId?/:tag?/:responsiveMode?` | PUB | getByTagImage |
| GET | `/image/getByTag/image-organization?...` | PUB | getByTagImageOrganization |
| PUT | `/image/update` | auth, up | updateImage; `photoId` copia a URL |
| PUT | `/image/organization/update` | PUB, up | updateImageOrganization |
| POST | `/question/create` | PUB | createQuestion |
| GET | `/question/list/:venueId?/:question?` | PUB | listQuestion |
| DELETE | `/question/delete/:questionId` | PUB | deleteQuestion |
| PUT | `/question/update` | PUB | updateQuestion |

## Google Calendar

| Metodo | Caminho | Auth | Handler |
|---|---|---|---|
| GET | `/integrations/google-calendar/auto-status` | auth+VIEW_VENUE_CALENDAR | status da integracao |
| GET | `/integrations/google-calendar/connect` | auth+VIEW_VENUE_CALENDAR | assina `state` JWT (10 min) e redireciona |
| GET | `/integrations/google-calendar/connect-url` | auth+VIEW_VENUE_CALENDAR | devolve `{ redirectUrl }` |
| GET | `/integrations/google-calendar/callback` | PUB (protegido pelo `state`) | troca code, cifra tokens, redireciona para `FRONTEND_URL` |
| GET | `/integrations/google-calendar/calendars` | auth+VIEW_VENUE_CALENDAR | lista calendarios |
| POST | `/integrations/google-calendar/select-calendar` | auth+EDIT_VENUE_CALENDAR | grava calendario escolhido |
| POST | `/integrations/google-calendar/disconnect` | auth+EDIT_VENUE_CALENDAR | remove integracao |

## Endpoints publicos sensiveis (estado atual, nao regra de produto)

- financeiro: todo `/payment`, todo `/seasonalFee`;
- documentos e contratos: todo `/document`, `/contract`, `/clause`;
- PII: todo `/person`, `/contact`, `GET /proposal/byId/:id`, `PUT /proposal/updatePersonalInfo`, `GET /notification/list/:venueId`;
- abuso de e-mail: `/email/*` e todo `/emailConfig` (com upload);
- arquivos S3 sem limite: `/image/*` upload/update/delete;
- conteudo: `/text`, `/question`, `/schedule` inteiros;
- auth sem rate limit: register, authenticate, forgot/reset, refresh.

`GET /venue/domain/resolve` e publico de proposito e so devolve a casa do hostname `ACTIVE`. Os publicos intencionais de proposta (`presentation/*`, `indications` GET, criacao) dependem de o `proposalId` (UUID) ser dificil de adivinhar. `GET /venue/presentation/:venueId` e `GET /venue/getById` sem `userId` tambem aceitam o nome unico do espaco; com `userId`, `getById` continua so pelo id. Qualquer mudanca nesta lista usa a lib `security` e testes 401/403/ownership.

## Agenda financeira · fases 1, 2 e 3

Rotas autenticadas em `/finance/v1`. A fase 2 acrescenta série, parcela, fornecedor e comprovante. A fase 3 acrescenta centro, rateio, plano de custo, entrega, recebimento, previsão, cancelamento e a explicação da proposta. A fase 4 acrescenta participação, vínculo, lançamento, crédito externo, ressarcimento e extrato preliminar. A fase 6 acrescenta prévia, selo, reabertura, aprovação, repasse e o extrato do titular. A fase 7 acrescenta meta mensal, leitura de indicadores e arquivo privado. Nenhuma delas é pública. O schema das fases 1 e 2 está na `main` pelo deploy request 64. As tabelas da fase 3 em diante, inclusive `fin_approval`, `fin_closing`, `fin_statement`, `fin_budget` e `fin_export`, ainda não foram aplicadas.

| Rota | Acesso | Contrato |
|---|---|---|
| `POST /finance/v1/venues/:venueId/series` | auth e edição financeira | Cria a série com âncora, frequência e modelo. |
| `POST /finance/v1/venues/:venueId/series/:id/generate` | auth e edição financeira | Materializa a janela, no máximo 90 dias a partir de hoje, sem repor o passado. |
| `POST /finance/v1/venues/:venueId/series/:id/change` | auth e edição financeira | Uma ocorrência ou as futuras: pausa, retomada, fim, reajuste ou prévia. |
| `POST /finance/v1/venues/:venueId/bills/:id/installments` | auth e edição financeira | Parcelas cuja soma fecha o principal. |
| `POST /finance/v1/venues/:venueId/suppliers` | auth e edição financeira | Fornecedor da organização. |
| `GET /finance/v1/venues/:venueId/suppliers/:id/history` | auth e leitura financeira | Histórico só do espaço da rota. |
| `POST /finance/v1/venues/:venueId/evidence` | auth e edição financeira | Reserva o anexo em quarentena. |
| `POST /finance/v1/venues/:venueId/evidence/:id/confirm` | auth e edição financeira | Confere o hash e enfileira a inspeção. |
| `POST /finance/v1/venues/:venueId/evidence/:id/inspect` | auth e edição financeira | Aceita ou rejeita pela assinatura do arquivo. |
| `POST /finance/v1/venues/:venueId/evidence/:id/download` | auth e leitura financeira | Emite link curto só se o anexo estiver limpo e não revogado. |
| `POST /finance/v1/venues/:venueId/evidence/:id/revoke` | auth e edição financeira | Impede um novo link. |
| `POST /finance/v1/venues/:venueId/centers` | auth e edição financeira | Centro do espaço. O nome não se repete entre os ativos. |
| `POST /finance/v1/venues/:venueId/bills/:id/allocate` | auth e edição financeira | Rateia a compra. `MANUAL` exige soma exata. `EQUAL`, `RATE`, `REVENUE` e `COUNT` repartem centavos com desempate estável. Base zero pede manual. |
| `POST /finance/v1/venues/:venueId/events/:id/plans` | auth e edição financeira | Plano de custo da proposta. O realizado soma, uma vez, a revisão vigente das compras reconhecidas. |
| `POST /finance/v1/venues/:venueId/events/:id/recognize` | auth e edição financeira | Entrega versionada. A revisão precisa ser a anterior mais um. A primeira fica como contratado. |
| `POST /finance/v1/venues/:venueId/events/:id/receipts` | auth e pagamento financeiro | Espelha o pagamento uma vez por origem e tipo (`RECEIPT` ou `REFUND`). Corpo diferente na mesma origem é conflito. A devolução não passa do líquido. |
| `POST /finance/v1/venues/:venueId/events/:id/forecast` | auth e edição financeira | Vencimentos cuja soma fecha o saldo a receber. A revisão anterior permanece como marco. |
| `POST /finance/v1/venues/:venueId/events/:id/cancel` | auth e edição financeira | Acrescenta revisão cancelada. O reconhecido vira a multa, ou zero. O contratado original permanece. |
| `GET /finance/v1/venues/:venueId/events/:id/explain` | auth e `FIN_READ` ou `VIEW_VENUE_EXPENSES` | Visão calculada no servidor. Sem `FIN_READ`, recebido, saldo, margem e vencimentos ficam vazios e o id do pagamento não aparece. |
| `POST /finance/v1/venues/:venueId/owners/:id/participations` | auth e configuração financeira | Versiona a vigência do titular. Fechar o segmento aberto não reescreve o trecho anterior. Início anterior ao histórico exige revisão e alcance. |
| `POST /finance/v1/venues/:venueId/owners/:id/grants` | auth e configuração financeira | Vincula um usuário já identificado no espaço. |
| `POST /finance/v1/venues/:venueId/owners/:id/grants/:grantId/revoke` | auth e configuração financeira | Encerra o vínculo e conserva o histórico. |
| `POST /finance/v1/venues/:venueId/owners/:id/entries` | auth e pagamento financeiro | Aporte, retirada, reserva ou adiantamento na conta do espaço. |
| `POST /finance/v1/venues/:venueId/owners/:id/credits` | auth e pagamento financeiro | Crédito quando o titular paga por conta externa. Sem comprovante limpo ou partição, o valor fica pendente e não entra no banco do espaço. |
| `POST /finance/v1/venues/:venueId/owners/:id/reimburse` | auth e pagamento financeiro | Consome o crédito e grava só o ressarcimento na conta do espaço. |
| `POST /finance/v1/venues/:venueId/owners/:id/reimburse/reverse` | auth e estorno financeiro | Desfaz o ressarcimento e o movimento, sem apagar o vínculo. |
| `GET /finance/v1/venues/:venueId/owners/:id/statement` | auth e leitura financeira, ou o próprio titular com vínculo vigente | Extrato preliminar por rubrica. A conta vem mascarada. `userId` revogado ou de outro espaço não lê. |
| `POST /finance/v1/venues/:venueId/tax/profiles` | auth e `FIN_TAX` | Versiona o contribuinte. A fase desligada recusa comando novo e conserva o histórico. |
| `POST /finance/v1/venues/:venueId/tax/rules` | auth e `FIN_TAX` | Regra com vigência. `ENGINE` exige versão do motor. A regra nova não reescreve previsão já gravada. |
| `POST /finance/v1/venues/:venueId/events/:id/tax` | auth e `FIN_TAX` | Escolha por item. Sem regra vigente fica em revisão. Exceção e `NONE` exigem motivo e evidência. Frações do mesmo item não passam de 1. |
| `POST /finance/v1/venues/:venueId/tax/calculate` | auth e `FIN_TAX` | Nova memória quando a taxa ou a estimativa muda. A anterior continua consultável. Zero com prova permanece zero. Sem estimativa, a linha fica pendente. |
| `POST /finance/v1/venues/:venueId/tax/assess` | auth e `FIN_TAX` | Substitui as estimativas pela apuração e reparte o bruto menos a parcela externa. Provisão pendente ou de outro espaço não entra. |
| `POST /finance/v1/venues/:venueId/assessments/:id/guide` | auth e `FIN_TAX` | Título local só do líquido do espaço. Retenção e parcela externa não viram outra despesa. Repetir a guia é conflito. |
| `GET /finance/v1/venues/:venueId/reports/tax` | auth e `FIN_TAX` | Fila com pagador, origem, pendência, estimado, apurado, retido e pago. Sem `FIN_TAX` a resposta não traz valores. `proposalId` limita à proposta. |
| `POST /finance/v1/venues/:venueId/closings/preview` | auth e `FIN_CLOSE` | C37. Grava a prévia com digest, bloqueios e linhas. Mês negativo zera a distribuição. |
| `POST /finance/v1/venues/:venueId/closings/seal` | auth e `FIN_CLOSE` | C38. Consome aprovação de outro usuário. Digest diferente do corte atual é conflito e a revisão publicada permanece. |
| `POST /finance/v1/venues/:venueId/closings/:id/reopen` | auth e `FIN_CLOSE` | C39. Autoriza a revisão sucessora sem apagar o selo nem os repasses. |
| `POST /finance/v1/venues/:venueId/approvals` | auth e `FIN_CLOSE` | C50. Atesta o digest por 24 h. O mesmo usuário não aprova o próprio selo, a reabertura nem o repasse. |
| `POST /finance/v1/venues/:venueId/statements/:id/payout` | auth e `FIN_CLOSE` | C40. Só com `payoutPolicy=approved`. Não passa do direito nem do caixa e não altera o resultado. |
| `GET /finance/v1/venues/:venueId/closings` | auth e `FIN_CLOSE`, `FIN_READ` ou `VIEW_VENUE_EXPENSES` | Revisão com resultado, banco e limite. A fase desligada ainda devolve o selo. |
| `GET /finance/v1/venues/:venueId/owners/:id/closing` | vínculo vigente do próprio usuário | Extrato só daquele titular. Vínculo revogado não lê. |
| `POST /finance/v1/venues/:venueId/budgets` | auth e `FIN_CONFIGURE` | C41. Nova revisão da meta do mês e da categoria. A anterior permanece. |
| `GET /finance/v1/venues/:venueId/reports/analysis` | auth e `FIN_READ` ou `VIEW_VENUE_EXPENSES` | Indicadores do corte. Sem data ou sem denominador o centavo fica nulo. `proposalId` de outro espaço é negado. |
| `POST /finance/v1/venues/:venueId/exports` | auth e `FIN_EXPORT` ou `FIN_CONFIGURE` | C42. Responde 202 com os mesmos totais da leitura. CSV, XLSX ou PDF. |
| `POST /finance/v1/venues/:venueId/exports/:id/download` | auth e `FIN_EXPORT` ou `FIN_CONFIGURE` | C51. Nova autorização. Exportação revogada ou de outro espaço não baixa. |
| `POST /finance/v1/venues/:venueId/exports/:id/revoke` | auth e `FIN_EXPORT` ou `FIN_CONFIGURE` | Impede o download seguinte e conserva o arquivo. |

## Chamadas do frontend sem rota no backend

O frontend declara services para rotas inexistentes: `GET /payment/byId/:id`, `GET /document/:id`, `GET /clause/getById`, `GET /attachment/getById`, `GET /owner/getById`, `GET /service/getById`, `GET /goal/getById/:id`, `GET /seasonalFee/getById/:id`, `GET /question/byId/:id`, `GET /text/byId/:id`, `GET /image/byId/:id`, `GET /emailConfig/getById/:id`, `GET /userVenuePermission/:id`. Tambem chama `GET /person/getById/:id`, que no backend esta registrado como `PUT`. Antes de usar algum, confirmar se a tela chama de fato.

## Confirmação do preço na edição · 07/12/2026

PUT /proposal/updatePerPerson recebe data.priceDecision opcional com action (keep ou apply), savedCents, proposedCents e manual. A API compara os centavos com a proposta persistida e com o novo total líquido antes de gravar. Uma comparação vencida retorna 400. Sem o campo, permanece o contrato anterior. Publicar primeiro o backend. [Spec](../specs/2026-12-07-confirmar-preco-orcamento/00-overview.md).
