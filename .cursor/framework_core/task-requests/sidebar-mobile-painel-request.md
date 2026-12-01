# Solicitacao da Tarefa

## Nome sugerido da tarefa

Sidebar do painel otimizada para celular

## Resumo da solicitacao

No celular, o menu do painel nao rola e nao cabe na tela visivel. A versao mobile passa a ser um menu feito para o dedo: lista que chega no ultimo item, toque confortavel e fechar ao escolher a pagina. O desktop permanece como esta.

## Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: mudar rota ou permissao de um item, ou quebrar o scroll e o recolhimento que ja funcionam no desktop
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: sidebar do desktop, rotas, permissoes, texto e ordem das secoes, paginas publicas, backend e schema
- prova minima desta execucao: em viewport de celular, abrir o menu pelo botao do header numa lista longa (espaco ou orcamento), rolar ate o ultimo item, tocar nele, a pagina abre e o menu fecha; o ultimo item nao fica atras da barra do navegador nem do indicador de inicio; no desktop a sidebar continua rolando e recolhendo
- criterio de escalada: ja e `spec`; o pedido redesenha o fluxo do menu no celular e nao cabe num ajuste de classe
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/components/SidebarNav.tsx` no ramo `showOnMobile` e `eventhub-vista-dashboard/src/components/Header.tsx` no bloco do menu mobile
- libs obrigatorias: `react`, `design`; flag `patterns` porque o formato do menu no celular (folha, rolagem, fechar) e decisao de estrutura. `security`, `database` e `observability` nao se aplicam
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/project/active-libs.md#Leituras por frente`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
  - `.cursor/framework_core/project/frontend-map.md#Componentes e dados`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/sidebar/SectionedNav.tsx`; `eventhub-vista-dashboard/src/components/DashboardLayout.tsx`
- palavras-chave ou simbolos de busca: `showOnMobile`, `mobileMenuOpen`, `data-nav-scroll`, `h-screen`
- testes provaveis: `eventhub-vista-dashboard/src/components/sidebar/SectionedNav.test.tsx`
- nao ler por padrao: `security`, `database`, `topics/`, backend e schema

## Contexto informado na entrada

Pedido em chat: o scroll da sidebar no celular nao funciona, e a versao mobile deve ser otimizada para o aparelho, com UX e UI pensadas para quem usa o dedo.

No codigo, o botao do header abre um overlay com `SidebarNav` em `showOnMobile`. Nesse ramo a classe `block` substitui `flex`, a coluna que limita a altura some e a lista com `overflow-y-auto` nao vira area rolavel. Com o menu aberto o `body` fica com `overflow: hidden`. A raiz usa `h-screen` (`100vh`), maior que a area visivel em varios celulares. O botao de recolher so aparece a partir de `md`. Configuracoes fica fora da lista rolavel.

## Problema atual

No celular a pessoa abre o menu e nao alcanca os itens de baixo. O menu e o bloco do desktop colocado num overlay, sem altura rolavel e sem respeitar a tela visivel.

## Objetivo da mudanca

No celular, a pessoa abre o menu, percorre todos os itens do nivel atual com o dedo e entra na pagina, com o menu fechado e o conteudo livre.

## Escopo inicial percebido

Apresentacao do menu do painel so no celular. Mesmos itens, secoes, permissoes e destinos. Desktop intocado.

## Itens incluidos neste request

- menu do celular com a altura da tela visivel e lista que rola ate o ultimo item
- toque confortavel, item atual reconhecivel, e fechar ao tocar no item, no fundo escuro ou no botao de fechar
- area segura do aparelho: o ultimo item e o botao de fechar nao ficam atras da barra do navegador nem do indicador de inicio
- niveis que ja usam a sidebar: organizacao, espaco, orcamento e site
- no desktop, scroll, recolhimento e secoes continuam como estao

## Requisitos implicitos ja visiveis

- cada item continua na rota e na permissao que ja tem
- as secoes e a bolinha de nao lidas continuam
- no celular o menu fica sempre com rotulo; recolher continua so no desktop
- o caminho de volta (organizacao, espaco) continua separado da lista de paginas
- Configuracoes continua visivel sem entrar na rolagem da lista
- ao fechar o menu, o scroll da pagina volta

## Casos de erro e borda ja percebidos

- lista curta: o menu nao rola a toa e nao deixa um vazio no lugar da lista
- lista longa: o ultimo item e Configuracoes continuam alcancaveis
- girar o aparelho: o menu continua dentro da tela visivel
- toque no fundo escuro fecha; toque na lista rola e nao fecha o menu
- o menu fixo do layout continua oculto no celular; nao aparecem dois menus

## Dependencias

- a sidebar por secoes e a abertura pelo botao do header ja existem

## Restricoes e cuidados

- nao redesenhar a sidebar do desktop
- nao criar rota nem mudar o destino de um item
- nao alterar pagina publica
- nao inventar item de menu

## Perguntas em aberto

- O menu ocupa a tela inteira ou deixa uma faixa do fundo para fechar? Premissa: folha pela esquerda, com fundo escuro tocavel e largura bastante para o rotulo; so vira tela cheia se a faixa de fechar nao couber.
- Da para deslizar o menu para fechar? Premissa: nao nesta versao, se o gesto competir com a rolagem da lista; fechar por item, fundo e botao.
- O caminho de volta fica fixo no topo enquanto a lista rola? Premissa: sim.
- Configuracoes fica fixa no rodape no celular? Premissa: sim, fora da lista rolavel, como no desktop.

## Prioridade sugerida

Alta. No celular o menu longo do espaco e do orcamento nao e utilizavel.

## Faixa sugerida para task workflow

- `C` — redesenho do fluxo do menu no celular, com interacao propria (folha, rolagem, fechar, area segura)
- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- `B` = executar com `tasking/task-workflow-prompt-normal.md`
- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: e uma jornada de navegacao no celular, nao um ajuste de classe. O conserto isolado do scroll nao cobre o pedido de versao mobile.

## Sugestao de slug da spec

- `framework_core/specs/sidebar-mobile-painel/`

## Sugestao de nome do arquivo

- `sidebar-mobile-painel-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-11-29-sidebar-mobile-painel/`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `nao se aplica`
