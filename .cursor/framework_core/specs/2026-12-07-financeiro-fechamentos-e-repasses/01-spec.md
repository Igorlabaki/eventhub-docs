# Fechamentos, extratos e repasses

## Problema

Resultado, banco e direitos individuais mudam em momentos diferentes.

## Objetivos

Selar mês, publicar extratos próprios e registrar repasses comprovados.

## Fora de escopo

Iniciação de transferências no banco e escrituração oficial.

## User stories ou cenarios principais

- Prévia, selo e reabertura. Mês negativo bloqueia distribuição mesmo com saldo bancário positivo.
- Constituir direito e liquidar repasse. Direito de 2000 e repasse de 750 deixam 1250 em aberto.
- Publicar jornada de fechamento. Gestor distingue resultado, banco e limite na mesma revisão.
- Homologar ciclo e correção. Banco de 5850 após repasse explica 5150 de direitos, 200 de ressarcimento e 500 de reserva.

## Criterios de aceite

- `R-01` Mês negativo bloqueia distribuição mesmo com saldo bancário positivo
- `R-02` O selo concorrente com edição retorna uma revisão íntegra ou conflito
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Direito de 2000 e repasse de 750 deixam 1250 em aberto
- `R-05` Pagamento não reduz resultado operacional e tentativa de excedente é rejeitada
- `R-06` Gestor distingue resultado, banco e limite na mesma revisão
- `R-07` Titular abre somente seu extrato e alterações de permissão invalidam acesso
- `R-08` Banco de 5850 após repasse explica 5150 de direitos, 200 de ressarcimento e 500 de reserva
- `R-09` Nova execução não duplica direito e preserva a revisão publicada
- `R-10` Em piloto, os resultados são reconciliáveis pelas origens e a fase pode ser desativada com preservação dos fatos.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Monitorar divergências, reaberturas e tentativas de consumo de aprovação.

## Casos de erro e borda obrigatorios

- O selo concorrente com edição retorna uma revisão íntegra ou conflito. Prova em `T-01`.
- Pagamento não reduz resultado operacional e tentativa de excedente é rejeitada. Prova em `T-02`.
- Titular abre somente seu extrato e alterações de permissão invalidam acesso. Prova em `T-03`.
- Nova execução não duplica direito e preserva a revisão publicada. Prova em `T-04`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto e comprove saldo a partir de suas origens.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada.

## Dependencias

Vigências completas, guias conciliadas e política de reserva e aprovação decidida. Referência: [fase 5](../2026-12-07-financeiro-provisao-e-apuracao/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → SEAL, CT17, CT20, revisão posterior dependente.
- `R-02` → `T-01` → SEAL, CT17, CT20, revisão posterior dependente.
- `R-03` → `T-01` → SEAL, CT17, CT20, revisão posterior dependente.
- `R-04` → `T-02` → CT18, CT19, ISO, concorrência e prova de pagamento.
- `R-05` → `T-02` → CT18, CT19, ISO, concorrência e prova de pagamento.
- `R-06` → `T-03` → Contratos, navegação por teclado e jornada com duas revisões.
- `R-07` → `T-03` → Contratos, navegação por teclado e jornada com duas revisões.
- `R-08` → `T-04` → Cenário integrado do capítulo 14, E2E e ensaio de retorno.
- `R-09` → `T-04` → Cenário integrado do capítulo 14, E2E e ensaio de retorno.
- `R-10` → `T-04` → Cenário integrado do capítulo 14, E2E e ensaio de retorno.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 6](../../../../../eventhub-financial-feature/16-implementacao/fase-06-fechamentos.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/auth-and-security.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
