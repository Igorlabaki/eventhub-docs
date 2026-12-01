# State — Sidebar do painel no celular

## Snapshot

- status: `T-01` e `T-02` no codigo; prova de browser pendente
- ultima task concluida: `T-02`
- task em andamento: nenhuma
- proxima task exata: nenhuma; falta o menu no celular logado
- prova mais recente: vitest 9 (`sidebar-mobile-shell` 2 + `SectionedNav` 7)

## Delta da ultima task

- mudou: folha `Sheet` a esquerda, coluna flex, `h-dvh`, `!bottom-auto`, area segura, sem trava manual no `body`; alvo `min-h-11` so no mobile; Configuracoes segue fora da rolagem
- ficou pendente: abrir, rolar, `Esc` e alargar ate `md` no browser
- lacunas de prova: `http://localhost:8080/dashboard` caiu em `/login`; sem sessao

## Decisoes recentes

- `!bottom-auto` porque o `tailwind-merge` nao tira o `inset-y-0` do `Sheet`
- portal do Radix nao aparece no `renderToStaticMarkup`; a prova da classe ficou no `cn()`

## Riscos ou bloqueios

- nenhum bloqueio de codigo
- risco: o gesto real no aparelho ainda nao foi visto

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote executado; nao esta pronto para producao enquanto o browser nao passar do login
- bloqueantes: nenhum
- achados: o menu mobile abre pelo `Sheet` do header; a sidebar de desktop continua `hidden md:flex`
