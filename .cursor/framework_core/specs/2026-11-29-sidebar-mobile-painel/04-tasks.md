# Tasks — Sidebar do painel no celular

## Ordem macro

1. `T-01` monta a folha, a altura e a rolagem
2. `T-02` ajusta o toque e a hierarquia, depois da casca existir

Nao ha paralelo. As duas sao frontend.

## Tasks

### T-01 - Folha mobile com rolagem

- objetivo: abaixo de `md`, o menu abre numa folha com altura da tela visivel e a lista rola ate o fim
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-04`, `R-05`, `R-06`, `R-09`, `R-10`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: `Sheet`, `SidebarNav`, `SectionedNav`
- prompt recomendado: `normal`
- estrategia de teste: markup estatico da casca mobile e da casca desktop; browser na viewport estreita para o gesto
- cenarios obrigatorios:
  - lista longa rola ate o ultimo item e o toque nesse item fecha o menu
  - lista curta nao rola em falso
  - fundo, botao e `Esc` fecham sem navegar
  - rolar a lista nao fecha
  - alargar ate `md` mostra so a sidebar de desktop e a pagina volta a rolar
- definition of done:
  - `Sheet` controlado no header, portal no `body`, um so botao de fechar
  - raiz mobile em coluna flex com `h-dvh` e area segura; sem `block` e sem `h-screen`
  - efeito que grava `overflow` no `body` removido
  - site sem secoes tambem rola no miolo
  - reduced motion sem deslize
  - `hideClose` nao altera os outros sheets

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: prender o scroll da pagina ou empilhar o menu mobile sobre o desktop
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: alvo de 44px, densidade do desktop, rotas, permissoes, secoes
- prova minima desta task: vitest em markup com `flex`, `h-dvh` e `overflow-y-auto` no mobile e sem isso obrigatorio no desktop; no browser a cerca de 390px, abrir o menu do espaco ou do orcamento, rolar ate o ultimo item, tocar nele e ver a pagina com o menu fechado; `Esc` fecha e devolve o foco ao botao; alargar ate `md` deixa so a sidebar de desktop
- criterio de escalada: `normal` se o `Sheet` nao devolver o foco; nao abrir outra spec
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Decisoes arquiteturais importantes`
- libs obrigatorias: `design`
- documentos obrigatorios:
  - `03-design.md#Decisoes arquiteturais importantes`
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `.cursor/framework_global/framework-libs/design/rules/09_accessibility.md#Padroes de componente`
  - `.cursor/framework_core/project/frontend-map.md#Navegacao (sidebar)`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/Header.tsx`; `eventhub-vista-dashboard/src/components/SidebarNav.tsx`; `eventhub-vista-dashboard/src/components/ui/sheet.tsx`
- palavras-chave ou simbolos de busca: `showOnMobile`, `mobileMenuOpen`, `h-screen`, `hideClose`
- testes provaveis: `eventhub-vista-dashboard/src/components/sidebar/SectionedNav.test.tsx`
- nao ler por padrao: `components/ui/sidebar.tsx`, `security`, `database`, `01-spec.md` inteiro

### T-02 - Toque e hierarquia no celular

- objetivo: no menu aberto no celular, cada alvo tem 44px, o caminho de volta fica no topo e Configuracoes fica fora da rolagem
- cobre requisitos: `R-07`, `R-08`, `R-11`
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma
- reusa: a coluna flex de `T-01` e o `data-nav-settings` atual
- prompt recomendado: `smart`
- estrategia de teste: markup estatico comparando mobile e desktop; browser conferindo o item atual e o rodape
- cenarios obrigatorios:
  - item e botao de fechar com pelo menos 44px so no mobile
  - desktop sem `min-h-11` novo
  - caminho de volta visivel sem rolar; lista rola no meio; Configuracoes visivel no nivel que ja a tem
  - item sem permissao continua oculto e a bolinha de nao lidas continua
- definition of done:
  - classes de toque apenas com `showOnMobile`
  - topo `shrink-0`, lista `flex-1 overflow-y-auto`, Configuracoes `shrink-0`
  - nenhum destino ou rotulo de item alterado

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: aumentar a densidade do desktop ou esconder Configuracoes dentro da rolagem
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: trocar o `Sheet`, rotas, permissoes, texto das secoes
- prova minima desta task: vitest mostra `min-h-11` no markup mobile e nao no desktop; `data-nav-settings` permanece fora de `data-nav-scroll`; no browser o item atual continua marcado e Configuracoes aparece sem rolar a lista
- criterio de escalada: `normal` se o alvo de 44px exigir refazer o `Sheet`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Decisoes arquiteturais importantes`
- libs obrigatorias: `design`
- documentos obrigatorios:
  - `03-design.md#Decisoes arquiteturais importantes`
  - `.cursor/framework_global/framework-libs/design/rules/09_accessibility.md#Baseline obrigatorio (WCAG AA)`
  - `eventhub-vista-dashboard/src/components/sidebar/SectionedNav.tsx` no bloco `data-nav-scroll`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/SidebarNav.tsx`; `eventhub-vista-dashboard/src/components/venue/VenueNav.tsx`
- palavras-chave ou simbolos de busca: `showOnMobile`, `data-nav-settings`, `min-h-11`, `isCollapsed`
- testes provaveis: `eventhub-vista-dashboard/src/components/sidebar/SectionedNav.test.tsx`
- nao ler por padrao: `components/ui/sidebar.tsx`, `security`, `database`, `04-tasks.md` alem desta task
