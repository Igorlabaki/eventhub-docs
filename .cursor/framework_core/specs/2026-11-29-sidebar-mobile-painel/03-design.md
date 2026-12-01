# Design — Sidebar do painel no celular

## Visao geral da solucao

O botao do header passa a abrir um `Sheet` pela esquerda, portal no `body`, com o `SidebarNav` que ja existe. A folha tem altura `dvh`, coluna flex e uma unica regiao rolavel. O desktop nao entra nesse sheet.

Passada transversal:

- architecture: nao. Mesmos componentes, sem fronteira nova e sem ADR.
- database: nao. Nada persistido.
- design: sim. Estados aberto/fechado, hierarquia topo / lista / rodape e alvo de 44px. Sem token novo; cores atuais do painel.
- observability: nao. Nao ha servico novo.
- security: nao. O menu continua atras do layout autenticado.
- patterns/06: nao. Sem idempotencia, retry, fila ou cache.

## Componentes e modulos impactados

- `Header.tsx`: o bloco "Mobile navigation" vira `Sheet` controlado. O botao existente e o gatilho (`asChild`), com `aria-expanded`.
- `SidebarNav.tsx`: com `showOnMobile`, a raiz permanece `flex flex-col h-full min-h-0`. Sai `block`, sai `h-screen`, sai o efeito que grava `document.body.style.overflow`.
- `components/ui/sheet.tsx`: `SheetContent` ganha `hideClose` opcional, default falso, para os outros sheets nao mudarem.
- `SectionedNav.tsx`: sem modelo novo. A rolagem continua em `data-nav-scroll`; Configuracoes continua em `data-nav-settings`.

## Reuso previsto

- `Sheet` de `@radix-ui/react-dialog` para foco, `Esc`, retorno de foco e trava de scroll externa.
- `SectionedNav`, `sidebar-level` e `sidebar-nav-model` sem mudanca de dados.
- classes `scrollbar-eventhub` na lista, como no desktop.

## Contratos e dados

Nenhum. Nao ha API, store nova nem prop de dominio. `showOnMobile` e `onClose` continuam.

## Falhas, casos de borda e invariantes

- invariante: no celular ha um menu so; a copia do `DashboardLayout` segue `hidden md:flex`
- invariante: a regiao rolavel e a unica com `overflow-y-auto`; topo e Configuracoes sao `shrink-0`
- rolar a lista nao chama `onClose`
- desmontar com o sheet aberto solta a trava do Radix; o efeito manual de `overflow` nao volta
- site sem secoes rola no miolo de `SidebarNav`, que tambem precisa de `min-h-0 flex-1 overflow-y-auto`
- cruzar `md` com o sheet aberto fecha o sheet

## Decisoes arquiteturais importantes

- Casca mobile: `Sheet` `side="left"`, overlay `bg-black/30`, painel `flex h-dvh max-h-dvh min-h-0 w-64 max-w-[calc(100vw-3rem)] flex-col overflow-hidden p-0`, com `pt-[env(safe-area-inset-top)]` e `pb-[env(safe-area-inset-bottom)]`. `!bottom-auto` porque o `inset-y-0` do variant `left` nao sai no `tailwind-merge` e, sem isso, `bottom: 0` estica a folha no viewport de layout. Porque o overlay atual nao e dialog e o `100vh` estoura a tela visivel.
- Coluna: `showOnMobile` usa `flex`, nunca `block`. Porque o `tailwind-merge` faz `block` apagar o `flex` da base e a lista deixa de ter altura.
- Um fechar: `hideClose` no `SheetContent`; o botao do header da sidebar fecha. O X absoluto do sheet cobriria esse botao.
- Toque: so na instancia mobile, links e botoes do menu com `min-h-11` e botoes com `min-w-11`. Porque a regra de acessibilidade pede 44px no celular e o desktop ja tem densidade propria.
- Sem deslize para fechar e sem tela cheia. Premissas de [02-clarify.md](02-clarify.md).
- Descartado: so trocar `block` por `flex`. Nao resolve `dvh`, area segura, foco nem o alvo de toque.
- Descartado: adotar `components/ui/sidebar.tsx`. O menu real, as permissoes e as secoes estao em `SidebarNav`.
- Descartado: `h-full` do variant `left` do `Sheet` como unica altura. Ele segue o viewport de layout, o mesmo defeito do `h-screen`.

Cadeia, de fora para dentro:

1. `SheetContent` com `h-dvh`, `min-h-0`, `overflow-hidden`, `p-0`
2. `SidebarNav` `flex h-full min-h-0 flex-col`
3. header `shrink-0` (marca e fechar)
4. miolo `flex min-h-0 flex-1 flex-col overflow-hidden`
5. caminho de volta `shrink-0`
6. lista `min-h-0 flex-1 overflow-y-auto overscroll-y-contain`
7. Configuracoes `shrink-0`, quando o nivel tiver

`overscroll-y-contain` na lista para o gesto nao rolar a pagina atras.

Animacao: a do `Sheet`. No reduced motion, `motion-reduce:animate-none` na folha.

## Riscos e mitigacoes

- risco: a trava do Radix e o `overflow` manual juntos deixam a pagina presa. Mitigacao: apagar o efeito do `SidebarNav`.
- risco: `hideClose` esconder o X de outro sheet. Mitigacao: prop opcional, default falso.
- risco: `min-h-11` vazar para o desktop. Mitigacao: classe so quando `showOnMobile` e verdadeiro.

## Rollout, observabilidade e rollback

Sem flag e sem metrica nova. Rollback e reverter o frontend. Nao ha migracao.

## Estrategia de validacao

- vitest com `renderToStaticMarkup`, no estilo de `SectionedNav.test.tsx`: raiz mobile contem `flex` e `h-dvh` e nao depende de `block`; `data-nav-scroll` segue com `overflow-y-auto`; Configuracoes segue fora dele; item mobile tem `min-h-11`; o markup desktop nao tem `min-h-11`
- browser, viewport estreita (cerca de 390px): abrir, rolar ate o fim, tocar o ultimo item, ver a pagina e o menu fechado; fechar por fundo e por `Esc`; alargar ate `md` e ver so a sidebar de desktop, com a pagina rolando
- `npm test` no frontend. Foco preso e retorno ao gatilho sao prova de browser, porque o vitest nao tem jsdom

## Fontes

- `project/frontend-map.md#Navegacao (sidebar)` e `#Testes`
- `topics/frontend-application.md` (raiz e `sidebar/`)
- `framework-libs/design/rules/09_accessibility.md#Baseline obrigatorio (WCAG AA)` e `#Padroes de componente`
- `framework-libs/design/index.md#Criar ou evoluir componente`
- codigo: `Header.tsx` (menu mobile), `SidebarNav.tsx` (`showOnMobile`), `SectionedNav.tsx` (`data-nav-scroll`, `data-nav-settings`), `components/ui/sheet.tsx`
