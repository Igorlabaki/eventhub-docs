# ADR proposta · Auditoria transacional por espaço

- Status: proposta para revisão antes de F01.
- Origem: [roadmap Logs por espaço](../../roadmaps/logs-por-espaco.md).
- Restrições locais: Express, Prisma/MySQL com relationMode prisma, deploy request aditivo, regras vigentes de preço e data operacional.

## Contexto

Históricos existentes têm escopos, retenção e atribuição diferentes. Uma consulta unificada por espaço precisa preservar fatos após exclusão do recurso, restringir dados por domínio e registrar o resultado realmente persistido.

## Decisão proposta

Manter um registro central append-only na base do monólito. O caso de uso grava a alteração e seu evento na mesma transação Prisma. Operações históricas com mais de uma escrita precisam de fronteira explícita antes de ativar auditoria obrigatória. Registrar os efeitos de uma ação em uma entrada principal com diferenças tipadas. Para efeitos externos, usar correlação com estado observável e deduplicação por ID estável do provedor ou operação. Ver a [spec de fundação](../../specs/2026-12-19-logs-espaco-f01-comercial/03-design.md).

O espaço e o ator são resolvidos no servidor. IDs históricos e referências seguras sobrevivem à remoção do cadastro. A autorização fica na API e governa inclusive filtros, busca e exportação. A projeção exclui segredos e campos pessoais desnecessários já na coleta.

## Alternativas e custos

- Consultar todos os históricos em tempo real reduziria a migração inicial, mas dificultaria autorização uniforme, paginação e cobertura de operações sem registro.
- Middleware HTTP isolado teria ampla cobertura de rotas, mas careceria da diferença persistida, da fronteira transacional e da informação de negócio em rotas agregadoras.
- Um serviço externo desde a F01 exigiria entrega confiável, operação adicional e tratamento de atraso. Revisitar separação se volume e latência medidos justificarem.

A escrita transacional aumenta o custo da mutação e vincula sua disponibilidade à geração do evento. Medir antes e depois e limitar o payload. Em 22/12/2026 a liberação por allowlist `VENUE_AUDIT_SPACE_IDS` foi recusada: captura e consulta valem em qualquer espaço, e a leitura continua em `VIEW_VENUE_LOGS` mais a permissão da área. Logs técnicos continuam no canal da operação. Reversão de rollout republica a API anterior, preservando as entradas já gravadas. Registros e retenção dependem da revisão descrita na F01.
