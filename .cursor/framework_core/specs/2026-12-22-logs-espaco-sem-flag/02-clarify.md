# Questões · Logs do espaço sem flag

## Perguntas criticas

- “Todo mundo” inclui usuário sem `VIEW_VENUE_LOGS`?
- O criador do espaço passa a receber `VIEW_VENUE_LOGS`?
- Membros antigos recebem backfill dessa permissão?
- Ações feitas enquanto a flag estava desligada entram depois?

## Respostas confirmadas

- Não há flag, ativação nem espaço piloto.
- A captura e a consulta valem para qualquer espaço.
- Login, vínculo e permissão continuam.

## Requisitos implicitos confirmados

- Autorização permanece no backend.
- A cobertura de ações não muda nesta correção.
- Histórico anterior à publicação não é importado.

## Premissas aceitas

- “Todo mundo” significa todos os espaços, não todos os usuários. Risco se estiver errado: a execução mantém `VIEW_VENUE_LOGS` e alguém sem a chave continua sem Logs.
- Sem backfill de `VIEW_VENUE_LOGS`. Quem administra a casa concede em Usuários e acessos. Risco se estiver errado: casas antigas só veem Logs depois de concessão manual.
- Esta spec não inclui `VIEW_VENUE_LOGS` na criação do espaço. Risco se estiver errado: espaço novo nasce sem o item Logs para o criador, mesmo com a flag removida.
- Sem reconstruir ações passadas. Risco se estiver errado: a lista continua vazia até a primeira ação nova depois da publicação.
- `enabled: true` permanece no JSON para o painel atual. Risco se estiver errado: o frontend antigo ainda trata ausência ou `false` como histórico inativo.
- Publicação fica em T-03 e exige aprovação. Risco se estiver errado: o código local corrige e produção continua com a allowlist vazia.

## Perguntas de erro e borda ainda abertas

Nenhuma além das premissas acima.

## Itens bloqueantes

Nenhum para T-01. T-03 espera código de T-01 e T-02 e aprovação para publicar.

## O que pode seguir

T-01 e T-02 podem ser executadas depois da revisão da spec. Produção só muda em T-03.
