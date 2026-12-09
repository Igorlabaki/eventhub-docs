# Design técnico

## Composição

- `VenueServices` mantém a rota e o layout. `ServiceSection` mantém `AnimatedFormSwitcher` e `ServiceForm`. A visão de catálogo reúne container de filtros, KPIs, contador e grade, nesta ordem.
- Referenciar `VenueBudgets` para o container e `ContactListSummaryCards` para o alinhamento, tipografia, bordas e espaçamento dos KPIs. Usar os componentes Radix/shadcn já adotados para o menu e os controles.
- Manter `useServiceStore` como origem do catálogo. Derivar contagens e resultados dos mesmos registros do espaço ativo. Reaproveitar `useListFilterState` e a chave da lista de Serviços para manter o estado por rota durante a navegação, conforme a spec de filtros persistentes.
- Consumir `name`, `price`, `pricingType` e `imageUrl` do contrato atual. Reutilizar `serviceUnitLabel`. Manter o diálogo de confirmação, o upload e as mutações atuais.
- Na troca de espaço, vincular o resultado à solicitação ativa. Diferenciar carregamento, falha e sucesso vazio. A solicitação mais recente determina o catálogo exibido.

## Passada transversal

- Arquitetura — não muda fronteiras. A entrega pertence ao frontend.
- Banco — reutiliza registros existentes. Nenhuma migração.
- Design — usa tokens locais, grade responsiva, estados explícitos e foco visível.
- Observabilidade — usar feedback de erro existente e verificar estados no navegador antes da publicação. O pacote não introduz telemetria.
- Segurança — preservar guards e permissão de edição existentes. O escopo de visualização continua ligado ao espaço selecionado.
- Concorrência — ignorar respostas antigas na troca de espaço e prevenir confirmação duplicada da exclusão.

## Validação e reversão

Validar filtros, KPIs e preços com Vitest. Conferir layout, ações e estados no navegador em celular, tablet e desktop. Rodar build e lint do frontend conforme a rotina do repositório. Publicar pelo fluxo normal do frontend. A reversão usa o revert da mudança de interface.

## Referências

Mapa de frontend, tópicos de frontend, preços e KPIs, direção de design do produto e libs `react` e `design`. Referência de estado: [Filtro persistente nas listas](../2026-11-30-filtro-persistente-nas-listas/01-spec.md).
