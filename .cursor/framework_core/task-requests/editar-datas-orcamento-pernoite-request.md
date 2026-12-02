# Solicitacao da Tarefa

## Nome sugerido da tarefa

Editar check-in e checkout de orçamentos de pernoite

## Resumo da solicitacao

Na edição de um orçamento de pernoite, o painel mostra apenas **Data do evento**. A edição precisa exibir e preservar as datas e os horários de check-in e checkout, inclusive ao salvar uma alteração em outro campo.

## Context Pack

- Frente principal — edição de orçamento no painel.
- Repos tocados — `frontend` (`eventhub-vista-dashboard/`) e `backend` (`art56_server_v3/`).
- Superfície sensível — o período alimenta o cálculo de duração e pode alterar o preço. Use propostas e dados de cliente fictícios nas provas.
- Risco principal — salvar um orçamento de vários dias pode reconstruir o checkout usando a data de check-in e recalcular com o período errado.
- Escopo operacional — edição, contrato de atualização e cálculo do período da proposta. A criação, o formulário público e propostas antigas que já tenham datas incorretas ficam fora deste pedido.
- Prova mínima — abrir um pernoite de duas noites, conferir as duas datas e horários, editar apenas outro campo, salvar e reabrir com o período original. Alterar o checkout e conferir a persistência e a cotação com o novo intervalo.
- Critério de escalada — promover para spec antes da implementação por envolver contrato entre frontend e backend e cálculo comercial.
- Nível de autonomia — `L2`.

## Minimal Read Set

- Começar por `project/agent-entrypoint.md`, `project/active-libs.md`, `project/api-endpoints.md`, `topics/pricing-and-proposal-calculation.md` e `flows/proposal-lifecycle-current.md`.
- Frontend — `src/pages/ProposalEdit.tsx`, `src/components/proposal/forms/PerDayProposalForm.tsx` e `src/lib/event-duration.ts`.
- Backend — `src/zod/proposal/update-proposal-per-person-params-schema.ts`, `src/use-cases/proposal/update-proposal-per-person/` e `src/functions/transform-date.ts`. Usar a criação por diária como referência para o fluxo existente.
- Libs obrigatórias — `react`, `design`, `node`, `patterns` e `architecture`. Consultar `security` para manter a autorização existente e tratar os dados usados nas evidências.
- Símbolos — `ProposalType.OVERNIGHT`, `updateProposalPerPerson`, `startDate`, `endDate`, `stayEventHours` e `sameDayEventHours`.
- Provas previstas — teste de contrato e persistência no backend, teste de duração e edição no frontend e verificação no painel com proposta fictícia.

## Contexto informado na entrada

Relato em chat de que a edição de orçamento em uma casa que trabalha com pernoite mostra somente uma data. A [spec anterior de serviços no painel](../specs/2026-11-05-lista-servicos-painel-orcamento/02-clarify.md) já registrava que a edição usava o fluxo por pessoa.

## Problema atual

`ProposalEdit` preenche `data.date` a partir de `startDate` e usa somente a hora de `endDate`. A tela e o payload têm uma única data. A API de atualização reconstrói início e fim com `transformDate` a partir dessa data. O frontend também usa duração de evento no mesmo dia na edição.

## Objetivo da mudanca

Editar e persistir o período completo do pernoite, usando o mesmo intervalo para validar o formulário, cotar e salvar a proposta.

## Escopo inicial percebido

Tela de edição no painel e contrato de atualização usado por ela, incluindo validação e recálculo do período.

## Itens incluidos neste request

- Exibir data e hora de **Check-in** e **Checkout** com os valores gravados ao abrir um orçamento de pernoite.
- Preservar os quatro valores ao editar outro campo e reabrir o orçamento.
- Permitir alterar a data ou a hora do checkout e conferir que duração, prévia e valores gravados usam o intervalo efetivo.
- Rejeitar checkout anterior ou igual ao check-in com erro no formulário e na API.
- Cobrir um orçamento de evento de um dia e manter compatibilidade com o payload atual desse fluxo.

## Requisitos implicitos ja visiveis

Preservar a semântica wall-clock do projeto. Usar as regras vigentes de duração e preço do espaço e confirmar na spec a condição que identifica o fluxo de diária na edição.

## Casos de erro e borda ja percebidos

Pernoite com checkout no dia seguinte em horário menor que o de check-in, estadia de várias noites e proposta antiga sem data final válida. Para dados incompletos, definir na spec como sinalizar a pendência sem inventar uma data.

## Dependencias

Ambiente autenticado, espaço configurado para diária e proposta fictícia com datas inicial e final distintas.

## Restricoes e cuidados

Preservar permissões da edição e contratos dos chamadores existentes. As provas devem usar dados fictícios.

## Perguntas em aberto

- Qual configuração do espaço e qual atributo da proposta devem determinar a edição por diária quando os dois divergirem?
- Como a edição deve tratar propostas antigas cujo checkout já tenha sido gravado incorretamente?

## Prioridade sugerida

Alta, pois o erro impede a edição confiável de pernoites e pode afetar período e preço.

## Faixa sugerida para task workflow

`C` — mudança no formulário, no contrato entre repos e no cálculo do período usado na atualização.

## Candidato a spec

`sim`. Definir o contrato e as provas de persistência e cotação antes de dividir as entregas entre repos.

## Sugestao de slug da spec

`editar-datas-orcamento-pernoite`

## Sugestao de nome do arquivo

`editar-datas-orcamento-pernoite-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `spec-driven`
- proximo passo: `ver spec`
- promovida para: `specs/2026-12-02-editar-datas-orcamento-pernoite/`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `fw:split` após a spec canônica
