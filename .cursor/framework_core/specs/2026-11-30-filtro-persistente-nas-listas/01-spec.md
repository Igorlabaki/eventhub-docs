# Spec — Segurar o filtro ao voltar para a lista

## Problema

Toda lista guarda o filtro em `useState`. Entrar num item, voltar pelo menu ou pelo navegador, ou a lista remontar num skeleton, cria a tela de novo com os campos vazios. A pessoa configura o filtro outra vez.

## Objetivos

Na mesma aba, sem recarregar, voltar para qualquer lista com filtro devolve o filtro que estava aplicado. Limpar um campo continua limpando a lista.

## Fora de escopo

- campos de formulario (nome, e-mail, desconto e o restante do rascunho)
- mes e ano da visao geral do espaco
- filtros dos cards de relatorio
- aba `?aba=` de configuracoes do espaco
- gravar o filtro na URL, em `sessionStorage`, em `localStorage` ou com `persist` do Zustand
- sobreviver a um reload da pagina
- API, banco e o criterio que o servidor usa para filtrar

## User stories ou cenarios principais

- Na lista de orcamentos, a pessoa filtra por status, dia, valor ou nome/WhatsApp, abre um orcamento e volta pelo menu ou pelo historico com o mesmo filtro e a mesma pagina.
- Numa lista que usa `FilterList`, a pessoa busca, entra no item e volta com o texto no campo.
- A pessoa apaga a busca e a lista deixa de estar filtrada por aquele texto.
- A pessoa recarrega a aba e a lista volta ao filtro inicial da tela.

## Criterios de aceite

- `R-01`: o filtro fica num store Zustand `create` puro, sem `persist`, chave `pathname` + `listId`; nao usa `sessionStorage` nem `localStorage`
- `R-02`: `FilterList` mostra de novo a busca depois de desmontar, inclusive quando um skeleton toma o lugar da lista
- `R-03`: orcamentos restaura mes, ano, dia, status, criado ha, nome, WhatsApp, minimo, maximo, pagina e ordenacao
- `R-04`: eventos restaura mes, ano, dia, busca, piso de valor, pagina e ordenacao
- `R-05`: limpar um campo grava o vazio e a lista fica sem esse recorte
- `R-06`: trocar o mes em orcamentos continua zerando a faixa de valor
- `R-07`: duas listas no mesmo `pathname` nao compartilham filtro
- `R-08`: outro espaco ou outra organizacao, com outro `pathname`, nao herda o filtro
- `R-09`: reidratar nao volta a pagina para 1 se o valor commitado nao mudou
- `R-10`: nome e WhatsApp do filtro nao sao escritos em storage do browser nem em log
- `R-11`: as barras proprias e os widgets de busca listados em `03-design.md#Inventario` restauram o filtro
- `R-12`: formulario, visao geral e cards de relatorio continuam sem esse armazenamento
- `R-13`: reload da aba zera o filtro e a lista nasce no padrao da tela

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: nenhum; o filtro nao atravessa aba, usuario nem espaco porque a chave leva o `pathname`
- erros e mensagens esperadas: nenhuma mensagem nova; valor de faixa ainda invalido nao vira filtro aplicado
- observabilidade minima: nenhuma; a prova e o vitest e o comportamento na tela
- concorrencia, idempotencia ou retry: nao se aplica; nao ha request novo
- rollout, fallback ou degradacao: sai com o frontend; rollback e reverter o uso do store

## Casos de erro e borda obrigatorios

- caso: duas listas montadas no mesmo caminho (abas Clausulas e Contratos)
  impacto: uma busca pisa na outra
  cobertura esperada: `R-07` em `T-01` e `listId` distinto em `T-02`
- caso: a reidratacao dispara o efeito que zera a pagina
  impacto: a pessoa volta no filtro certo, na pagina 1
  cobertura esperada: `R-09` em `T-03`
- caso: troca de mes em orcamentos
  impacto: a faixa de valor precisa continuar sendo zerada de proposito
  cobertura esperada: `R-06` em `T-03`
- caso: snapshot antigo sem um campo novo
  impacto: o campo novo usa o default e o resto restaurado permanece
  cobertura esperada: `T-01`
- caso: reload
  impacto: o filtro some; isso e o limite aceito, nao defeito
  cobertura esperada: `R-13` em `T-01`

## Impacto esperado

So o frontend. A primeira leitura da lista, ao voltar, usa o filtro restaurado. Nao ha contrato novo com a API.

## Areas impactadas

`eventhub-vista-dashboard`: store novo, `FilterList` e as barras de filtro ja existentes. Inventario em `03-design.md#Inventario`.

## Restricoes e cuidados

- nao criar terceira abordagem de estado; o store e Zustand `create` puro, o mesmo jeito dos stores atuais
- leitura remota continua no React Query ou no store de dominio que ja busca; este store so guarda o recorte da tela
- a URL continua reservada a `id`, `action` e `aba`

## Dependencias

As listas e os filtros ja existem. `T-02` a `T-05` dependem de `T-01`.

## Mapeamento leve requisito -> task -> prova

- `R-01`, `R-07`, `R-08`, `R-10`, `R-13` -> `T-01` -> unitario
- `R-02`, `R-05` -> `T-02` -> unitario
- `R-03`, `R-04`, `R-06`, `R-09` -> `T-03` -> unitario
- `R-11`, `R-12` -> `T-04`, `T-05` -> unitario

## Perguntas em aberto

Nenhuma bloqueante. Premissas de aba e de reload estao em `02-clarify.md#Premissas assumidas`.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `smart`
- repo-local: `nao se aplica`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
