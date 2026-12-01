# Clarify — Sidebar do painel no celular

## Perguntas criticas

- A folha ocupa a tela inteira? Premissa: nao. Largura `w-64`, no maximo `calc(100vw - 3rem)`, para sobrar pelo menos 48px de fundo tocavel. Risco se errada: quem queria tela cheia ainda ve uma faixa do painel atras.
- Da para deslizar para fechar? Premissa: nao. O gesto compete com a rolagem da lista. Risco se errada: falta um gesto que alguns celulares ensinam; fundo, botao e `Esc` continuam fechando.
- O escurecimento muda? Premissa: permanece `bg-black/30`, como o overlay atual. Risco se errada: o fundo fica mais claro que um modal padrao do `Sheet` (`bg-black/80`).
- O alvo de 44px vale no desktop? Premissa: nao. So na instancia com `showOnMobile`. Risco se errada: a coluna de desktop fica mais alta.
- O X padrao do `Sheet` aparece? Premissa: nao. Um unico fechar, o botao que o header da sidebar ja tem. Risco se errada: dois fechar no canto.

## Respostas confirmadas

- O defeito esta no ramo `showOnMobile` de `SidebarNav`: `block` vence `flex` no `tailwind-merge`, o `body` recebe `overflow: hidden` e a raiz e `h-screen`.
- O painel nao usa `components/ui/sidebar.tsx`. O menu e `SidebarNav` dentro de `DashboardLayout` e, no celular, de novo dentro de `Header`.
- Organizacao, espaco e orcamento usam `SectionedNav`. Configuracoes fica em `data-nav-settings`, fora de `data-nav-scroll`. Site da venue e da organizacao nao usam secoes; a rolagem deles esta no miolo de `SidebarNav`.
- O corte mobile/desktop ja e o breakpoint `md`. O botao de recolher so existe de `md` para cima.
- Vitest de componente usa `renderToStaticMarkup`, sem jsdom.

## Requisitos implicitos confirmados

- destino, permissao, secao e bolinha de nao lidas nao mudam
- o caminho de volta continua separado da lista
- ao fechar, o scroll da pagina volta
- modal: foco entra, fica preso, volta ao gatilho, `Esc` fecha (`design/rules/09_accessibility.md#Padroes de componente`)

## Premissas assumidas

- a folha reutiliza `Sheet` (`side="left"`) em vez de um overlay manual, porque o Radix ja prende o foco, fecha com `Esc`, devolve o foco e trava o scroll de fora sem impedir o de dentro
- `h-dvh` no painel; `h-full` sozinho do `Sheet` acompanha o viewport de layout e repete o problema do `100vh`
- animacao de entrada e a do `Sheet`; com `prefers-reduced-motion`, a folha aparece sem deslizar

## Perguntas de erro e borda ainda abertas

- Nenhuma em aberto alem das premissas acima. Girar o aparelho e cruzar `md` com o menu aberto entram em `R-10` com a premissa de fechar o overlay e soltar o scroll.

## Itens bloqueantes

- nenhum

## O que pode seguir mesmo com lacunas

- `T-01` e `T-02` seguem pelas premissas. Nao ha pergunta que impeça a execucao.
