# Requisitos

## Problema

A tabela atual dá pouco destaque à foto e oferece apenas busca por nome. A tela precisa facilitar a consulta de serviços e usar os padrões visuais já presentes no painel.

## Objetivos

Facilitar a leitura do nome, preço, cobrança e foto. Permitir localizar serviços com filtros combináveis e mostrar um resumo do catálogo do espaço.

## Fora de escopo

API, banco, regras de preço, orçamentos e páginas públicas. Categorias, ícones por nome de serviço e novas permissões.

## Cenários principais

Quem consulta o catálogo encontra um serviço pelo nome ou pela cobrança. Quem gerencia o catálogo cria, edita e exclui pelo fluxo já existente.

## Critérios de aceite

`R-01`, `R-02` e `R-03` foram substituídos por [KPIs do serviço contratado](../2026-12-06-kpis-servico-contratado/01-spec.md). A homologação desta spec não recoloca os três filtros nem os cards de preço fixo e por hora.

- `R-01` — Um container branco reúne busca e **Novo Serviço** acima do divisor. Abaixo ficam **Tipo de cobrança**, **Foto** e **Ordenar por**, com os mesmos controles arredondados de Orçamentos.
- `R-02` — Busca por nome ignora caixa, acentos e espaços nas extremidades da consulta. Combina com cobrança (Todos, Preço fixo, Por hora, Por pessoa) e foto (Todas, Com foto, Sem foto). Ordenação por nome, A–Z por padrão e Z–A como opção. O contador acompanha o resultado. **Limpar filtros** limpa busca, cobrança e foto e preserva a ordenação.
- `R-03` — Abaixo dos filtros, os KPIs seguem Contatos. Exibem total cadastrado, preço fixo e por hora do espaço inteiro. Em um catálogo com três fixos e um por hora, mostram 4 / 3 / 1. Serviços por pessoa entram no total. Tipo ausente conta como fixo. Filtrar por hora e com foto nesse exemplo, quando o único serviço por hora tem foto, mostra um resultado e mantém os KPIs.
- `R-04` — Cada card exibe nome, tipo e preço com a unidade adequada. Só há miniatura quando existe imagem utilizável. Sem foto ou com falha ao exibi-la, o nome começa na margem do card, sem ícone ou espaço reservado. A grade usa até quatro colunas e uma no celular, com foco visível, controles acessíveis por teclado e sem rolagem horizontal.
- `R-05` — Consultar exige `VIEW_VENUE_SERVICES`. Somente quem tem `EDIT_VENUE_SERVICES` vê **Novo Serviço** e o menu **Editar / Excluir**. Manter formulário, confirmação, feedback e preços formatados pelo projeto. Após sucesso, atualizar cards, contador e KPIs a partir do catálogo atualizado.
- `R-06` — Carga inicial ou troca de espaço mostra skeleton. Falha de consulta oferece nova tentativa e não aparece como catálogo vazio. Catálogo vazio oferece **Novo Serviço** para quem pode cadastrar. Busca sem resultados oferece **Limpar filtros**. Nenhuma resposta atrasada de outro espaço pode aparecer na tela atual.

## Requisitos implícitos e casos de borda

- Preservar o retorno da edição ao catálogo com os filtros e a ordenação da lista.
- Cadastro legado sem cobrança explícita deve aparecer de forma coerente no card, no filtro e no KPI.
- O filtro de foto usa a presença de URL cadastrada. A falha de renderização da imagem afeta somente o card.
- Cancelamento ou falha de exclusão mantém o card. Proteger o diálogo contra submissão repetida enquanto a operação está pendente.

## Áreas, dependências e impacto

Rota `/venue/:id/services` do frontend, componentes locais e store de serviços. Depende do contrato de catálogo atual e das permissões existentes. A UI reaproveita os componentes, tokens e mensagens do painel.

## Mapeamento requisito → task → prova

- `R-01` a `R-03` → `T-01` → teste unitário dos filtros e KPIs, mais conferência visual.
- `R-04` a `R-06` → `T-02` → validação integrada do catálogo e dos fluxos existentes, mais verificação em navegador.

## Operação

- Tipo: `spec`
- Próxima task: `T-01`
- Execução recomendada: `normal`
- Repo-local: não se aplica, frente única
- Review pré-implementação: pendente
- Próxima ação: revisar spec com `fw:review`
