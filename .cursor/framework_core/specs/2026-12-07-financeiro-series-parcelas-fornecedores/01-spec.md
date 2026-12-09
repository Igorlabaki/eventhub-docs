# Séries, parcelas e fornecedores

## Problema

A anualização atual não gera títulos datados que possam ser pagos ou ajustados.

## Objetivos

Criar próximos vencimentos, dividir dívidas finitas e preservar comprovantes.

## Fora de escopo

Tributação, rateio de evento e portal.

## User stories ou cenarios principais

- Gerar ocorrências por janela. Série de dia 31 usa dia válido e retorna ao dia 31 no mês seguinte.
- Parcelar, pagar parcialmente e cadastrar fornecedor. Em 100 reais divididos em três, o cronograma fecha 33,34 + 33,33 + 33,33.
- Controlar comprovantes privados. Arquivo rejeitado fica indisponível para consulta.
- Apresentar série, parcelas e comprovantes. Gestor consegue editar uma ocorrência sem mudar as demais.

## Criterios de aceite

- `R-01` Série de dia 31 usa dia válido e retorna ao dia 31 no mês seguinte
- `R-02` Dois workers geram uma ocorrência por data nominal e respeitam exceção anterior
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Em 100 reais divididos em três, o cronograma fecha 33,34 + 33,33 + 33,33
- `R-05` Fornecedor compartilhado expõe histórico somente dos espaços permitidos
- `R-06` Arquivo rejeitado fica indisponível para consulta
- `R-07` Revogação do acesso impede novo link mesmo após uma prévia válida
- `R-08` Gestor consegue editar uma ocorrência sem mudar as demais
- `R-09` Erro de comprovante mantém parcela e baixa existentes e oferece retry
- `R-10` Em piloto, os resultados são reconciliáveis pelas origens e a fase pode ser desativada com preservação dos fatos.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Monitorar atraso de jobs, conflitos de geração e arquivos pendentes.

## Casos de erro e borda obrigatorios

- Dois workers geram uma ocorrência por data nominal e respeitam exceção anterior. Prova em `T-01`.
- Fornecedor compartilhado expõe histórico somente dos espaços permitidos. Prova em `T-02`.
- Revogação do acesso impede novo link mesmo após uma prévia válida. Prova em `T-03`.
- Erro de comprovante mantém parcela e baixa existentes e oferece retry. Prova em `T-04`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto e comprove saldo a partir de suas origens.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada.

## Dependencias

Agenda básica, autorização, saldo e idempotência verificados. Referência: [fase 1](../2026-12-07-financeiro-fundacao-e-despesas/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → Propriedades de calendário, ano bissexto e parada de worker.
- `R-02` → `T-01` → Propriedades de calendário, ano bissexto e parada de worker.
- `R-03` → `T-01` → Propriedades de calendário, ano bissexto e parada de worker.
- `R-04` → `T-02` → CT10, CT12, ISO, juros e estorno parcial.
- `R-05` → `T-02` → CT10, CT12, ISO, juros e estorno parcial.
- `R-06` → `T-03` → Integração autorizada de storage, arquivo incompatível e limite de tamanho.
- `R-07` → `T-03` → Integração autorizada de storage, arquivo incompatível e limite de tamanho.
- `R-08` → `T-04` → Componente e jornada responsiva com status da API.
- `R-09` → `T-04` → Componente e jornada responsiva com status da API.
- `R-10` → `T-04` → Componente e jornada responsiva com status da API.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 2](../../../../../eventhub-financial-feature/16-implementacao/fase-02-recorrencias.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/integrations.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
