# Marketplace Study — Documentação

> Projeto de estudos para aprender backend com Node.js + TypeScript, SQL puro, ORM, padrões de projeto e boas práticas.

---

## O que é este projeto

Um marketplace multi-vendor onde clientes compram produtos anunciados por vendedores, com controle de caixa, autenticação, permissionamento e fluxo de compra completo.

**Este não é um produto para produção — é um laboratório de aprendizado.**  
Cada fase do guia de aprendizado introduz um conceito novo e tem resultado verificável.

---

## Personas do sistema

| Persona | Papel |
|---|---|
| **Cliente** | Navega no catálogo, compra produtos |
| **Vendedor** | Cadastra e gerencia produtos, recebe pagamentos |
| **Admin** | Gerencia a plataforma, usuários e operações |

---

## Navegação

### Documentação Técnica (para o time)

| Documento | Descrição |
|---|---|
| [Visão Geral](technical/overview.md) | O que o sistema faz e seus atores |
| [Arquitetura](technical/architecture.md) | Estrutura de pastas, camadas e padrões |
| [Tech Stack](technical/tech-stack.md) | Tecnologias escolhidas e por quê |
| [Schema do Banco](technical/database/schema.md) | DDL completo do PostgreSQL |
| [Entidades](technical/database/entities.md) | Descrição de cada tabela e seus campos |
| [Autenticação](technical/api/authentication.md) | Registro, login, JWT e refresh token |
| [Autorização](technical/api/authorization.md) | RBAC — roles, permissões e middlewares |
| [Regras de Negócio](technical/business-rules/index.md) | Índice das regras por domínio |
| [Padrões de Projeto](technical/patterns.md) | Repository, Service Layer, DTO e outros |
| [Git Workflow](technical/git-workflow.md) | Padrão de commits (Conventional Commits) e versionamento automático |

### Regras de Negócio por Domínio

| Documento | Descrição |
|---|---|
| [Usuários](technical/business-rules/users.md) | Cadastro, status de conta, perfis |
| [Produtos](technical/business-rules/products.md) | Catálogo, estoque, precificação |
| [Pedidos](technical/business-rules/orders.md) | Carrinho, checkout, ciclo de vida do pedido |
| [Pagamentos e Caixa](technical/business-rules/payments.md) | Pagamento, taxa da plataforma, carteira do vendedor |

### Guia de Aprendizado (passo a passo)

| Fase | Foco | Documento |
|---|---|---|
| Fase 1 | Setup do projeto | [→](learning-guide/phase-1-setup.md) |
| Fase 2 | Banco de dados e SQL | [→](learning-guide/phase-2-database.md) |
| Fase 3 | Autenticação e JWT | [→](learning-guide/phase-3-auth.md) |
| Fase 4 | Produtos e catálogo | [→](learning-guide/phase-4-products.md) |
| Fase 5 | Pedidos e compras | [→](learning-guide/phase-5-orders.md) |
| Fase 6 | Pagamentos e caixa | [→](learning-guide/phase-6-payments.md) |
| Fase 7 | Avançado e qualidade | [→](learning-guide/phase-7-advanced.md) |

Ver roadmap completo → [learning-guide/roadmap.md](learning-guide/roadmap.md)

---

## Princípios deste projeto

- Cada feature deve ter **regra de negócio documentada** antes do código
- O banco deve ser criado primeiro **em SQL puro**, depois modelado via ORM
- Nenhuma lógica de negócio dentro de controllers ou repositórios
- Erros são tratados de forma centralizada e tipada
