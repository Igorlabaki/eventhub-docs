# ADR 0002 — Acesso global ao dashboard administrativo

## Status

Implementado localmente. A tabela foi criada na main pelo deploy request #57 em 2026-12-01. A ativação do painel depende da publicação da aplicação e da concessão inicial.

## Decisão

A tabela `platform_admin` registra uma concessão por `User.id`. A API verifica a existência da conta e da concessão a cada requisição administrativa. A migração cria a tabela vazia. Autenticação e permissões locais seguem os mecanismos existentes.

## Procedimento de operação

Após aplicar a migração pelo fluxo do projeto, um operador autorizado deve confirmar o ID da conta designada e inserir esse ID em `platform_admin` pelo procedimento de escrita aprovado do ambiente. A revogação remove a concessão pelo mesmo ID. A próxima requisição é negada mesmo com um token ainda válido. Validar a conta designada e uma conta com acesso local antes de liberar a navegação.

## Alternativas

Uma lista em variável de ambiente exigiria propagar mudanças de configuração para revogar acessos. Reaproveitar permissões locais ampliaria o escopo de concessões já existentes.
