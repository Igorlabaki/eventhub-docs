# Design — Edição de pernoite

## Fatos do código

- `VenueBudgets` escolhe `PerDayProposalForm` com `hasOvernightStay`. O formulário aceita `EVENT` como categoria inicial.
- `ProposalEdit`, `buildQuoteInput` e a API de prévia e atualização usada pela edição trabalham com `date` única.
- O backend já tem `PUT /proposal/updatePerDay` e o frontend já tem um método no store. Esse contrato exige `trafficSource`, exclui `OVERNIGHT` no schema e aplica `NO_DISCOUNT`. Há regras reaproveitáveis, mas ligar a edição diretamente a ele introduziria regressões.

## Contrato e fronteiras

Adicionar a forma de intervalo às rotas de prévia e atualização usadas pela edição. O formato novo envia `startDay` e `endDay` em `YYYY-MM-DD` mais `startHour` e `endHour` em `HH:mm`. O formato legado continua enviando `date` mais os horários. Rejeitar formas mistas e incompletas. O backend deve usar o espaço associado ao orçamento na atualização e recusar um payload de data única que descartaria um pernoite gravado.

### Backend

Normalizar o intervalo com os helpers wall-clock existentes. Usar a mesma regra de datas para prévia e gravação, reaproveitando as regras de diária dos use cases existentes para `PER_DAY` e `PER_PERSON_DAY`. Derivar noites, duração e linhas de serviço do intervalo. Cobrir desconto e valor manual com casos de regressão. Validar antes da escrita, mantendo autenticação, permissão, escopo do espaço e cortesias. Persistir nos campos existentes `startDate` e `endDate`.

### Frontend

Hidratar cada data do respectivo instante gravado. Reusar convenções do `PerDayProposalForm` e o cálculo `stayEventHours`. Enviar a mesma forma de intervalo à prévia e ao salvamento. Exibir erros no campo correspondente e aplicar a duração automática de evento apenas no formulário de um dia.

## Rollout e validação

Publicar o backend compatível antes do frontend. Para reverter, retirar primeiro o frontend dependente do novo contrato. Usar dados fictícios e registrar erros de validação sem dados pessoais. A mudança usa o schema existente.

Referências do projeto: `project/project-decisions.md` (D-01 e D-06), `project/api-endpoints.md`, `topics/pricing-and-proposal-calculation.md`. Libs: `react`, `design`, `node`, `patterns`, `architecture` e `security`.
