# Enquete de opções do evento

## Problema

O cliente precisa saber qual alternativa os convidados preferem antes de decidir pelo orçamento.

## Objetivos

Permitir ao responsável pelo orçamento abrir uma enquete, compartilhar a votação no grupo e acompanhar o resultado. A decisão comercial continua sendo feita por meio da confirmação existente.

## User stories ou cenarios principais

O cliente escolhe duas ou mais alternativas na lista, envia o link da enquete ao grupo, acompanha a contagem e usa **Escolher esta opção** no orçamento quando estiver pronto para confirmar.

## Criterios de aceite

| ID | Requisito | Aceite |
|---|---|---|
| R-01 | Criar pela lista | O responsável pelo orçamento vê **Criar enquete** quando há pelo menos duas opções publicadas e a escolha ainda está pendente. Seleciona duas ou mais da mesma publicação, vê a pergunta padrão e pode definir um prazo futuro. |
| R-02 | Compartilhar votação | Ao criar a enquete, o responsável escolhe **Com preços** ou **Sem preços**. O link abre a votação com nome da opção, período, convidados, serviços e cortesias. Em **Com preços**, cada card mostra o total publicado da opção. Em **Sem preços**, a página e sua resposta pública omitem os valores. Os dois formatos preservam os dados pessoais e a credencial de confirmação. |
| R-03 | Votar e trocar | A pessoa toca no card para registrar o voto, sem cadastro. A tela destaca o card após o registro. Enquanto a enquete estiver aberta, tocar em outro card substitui o voto do mesmo navegador. |
| R-04 | Acompanhar e encerrar | Pela lista do orçamento, o responsável vê contagem, total de votos, prazo e estado. Pode copiar novamente o link e encerrar a votação. Empate e ausência de votos são apresentados como tais. |
| R-05 | Respeitar prazo e versão | O servidor recusa voto após o encerramento, fora do prazo ou para opção de outra publicação. Uma republicação encerra a enquete antiga com seus resultados de referência. A tela permite ver que ela encerrou e criar outra na revisão atual. |
| R-06 | Manter a escolha explícita | Votar, liderar a contagem ou encerrar a enquete deixa o orçamento pendente. Só a confirmação em **Escolher esta opção** registra a escolha comercial e produz o destaque **Escolhida pelo cliente** no painel. |
| R-07 | Acesso e isolamento | O link de consulta do orçamento não autoriza gerenciar a enquete. O link de votação é restrito aos dados necessários para votar. Testar tentativas sem autorização, de outro orçamento ou com opção inválida. |

## Fora de escopo

Convites nominativos, autenticação de convidados, voto ponderado, lembretes automáticos e novos canais de notificação.

## Requisitos implicitos esperados

A navegação funciona em celular e desktop, inclusive pelo navegador aberto no WhatsApp. O painel continua usando o fluxo comercial de escolha existente.

## Casos de erro e borda obrigatorios

Publicação com uma única opção, link inválido, prazo passado, votação encerrada, empate, nenhum voto, troca de voto, dois envios simultâneos e republicação durante a votação.

## Impacto esperado

O responsável pelo evento reúne preferências do grupo antes da confirmação comercial.

## Areas impactadas

Lista pública de opções, página de votação, API e persistência da enquete, autorização e resumo dos votos.

## Restricoes e cuidados

A enquete expõe um link próprio. O servidor valida prazo, estado, publicação e pertencimento da opção. A contagem representa votos por navegador, com a limitação descrita nas premissas.

## Dependencias

[Seletor público](../2026-12-05-seletor-publico-opcoes-orcamento/00-overview.md) e [Ações do cliente e escolha](../2026-12-05-acoes-e-escolha-do-cliente/00-overview.md).

## Mapeamento leve requisito -> task -> prova

[Tarefas e provas](04-tasks.md).

## Perguntas em aberto

[Premissas da primeira versão](02-clarify.md).

## Operacao

- tipo: spec multi-repo
- proxima task: T-04
- execucao recomendada: na ordem de dependências
- proxima acao: modelar persistência e validar a autorização da enquete
- entrada publica recomendada: [Visão geral](00-overview.md)
