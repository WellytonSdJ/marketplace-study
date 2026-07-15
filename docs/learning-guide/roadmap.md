# Roadmap de Aprendizado

← [README](../README.md)

---

## Visão Geral

Cada fase tem um **foco principal**, **pré-requisitos**, **resultado esperado verificável** e links para a documentação técnica relevante.

Complete uma fase por vez. Não avance até ter o resultado esperado funcionando.

---

## Fases

| # | Fase | Foco principal | Tempo estimado |
|---|---|---|---|
| 1 | [Setup do Projeto](phase-1-setup.md) | Configuração, TypeScript, Express | 1–2 dias |
| 2 | [Banco de Dados](phase-2-database.md) (+ [aula de conceitos](phase-2-database-conceitos.md)) | SQL puro, schema, Prisma | 3–5 dias |
| 3 | [Autenticação](phase-3-auth.md) | JWT, bcrypt, middleware | 3–4 dias |
| 4 | [Produtos e Catálogo](phase-4-products.md) | CRUD, ORM vs SQL, paginação | 3–5 dias |
| 5 | [Pedidos e Compras](phase-5-orders.md) | Transações SQL, carrinho, checkout | 4–6 dias |
| 6 | [Pagamentos e Caixa](phase-6-payments.md) | Ledger, carteira, saques | 3–5 dias |
| 7 | [Avançado](phase-7-advanced.md) | Testes, erros, logging, jobs | livre |

---

## Resultado Final Esperado

Ao concluir todas as fases, você terá:

- ✅ API REST completa com autenticação JWT
- ✅ Banco de dados modelado e criado em SQL puro
- ✅ Schema Prisma equivalente, ambos funcionais
- ✅ Operações CRUD com ORM e com SQL manual (comparando)
- ✅ Sistema de permissões por role (RBAC)
- ✅ Fluxo completo: registro → login → compra → pagamento → entrega
- ✅ Caixa do vendedor com histórico de transações
- ✅ Testes unitários dos Services
- ✅ Testes de integração dos endpoints principais

---

## Como usar este guia

1. Leia o documento da fase antes de escrever código
2. Leia os documentos técnicos referenciados (regras de negócio, entidades)
3. Implemente o que a fase pede — sem pular etapas
4. Verifique o resultado esperado antes de avançar
5. Se travar, leia os "conceitos para pesquisar" da fase

---

## Começar → [Fase 1: Setup](phase-1-setup.md)
