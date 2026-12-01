# Spec — Sidebar do painel no celular

## Problema

Abaixo de `md`, o botao do header abre o mesmo `SidebarNav` do desktop dentro de um overlay. A classe `block` substitui `flex`, a lista nao ganha altura limitada e o `body` fica com `overflow: hidden`. A raiz usa `h-screen` (`100vh`), maior que a area visivel em varios celulares. A pessoa nao alcanca os itens de baixo.

## Objetivos

No celular, abrir o menu, percorrer todos os itens do nivel atual com o dedo e entrar na pagina, com o menu fechado. O desktop continua rolando e recolhendo como hoje.

## Fora de escopo

- sidebar do desktop, inclusive o modo recolhido
- rotas, permissoes, texto, ordem e secoes dos itens
- paginas publicas
- backend, schema e observabilidade de servidor
- gesto de deslizar para fechar
- migrar o painel para `components/ui/sidebar.tsx`

## User stories ou cenarios principais

- No celular, dentro do espaco ou do orcamento, a pessoa abre o menu, rola ate o ultimo item e entra nele.
- A pessoa fecha o menu tocando no fundo, no botao de fechar ou em `Esc`, sem trocar de pagina.
- No desktop, a sidebar permanece a coluna fixa, com scroll e recolhimento atuais.

## Criterios de aceite

- `R-01`: abaixo de `md`, o botao do header abre uma folha pela esquerda sobre um fundo escuro; a sidebar do `DashboardLayout` continua oculta
- `R-02`: numa lista mais alta que a tela, o dedo rola ate o ultimo item do nivel
- `R-03`: a folha usa a altura da tela visivel (`dvh`), nao `100vh`
- `R-04`: o ultimo item e o botao de fechar nao ficam atras da barra do navegador nem do indicador de inicio
- `R-05`: tocar um item navega e fecha o menu; o scroll da pagina volta
- `R-06`: fundo, botao de fechar e `Esc` fecham sem navegar; o foco volta ao botao que abriu
- `R-07`: cada alvo do menu aberto no celular tem no minimo 44x44; a densidade do desktop nao muda
- `R-08`: o caminho de volta fica fixo no topo, a lista de secoes rola, e Configuracoes fica visivel fora dessa rolagem quando o nivel ja a tem
- `R-09`: lista curta nao ganha rolagem vazia nem um buraco no lugar dos itens
- `R-10`: so um menu aparece no celular; alargar a janela ate `md` nao deixa o overlay aberto por cima da sidebar de desktop nem o scroll da pagina travado
- `R-11`: destino, permissao, secao e bolinha de nao lidas de cada item continuam os atuais

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: o menu segue no layout autenticado; nao nasce superficie publica
- erros e mensagens esperadas: nivel ainda carregando continua mostrando o que o menu mostra hoje
- observabilidade minima: nenhuma; nao ha servico novo
- concorrencia, idempotencia ou retry: nao se aplica
- rollout, fallback ou degradacao: sai no frontend, sem flag; rollback e reverter o front

## Casos de erro e borda obrigatorios

- caso: lista mais alta que a tela
  impacto: itens de baixo inacessiveis, que e o defeito atual
  cobertura esperada: `R-02` em `T-01`, prova no browser
- caso: lista mais curta que a tela
  impacto: rolagem fantasma ou vazio
  cobertura esperada: `R-09` em `T-01`
- caso: o menu desmonta aberto
  impacto: a pagina fica sem scroll
  cobertura esperada: `R-05` e `R-10` em `T-01`
- caso: toque que rola a lista
  impacto: o menu fecharia no meio do gesto
  cobertura esperada: `R-02` em `T-01`; rolar nao fecha
- caso: dois botoes de fechar
  impacto: o X do `Sheet` cobre o botao que o header ja tem
  cobertura esperada: `R-06` em `T-01`
- caso: site da venue ou da organizacao, sem secoes
  impacto: a lista desse nivel tambem precisa rolar
  cobertura esperada: `R-02` em `T-01`

## Impacto esperado

Quem usa o painel no celular passa a alcançar o menu inteiro. Desktop, rotas e permissoes nao mudam.

## Areas impactadas

- `eventhub-vista-dashboard`: `Header`, `SidebarNav`, `SectionedNav` e o `Sheet` em `components/ui/sheet.tsx`
- `DashboardLayout` so como dono da sidebar de desktop, que permanece `hidden` abaixo de `md`

## Restricoes e cuidados

- nao usar `components/ui/sidebar.tsx`; o painel usa `SidebarNav` (`project/frontend-map.md#Navegacao (sidebar)`)
- testes de componente sao `renderToStaticMarkup`, sem jsdom (`project/frontend-map.md#Testes`)
- alvo de toque e modal seguem `framework-libs/design/rules/09_accessibility.md`

## Dependencias

- secoes, rodape de Configuracoes e abertura pelo header ja existem

## Mapeamento leve requisito -> task -> prova

- `R-01` a `R-06`, `R-09`, `R-10` -> `T-01` -> markup no vitest e browser em viewport estreita
- `R-07`, `R-08`, `R-11` -> `T-02` -> markup no vitest e browser
- `R-02` e `R-04` no aparelho real ficam na prova de browser de `T-01`; o vitest nao simula toque

## Perguntas em aberto

Ver [02-clarify.md](02-clarify.md). Nenhuma bloqueia `T-01`.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `nao se aplica`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
