# Design técnico e contratos

## Backend e dados

- Evoluir `Service` com seções, itens e referências ordenadas a arquivos. Manter `imageUrl` e `photoId` para compatibilidade com capa. Guardar referência estável ao objeto, MIME, tamanho, legenda e visibilidade. Reaproveitar a integração S3. Separar o registro de mídia do vínculo com o serviço.
- Evoluir `ProposalService` de forma aditiva com configuração de atendimento e meia e um JSON tipado com versão para a composição. Reaproveitar `courtesyQuantity` e os campos comerciais existentes. A composição inclui nome, descrição, seções, itens, mídias e adicionais; itens locais recebem IDs estáveis. Usar o mesmo schema de composição no rascunho, na revisão publicada e no aceite das opções.
- Persistir versões publicadas/aceitas da proposta comum com identificador de revisão, data, linhas e totais usando a infraestrutura atual onde suportar o fluxo. Onde ela não guardar uma cópia imutável, adicionar persistência de revisão sem reescrever as opções. Em `DateEvent`, resolver a revisão aprovada pela relação com a proposta. O vínculo com catálogo serve para rastreio.
- Arquivar serviço já referenciado. Tratar tentativas de exclusão legada antes da cascata do Prisma e verificar referências dentro da escrita. Remover objeto de mídia somente quando estiver sem referências comerciais ou de catálogo, incluindo revisões e aceites. Limpar uploads abandonados em fluxo recuperável com retenção configurada.
- Manter os endpoints atuais para leitura e gravação de serviços, cotação, proposta, revisão, publicação e aceite sempre que comportarem os novos DTOs. Operações específicas de upload ficam autenticadas. Atualizar o mapa de endpoints na implementação. Validar consumidores internos e públicos, inclusive respostas de erro.

## Campos mínimos do contrato compartilhado

| Contexto | Entrada | Saída |
|---|---|---|
| Serviço | Seções e itens ordenados, IDs de mídia processada, visibilidade e preço de catálogo | Capa legada, cardápio, galeria e revisão do cadastro |
| Cotação / edição | `serviceId`, modo de atendimento, quantidade manual, meia, cortesia, horas ou preço negociado quando aplicável, composição e adicionais, versão esperada do rascunho na gravação | Linhas com quantidades, unidade, valores em centavos no novo detalhamento, totais e erros atribuíveis a serviço/item |
| Publicação / aceite | Revisão esperada e chave da composição revisada, reutilizando as opções existentes | Cópia imutável da composição e dos totais publicados ou aceitos |
| Proposta pública / evento | Código de acesso e opção/revisão quando aplicável | Composição expressamente publicada, detalhamento comercial e URLs de leitura dos arquivos autorizados |

DTOs novos são opcionais para consumidores legados. Ausência de configuração em uma linha nova usa as regras legadas. Em edição de linha existente, omitir a configuração preserva a cópia; remoção de item ou reset ao catálogo exige intenção explícita. Payload público de ajuste aceita apenas as operações já autorizadas e não recebe preços negociados, meias, cortesias, mídia ou composição arbitrária do cliente.

## Cálculo

- Em `quoteServiceLines`, para serviço por pessoa calcular `inteiras = atendidos - meias - cortesias`. Validar inteiros não negativos, atendidos até o total de convidados e soma de meias e cortesias até atendidos. Para serviço fixo ou por hora, manter quantidade e cortesia atuais e rejeitar meia/atendimento por pessoa.
- Subtotal principal em centavos = `inteiras × unitário + arredondar(meias × unitário ÷ 2)`, com meio centavo arredondado para cima na soma da faixa. Subtotal de cada adicional = preço em centavos × quantidade cobrada, com quantidade 1 no adicional fixo. Somar tudo uma vez. Exibir a faixa de meias pelo subtotal quando preço unitário exato tiver fração de centavo.
- Negociação do preço unitário entra antes da meia. Totais de serviço seguem para o cálculo do orçamento mantendo piso, sazonalidade e políticas atuais de desconto. Em edição pública que invalide condições, expor a mudança prevista antes de confirmar. Revalidar ao gravar. Não reaplicar desconto já incluído no total. Adaptar valores em centavos às fronteiras Float atuais sem migração global.
- Garantir mesmo resultado na prévia, criação, edição, revisão, aceite e leitura. Usar transação para gravar linhas e total juntos, controle de versão para detectar concorrência e repetição segura de publicação ou aceite da mesma revisão. Em conflito, pedir recarga e revisão. Usar os valores aceitos na leitura, sem recotar pelo catálogo.

## Frontend e acesso

- `service-form` e tela de Serviços cuidam do catálogo. `ProposalEdit` e `ProposalOptionEditor` compartilham o editor de linha. `ProposalView` e `VenuePresentation` reutilizam o detalhe público com dados próprios. O editor e a prévia usam React Query/Zustand conforme o fluxo existente.
- Isolar por espaço e organização nas operações de catálogo, proposta e mídia. Reusar as permissões de edição de catálogo, edição comercial e negociação verificadas pelo backend. Validar tipo e tamanho do arquivo pelo conteúdo e emitir acesso de leitura condicionado à visibilidade e ao link/revisão. Limitar tamanho e quantidade por requisição e carregar a galeria sob demanda. Evitar URLs assinadas permanentes dentro das revisões.
- O aceite concorrente com nova publicação exige revisão válida. Revisão substituída deve informar que o cliente precisa abrir a versão atual antes de confirmar. Registrar a revisão, quem fez a alteração quando identificado e o momento da mudança.
