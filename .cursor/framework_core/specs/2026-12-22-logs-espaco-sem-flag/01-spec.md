# Spec · Logs do espaço sem flag

## Problema

A API de Logs responde `enabled: false` quando o ID do espaço não está em `VENUE_AUDIT_SPACE_IDS`. Com a variável ausente ou vazia, a captura também não grava. A tela mostra “O histórico ainda não está ativo neste espaço.” mesmo depois de ações reais. Em 22/12/2026 a tabela `venue_audit_event` existia em produção e estava vazia; a allowlist não estava no ambiente da API publicada nem no `.env.example` preenchido.

## Objetivos

- Logs captura e consulta em qualquer espaço, sem flag, ativação ou casa piloto.
- Quem tem `VIEW_VENUE_LOGS` e a permissão da área vê a lista, os totais e o detalhe.
- Quem não tem permissão continua recusado.

## Fora de escopo

- Ampliar quais ações entram na trilha. A cobertura continua a já implementada em F01–F04.
- Reconstruir ações feitas enquanto o histórico estava desligado.
- Backfill em massa de `VIEW_VENUE_LOGS`.
- Retenção, exportação e importação de históricos legados.
- Publicar API ou painel sem aprovação nomeada.
- Schema novo. A tabela e os índices já estão na `main`.

## Cenarios

- Gestor com `VIEW_VENUE_LOGS` abre Logs em qualquer espaço e vê registros, lista vazia do período ou erro de carga. A frase de histórico inativo não aparece.
- Depois de criar ou alterar um item já coberto, o evento aparece na consulta daquele espaço.
- Pessoa sem `VIEW_VENUE_LOGS` não abre a rota nem a API.
- Pessoa com Logs, sem a permissão da área, não vê aquela categoria.
- Ajuste comercial com valor continua exigindo `VIEW_AMOUNTS`.

## Criterios de aceite

- R-01: o runtime de captura e consulta não lê `VENUE_AUDIT_SPACE_IDS`.
- R-02: variável antiga ainda definida no ambiente não desliga nem restringe Logs a uma lista de IDs.
- R-03: `GET /venue/:venueId/audit-events` autorizado consulta `venue_audit_event` e devolve `enabled: true`, inclusive para espaço que nunca esteve em allowlist.
- R-04: sem sessão a API responde 401. Sem `VIEW_VENUE_LOGS`, ou sem nenhuma categoria de domínio, responde 403.
- R-05: categoria comercial com valores continua exigindo `VIEW_VENUE_PROPOSALS` e `VIEW_AMOUNTS`. As demais categorias seguem o recorte atual de permissão.
- R-06: mutação já coberta grava evento no espaço da ação, com a allowlist ausente.
- R-07: ação pelo link público continua gravando origem `PUBLIC_LINK` quando o fluxo já captura esse caminho.
- R-08: lista, pessoas, detalhe, filtro e cursor de outro espaço continuam isolados.
- R-09: a tela de Logs não mostra “O histórico ainda não está ativo neste espaço.” Sem registros no período, mostra a mensagem de lista vazia já existente.
- R-10: `.env.example` deixa de documentar `VENUE_AUDIT_SPACE_IDS` como interruptor.
- R-11: ações anteriores à publicação desta correção não entram na trilha.
- R-12: a API publicada deixa de devolver `enabled: false` por allowlist. O painel publicado deixa de exibir o estado inativo.

## Requisitos implicitos

- Login, vínculo com o espaço e autorização no backend continuam obrigatórios. Permissão no frontend não substitui a API.
- `proposalAuditContext` e `publicProposalAuditContext` passam a vincular ator e origem em qualquer espaço.
- Falha ao gravar o evento continua revertendo a mutação quando as duas escritas estão na mesma transação.
- Isolamento entre espaços, redação de campos sensíveis e recorte por categoria permanecem.

## Casos de erro e borda

- Variável antiga com IDs de outras casas: Logs segue ligado em todas.
- Espaço sem nenhum evento ainda: `enabled: true`, lista vazia, totais zerados.
- Usuário de outro espaço, cursor de outro filtro ou detalhe alheio: 403 ou 404, sem vazar registro.
- Tabela `venue_audit_event` ausente: a API falha; esta spec não aplica schema.
- Membro antigo sem `VIEW_VENUE_LOGS`: continua sem menu e sem API.
- Criador de espaço novo: a concessão atual em `venue-in-prisma-repository.create` não inclui `VIEW_VENUE_LOGS`. Sem essa chave, o item Logs não aparece. Premissa em [02-clarify.md](02-clarify.md).

## Impacto esperado

O histórico deixa de depender de piloto. Cada ação já coberta passa a gerar registro em qualquer casa. A leitura continua restrita a quem tem Logs e a área correspondente.

## Areas impactadas

Backend: `store.ts`, `proposal-audit.ts`, `venue-audit.ts`, repositórios e casos de uso que consultam `venueAuditEnabled` ou `proposalAuditRequested`, testes e `.env.example`. Frontend: `VenueLogs.tsx`. Docs: `api-endpoints.md` se o contrato de `enabled` for citado, ADR e roadmap na execução.

## Restricoes e dependencias

Tabela `venue_audit_event` já na `main` pelo deploy request #79. Sem migration nesta spec. Publicar a API antes do painel. Não ler nem gravar `.env`.

## Mapeamento leve requisito -> task -> prova

- R-01, R-02, R-03, R-04, R-05, R-06, R-07, R-08, R-10, R-11 -> T-01 -> Vitest sem a allowlist
- R-09 -> T-02 -> teste da página e build do painel
- R-12 -> T-03 -> API publicada e tela de Logs sem o estado inativo

## Perguntas em aberto

Ver [02-clarify.md](02-clarify.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
