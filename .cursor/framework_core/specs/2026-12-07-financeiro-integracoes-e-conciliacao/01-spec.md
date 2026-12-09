# Integrações, importação e conciliação

## Problema

Conferência externa hoje depende de operação manual e dados de sistemas diferentes.

## Objetivos

Automatizar só fontes homologadas mantendo revisão humana e retorno.

## Fora de escopo

Lançamento automático sem revisão e obrigação de migrar a arquitetura principal.

## User stories ou cenarios principais

- Importar arquivo por prévia e confirmação. Reimportar o mesmo extrato com nome diferente não duplica linhas confirmadas.
- Conciliar banco e caixa. Duas linhas de 40 e 60 conciliam movimento de 100.
- Entregar fila de revisão. Usuário chega da linha do extrato ao movimento e ao título de origem.
- Homologar cálculo externo e contingência. Resultado incompleto mesmo com HTTP 200 fica pendente.

## Criterios de aceite

- `R-01` Reimportar o mesmo extrato com nome diferente não duplica linhas confirmadas
- `R-02` Alteração após prévia exige nova revisão e linhas inválidas ficam explicadas
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Duas linhas de 40 e 60 conciliam movimento de 100
- `R-05` Terceiro vínculo excedente é rejeitado e desfazer mantém histórico
- `R-06` Usuário chega da linha do extrato ao movimento e ao título de origem
- `R-07` Cancelamento de prévia e falha de leitura mantêm a lista anterior recuperável
- `R-08` Resultado incompleto mesmo com HTTP 200 fica pendente
- `R-09` Timeout ou versão vencida mantém histórico e permite cálculo manual aprovado
- `R-10` Em piloto, os resultados são reconciliáveis pelas origens e a fase pode ser desativada com preservação dos fatos.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Monitorar atraso, rejeições, cobertura, duplicidade e indisponibilidade.

## Casos de erro e borda obrigatorios

- Alteração após prévia exige nova revisão e linhas inválidas ficam explicadas. Prova em `T-01`.
- Terceiro vínculo excedente é rejeitado e desfazer mantém histórico. Prova em `T-02`.
- Cancelamento de prévia e falha de leitura mantêm a lista anterior recuperável. Prova em `T-03`.
- Timeout ou versão vencida mantém histórico e permite cálculo manual aprovado. Prova em `T-04`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto e comprove saldo a partir de suas origens.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada.

## Dependencias

Liquidações e relatórios disponíveis e interfaces externas homologáveis. Referência: [fase 7](../2026-12-07-financeiro-analise-e-relatorios/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → Arquivo repetido, formato inválido, falha após commit e retry.
- `R-02` → `T-01` → Arquivo repetido, formato inválido, falha após commit e retry.
- `R-03` → `T-01` → Arquivo repetido, formato inválido, falha após commit e retry.
- `R-04` → `T-02` → BANK, concorrência, sinais incompatíveis e ordem de chegada.
- `R-05` → `T-02` → BANK, concorrência, sinais incompatíveis e ordem de chegada.
- `R-06` → `T-03` → Jornada de importação, candidatos, confirmação e reversão.
- `R-07` → `T-03` → Jornada de importação, candidatos, confirmação e reversão.
- `R-08` → `T-04` → Contrato de versão, operação não coberta, retorno manual e replay.
- `R-09` → `T-04` → Contrato de versão, operação não coberta, retorno manual e replay.
- `R-10` → `T-04` → Contrato de versão, operação não coberta, retorno manual e replay.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 8](../../../../../eventhub-financial-feature/16-implementacao/fase-08-integracoes.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/integrations.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
