# Orçamento comum e seletor de opções para o cliente

## Problema

O refinamento local torna o editor de opções a continuação padrão do formulário. Na publicação com opções, os cartões aparecem dentro da apresentação e substituem blocos comerciais. O usuário quer escolher o fluxo na criação e o cliente deve poder abrir cada alternativa na apresentação completa da `main`.

## Objetivos

Preservar a criação e o link do orçamento comum. Para propostas com alternativas publicadas, oferecer uma página própria de comparação e acesso à apresentação de cada opção.

## User stories ou cenarios principais

A equipe cria um orçamento simples em um clique depois de preencher o formulário. Quando precisa oferecer alternativas, usa a ação ao lado para abrir o editor. O cliente recebe o link, compara os cards, abre o orçamento completo de uma opção e volta para consultar outra.

## Criterios de aceite

| ID | Requisito | Aceite |
|---|---|---|
| R-01 | Duas ações no formulário interno | **Criar orçamento** é a ação principal. **Criar opção** aparece ao lado para quem pode editar opções. As duas usam a validação do formulário. Em tela estreita, podem quebrar de linha mantendo ordem e rótulos. |
| R-02 | Criação comum igual à referência | **Criar orçamento** cria uma proposta e segue para os detalhes administrativos conforme a `main`, incluindo o reset do formulário e a abertura dos detalhes em outra aba. Seu link público abre direto a apresentação completa, com as ações existentes. |
| R-03 | Opções sob demanda | **Criar opção** cria uma proposta base e abre o editor na mesma aba. A Opção 1 herda dados e preço do formulário. Duplicação é opcional. Preservar rascunho, revisão e publicação. |
| R-04 | Página própria para opções publicadas | O link público de um orçamento com opções publicadas abre a lista de cards. Cada card mostra nome, data ou período, horário, convidados, serviços, cortesias e outras condições específicas que existirem na publicação. Estado vazio ou falha tem mensagem e tentativa de recarga. |
| R-05 | Cards sem valores | A lista omite total, preço unitário, subtotal, percentual de desconto e quaisquer valores monetários. Cada card tem a ação **Ver orçamento**, com nome acessível que identifica a opção. |
| R-06 | Apresentação completa por opção | **Ver orçamento** abre uma URL navegável que reproduz a estrutura da `main`: identidade visual, capa ou vídeo, dados do evento, fotos e demais seções aplicáveis, serviços, investimento detalhado e contato. Com três opções de datas, serviços e preços distintos, cada detalhe mostra os dados da opção correta. |
| R-07 | Voltar às opções | No mobile, botão flutuante **Voltar às opções** segue o padrão visual de **Gerenciar orçamento** e respeita área segura e demais ações fixas. No desktop, a ação aparece no topo. O retorno recupera rolagem e foco no card aberto, quando houve navegação pela lista. |
| R-08 | Navegação e escolha distintas | Abrir card, recarregar detalhe ou voltar à lista deixa a escolha pendente. A confirmação existente, quando disponível, aparece no detalhe e exige ação explícita. |
| R-09 | Links e versões compatíveis | Links antigos e links sem publicação continuam no orçamento comum, inclusive enquanto houver só rascunho. O detalhe acessado diretamente resolve a opção na publicação da proposta correta. Para opção retirada ou versão indisponível, oferecer retorno à lista atual. |

## Fora de escopo

Alterações no formulário público de captação, nas regras de preço, na política de credenciais de confirmação e nas etapas posteriores de contrato, pagamento e agenda.

## Requisitos implicitos esperados

A prévia do painel reproduz a navegação lista → detalhe antes da publicação. As imagens e a marca vêm da apresentação da casa. Dados comerciais da alternativa vêm da publicação.

## Casos de erro e borda obrigatorios

Criação com validação inválida, usuário apenas com permissão de criação, permuta, rascunho sem publicação, uma opção publicada, três opções publicadas, link profundo, opção retirada, falha de carregamento e retorno após rolagem no celular.

## Impacto esperado

A equipe decide se precisa de alternativas durante a criação. O cliente consegue comparar informações do evento e consultar preço e composição dentro do orçamento que abriu.

## Areas impactadas

Formulários internos, editor e prévia, rotas públicas, apresentação de orçamento e projeção de opções publicadas.

## Restricoes e cuidados

A opção publicada preserva suas condições comerciais. Ações que gravam na proposta base seguem os fluxos permitidos para cada tipo de link. A credencial vigente mantém o escopo de confirmação.

## Dependencias

[Refinamento anterior](../2026-12-04-refinamento-fluxo-orcamento/00-overview.md) e [ADR de publicação e escolha](../../project/adrs/0003-versoes-e-escolha-no-orcamento.md).

## Mapeamento leve requisito -> task -> prova

[Tarefas e provas](04-tasks.md).

## Perguntas em aberto

[Premissas de implementação](02-clarify.md).

## Operacao

- tipo: spec multi-repo
- proxima task: T-05
- execucao recomendada: na ordem de dependências
- proxima acao: homologar os dois caminhos em ambiente de teste
- entrada publica recomendada: [Visão geral](00-overview.md)
