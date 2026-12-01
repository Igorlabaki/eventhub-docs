# Spec

## Problema e objetivo

O dono gerencia os links do espaço e recebe orçamentos, mas não consegue acompanhar o uso dessas superfícies no Link Tree. A página interna deve mostrar os números do mês corrente com dados do EventHub.

## Critérios de aceite

| ID | Requisito | Task e prova |
|---|---|---|
| R-01 | Cada carga bem-sucedida da página pública de links, inclusive recarga e visita do dono, soma uma abertura. Consultar a lista pública por si só não soma. | T-02 e T-03 · integração e teste de componente |
| R-02 | O mesmo `eh_vid` conta como uma pessoa por espaço e mês, mesmo com recargas e requisições concorrentes. Sem chave válida, a abertura ainda conta. | T-01 a T-03 · integração |
| R-03 | Cada clique em card visível soma para o próprio `kind` e redireciona para o destino que a lista pública usa. Destinos incluem site, mapa, WhatsApp, Instagram, formulário e e-mail. | T-02 e T-03 · integração e navegação |
| R-04 | Abrir o formulário por card, apresentação ou link direto soma uma abertura. Clicar e fechar antes da carga soma apenas o clique. | T-02, T-03 e T-05 · navegador |
| R-05 | Cada proposta do espaço com ação de criação pelo site na janela conta uma vez. Criação pela equipe e histórico anterior à ativação ficam fora. | T-01 · integração |
| R-06 | O mês usa `America/Sao_Paulo`. Aberturas e cliques somam os dias da janela. Pessoas contam as chaves mensais da superfície LINKS. | T-01 · fronteira de dia e mês |
| R-07 | A taxa é envios divididos por aberturas de FORM. Com zero aberturas, o valor fica em branco, inclusive se houver envios. | T-01 e T-04 · integração e componente |
| R-08 | A leitura exige `VIEW_VENUE_SITES` para o espaço consultado. A API rejeita chamadas anônimas e acesso a outro espaço sem permissão. | T-01 · testes negativos |
| R-09 | A página interna tem quatro KPIs acima da lista. Os cards exibem cliques e “Fazer orçamento” reúne cliques, aberturas do formulário e envios. | T-04 e T-05 · componente e navegador |
| R-10 | As tabelas guardam contadores diários e a chave anônima mensal. IP, nome, e-mail e WhatsApp ficam fora das tabelas. | T-01 e T-02 · schema e validação |

## Cenário de referência

Com 120 pessoas no Link Tree, 40 cliques em “Fazer orçamento”, 35 cargas do formulário e 8 propostas pelo site, a taxa exibida é 22,9%. A leitura é 8 envios em 35 aberturas do formulário, que inclui outras entradas além do card.

## Fora de escopo

Abandono, play do tour, mapa fora de card, clique no botão da apresentação, abertura de orçamento pronto, país, aparelho, origem automática, detalhamento por hora, meses anteriores na UI, gráficos, comparação de meses e analytics externo. `trafficSource` continua sendo preenchido pela pessoa.

## Requisitos implícitos e casos de borda

A renderização pública e o formulário devem funcionar se o envio do beacon falhar. A janela parcial precisa ser clara. Números indisponíveis não podem aparecer como zeros. O redirecionamento preserva o acesso ao destino conhecido mesmo se a gravação falhar. Mês inválido, espaço inexistente, kind desconhecido, card oculto e repetição concorrente de chave têm cobertura em [design](03-design.md#contratos-e-falhas).

## Dependências

Migração aditiva, contrato entre backend e frontend e rotas públicas já existentes. As premissas da primeira janela e das URLs próprias estão em [clarificações](02-clarify.md).

## Operacao

- tipo: `spec`
- proxima task: prova da migração no banco autorizado
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `nao executada`
- proxima acao: `fw:review` da entrega, se for pedido
- entrada publica recomendada: `fw:review` + `entrega`
