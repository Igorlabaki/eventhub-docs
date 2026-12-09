# Cardápios, artes e cobrança por serviço no orçamento

- Data: 2026-12-05
- Frentes: `backend`, `frontend`
- Estado: implementada no código, com migrations aplicadas na main. Aguardando homologação da jornada com a aplicação e o S3. Ver [estado](05-state.md).
- Origem: análise do cadastro, da negociação e da apresentação pública no EventHub

A equipe cadastra um buffet ou open bar uma vez, personaliza uma cópia por orçamento ou opção, negocia as quantidades e publica exatamente o que o cliente verá. Depois do aceite, a ficha do evento consulta a versão contratada.

[Requisitos](01-spec.md) · [Decisões](02-clarify.md) · [Design e contratos](03-design.md) · [Tarefas e aceite](04-tasks.md) · [Estado](05-state.md)

## Referências de produto

- Seções, escolhas e adicionais no catálogo e na proposta. [Perfect Venue](https://help.perfectvenue.com/knowledge/all-things-menu)
- Pacotes reutilizáveis de comida e bebida, cobrança por pessoa e menu compartilhável. [Planning Pod](https://planningpod.com/help-center/creating/using-food-beverage-package-templates-1)
- Personalização por categoria e adicionais com preço por pessoa. [Capitão Gastrobar](https://www.capitaogastrobar.com.br/orcamento/)
- Meia por faixa etária como condição comercial. [Cozinha Santomaz](https://cozinhasantomaz.com.br/wp-content/uploads/2024/09/Orcamento-para-eventos-2025_2026-min.pdf#page=3)
- Cardápio aprovado disponível na ficha do evento. [BuffetFlow](https://buffetflow.com.br/)
