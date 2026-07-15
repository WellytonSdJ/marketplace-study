# Regras de Negócio — Índice

← [README](../../README.md)

---

## O que são regras de negócio

São as **decisões e restrições** que definem como o sistema se comporta. Não são tecnológicas — são do domínio do negócio. O código é só a implementação dessas regras.

> Antes de escrever qualquer código para uma feature, leia a regra de negócio correspondente. Se a regra não existir, crie-a primeiro.

---

## Regras por Domínio

### [Usuários](users.md)
- Cadastro e validações de conta
- Status de conta (ativa, suspensa)
- Upgrade de CUSTOMER para SELLER

### [Produtos](products.md)
- CRUD e quem pode fazer o quê
- Controle de estoque
- Ciclo de vida do produto (ativo, inativo, sem estoque)
- Busca e filtragem pública

### [Pedidos](orders.md)
- Regras do carrinho
- Processo de checkout
- Máquina de estados do pedido
- Cancelamento e regras de prazo

### [Pagamentos e Caixa](payments.md)
- Confirmação de pagamento
- Cálculo da taxa da plataforma (10%)
- Crédito na carteira do vendedor
- Saldo bloqueado vs disponível
- Saques e aprovação por admin

---

## Princípios Gerais

1. **Nunca altere estoque sem transação.** Decréscimo de estoque e criação de pedido devem acontecer na mesma transação SQL.

2. **Logs financeiros são imutáveis.** A tabela `wallet_transactions` nunca sofre UPDATE ou DELETE.

3. **Preço é congelado no momento da compra.** O preço em `order_items.unit_price` reflete o preço do momento da compra, não o preço atual do produto.

4. **Um usuário não compra de si mesmo.** Vendedor não pode ser cliente dos próprios produtos.

5. **Cancelamento devolve tudo.** Cancelar um pedido reverte estoque, saldo bloqueado e status de pagamento.
