# Spec — Dashboard de Administrador Geral

## Problema e objetivo

O responsável pelo EventHub precisa consultar quantos espaços e contas existem na plataforma e conferir quais estão cadastrados em uma tela interna de leitura.

## Fora de escopo

Estatísticas de uso dos espaços, propostas, eventos, gráficos e edição de cadastros. Clientes, planos e assinaturas ficam para uma possível fase comercial.

## Critérios de aceitação

| ID | Resultado verificável | Task e prova |
|---|---|---|
| R-01 | O card de espaços conta uma vez cada `Venue.id`, em todas as organizações. | T-02, teste de integração |
| R-02 | A lista mostra nome do espaço, organização e data de cadastro, com busca parcial por espaço ou organização. | T-02 e T-03, integração e interface |
| R-03 | O card de usuários conta cada `User.id` uma vez, incluindo contas sem vínculo. | T-02, teste de integração |
| R-04 | A lista mostra nome de usuário, e-mail e data comprovada, ou “Indisponível”. A busca aceita trecho do nome ou e-mail. | T-02 e T-03, integração e interface |
| R-05 | A busca ignora diferenças de maiúsculas e minúsculas, altera apenas a lista correspondente e resetar a busca restaura a listagem geral. | T-02 e T-03, integração e interface |
| R-06 | Durante a carga aparece uma indicação de carregamento. Base vazia exibe zero. Busca sem correspondência mantém o total. Falha oferece nova tentativa e nunca é tratada como total zero. | T-03, interface |
| R-07 | As operações de leitura respondem 401 sem autenticação e 403 para conta autenticada sem autorização global, inclusive com permissões locais. Nenhum dado de cadastro é retornado nesses casos. | T-01 e T-02, revisão e teste HTTP |
| R-08 | Somente o admin geral vê a entrada de navegação e consegue abrir a tela. A API retorna apenas os campos necessários à consulta. | T-02 e T-03, HTTP e interface |

## Restrições e dependências

O contrato é de leitura. A autorização global segue o [ADR 0002](../../project/adrs/0002-acesso-global-admin-dashboard.md). O acesso a e-mails exige seleção explícita de campos e exclusão de dados pessoais dos logs de busca.

## Operacao

- tipo: `spec`
- proxima task: finalizar a verificação integrada de `T-03`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: verificar a entrega
- entrada publica recomendada: `fw:review` em modo entrega após verificar a interface
