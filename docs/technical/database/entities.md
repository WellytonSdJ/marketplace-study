# Entidades do Banco de Dados

← [Schema SQL](schema.md) | [README](../../README.md)

---

## users

Representa qualquer pessoa que interage com o sistema. Um usuário pode ter o papel de cliente, vendedor ou administrador.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador único gerado automaticamente |
| `name` | VARCHAR(100) | Nome completo do usuário |
| `email` | VARCHAR(255) | E-mail único, usado para login |
| `password_hash` | VARCHAR(255) | Hash bcrypt da senha — nunca a senha em texto puro |
| `role` | ENUM | `CUSTOMER`, `SELLER` ou `ADMIN` |
| `status` | ENUM | `ACTIVE`, `SUSPENDED` ou `PENDING_VERIFICATION` |
| `created_at` | TIMESTAMPTZ | Data de criação |
| `updated_at` | TIMESTAMPTZ | Data da última atualização |

**Regras:**
- E-mail deve ser único no sistema
- Role `SELLER` exige um `seller_profile` associado
- Um usuário `SUSPENDED` não pode fazer login

Ver regras completas → [business-rules/users.md](../business-rules/users.md)

---

## seller_profiles

Extensão do usuário para quem tem role `SELLER`. Guarda informações da loja.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador da loja |
| `user_id` | UUID (FK) | Referência ao usuário — relação 1:1 |
| `store_name` | VARCHAR(100) | Nome da loja exibido no marketplace |
| `description` | TEXT | Descrição da loja |
| `created_at` | TIMESTAMPTZ | Data de criação da loja |

**Regras:**
- Um usuário só pode ter um `seller_profile`
- `store_name` deve ser único

---

## categories

Hierarquia de categorias para organização dos produtos. Suporta subcategorias via `parent_id`.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador da categoria |
| `name` | VARCHAR(100) | Nome exibido |
| `slug` | VARCHAR(100) | Identificador amigável para URL (ex: `eletronicos`) |
| `parent_id` | UUID (FK) | Referência à categoria pai (NULL = categoria raiz) |
| `created_at` | TIMESTAMPTZ | Data de criação |

**Exemplo de hierarquia:**
```
Eletrônicos (parent_id = null)
  └── Smartphones (parent_id = id de Eletrônicos)
  └── Notebooks (parent_id = id de Eletrônicos)
```

---

## products

Produtos anunciados pelos vendedores.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador do produto |
| `seller_id` | UUID (FK) | Referência ao `seller_profile` |
| `category_id` | UUID (FK) | Categoria do produto (nullable) |
| `name` | VARCHAR(200) | Nome do produto |
| `description` | TEXT | Descrição detalhada |
| `price` | NUMERIC(10,2) | Preço de venda — sempre positivo |
| `stock_quantity` | INTEGER | Quantidade em estoque — nunca negativo |
| `status` | ENUM | `ACTIVE`, `INACTIVE` ou `OUT_OF_STOCK` |
| `created_at` | TIMESTAMPTZ | Data de criação |
| `updated_at` | TIMESTAMPTZ | Data da última atualização |

**Regras:**
- `status` muda automaticamente para `OUT_OF_STOCK` quando `stock_quantity` chega a 0
- Somente o dono do produto pode editá-lo
- Produto `INACTIVE` não aparece no catálogo público

Ver regras completas → [business-rules/products.md](../business-rules/products.md)

---

## product_images

Imagens associadas a um produto. Um produto pode ter múltiplas imagens.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador da imagem |
| `product_id` | UUID (FK) | Referência ao produto |
| `url` | VARCHAR(500) | URL da imagem (armazenada externamente) |
| `position` | SMALLINT | Ordem de exibição (0 = imagem principal) |

---

## carts

Carrinho de compras persistido no banco. Cada usuário tem no máximo um carrinho ativo.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador do carrinho |
| `user_id` | UUID (FK) | Usuário dono do carrinho — relação 1:1 |
| `created_at` | TIMESTAMPTZ | Data de criação |
| `updated_at` | TIMESTAMPTZ | Data da última atualização |

**Por que persistir o carrinho no banco?**
Se fosse só no frontend (localStorage), o usuário perderia o carrinho ao trocar de dispositivo. Persistindo no banco, o carrinho sobrevive entre sessões.

---

## cart_items

Itens dentro do carrinho.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador do item |
| `cart_id` | UUID (FK) | Carrinho ao qual pertence |
| `product_id` | UUID (FK) | Produto adicionado |
| `quantity` | INTEGER | Quantidade — mínimo 1 |
| `unit_price` | NUMERIC(10,2) | Preço capturado no momento de adicionar ao carrinho |

> **Detalhe importante:** o `unit_price` é salvo no momento em que o item é adicionado ao carrinho. Se o vendedor alterar o preço depois, o carrinho mantém o preço original. Isso é uma decisão de negócio — veja [business-rules/orders.md](../business-rules/orders.md).

---

## orders

Pedido criado a partir do checkout. Um pedido pode conter produtos de vários vendedores.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador do pedido |
| `customer_id` | UUID (FK) | Cliente que fez o pedido |
| `status` | ENUM | Ciclo de vida do pedido |
| `total_amount` | NUMERIC(10,2) | Soma de todos os `order_items` |
| `notes` | TEXT | Observação opcional do cliente |
| `created_at` | TIMESTAMPTZ | Data do pedido |
| `updated_at` | TIMESTAMPTZ | Última atualização de status |

**Ciclo de vida do status:**
```
PENDING → PAID → PROCESSING → SHIPPED → DELIVERED
                    ↓
                CANCELLED
              (só antes de PROCESSING)

PAID → REFUNDED
(quando pagamento é estornado)
```

---

## order_items

Itens de um pedido. Registra o preço e vendedor no momento da compra.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador do item |
| `order_id` | UUID (FK) | Pedido ao qual pertence |
| `product_id` | UUID (FK) | Produto comprado |
| `seller_id` | UUID (FK) | Vendedor do produto (denormalizado) |
| `quantity` | INTEGER | Quantidade comprada |
| `unit_price` | NUMERIC(10,2) | Preço unitário no momento da compra |
| `subtotal` | NUMERIC(10,2) | `quantity * unit_price` |

> `seller_id` é denormalizado aqui por conveniência — facilita queries do tipo "todos os pedidos do vendedor X".

---

## payments

Registro do pagamento de um pedido. Relação 1:1 com `orders`.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador do pagamento |
| `order_id` | UUID (FK) | Pedido associado |
| `method` | ENUM | `CREDIT_CARD`, `PIX` ou `BOLETO` |
| `status` | ENUM | `PENDING`, `CONFIRMED`, `FAILED` ou `REFUNDED` |
| `amount` | NUMERIC(10,2) | Valor total pago |
| `gateway_transaction_id` | VARCHAR | ID da transação no gateway (mock) |
| `paid_at` | TIMESTAMPTZ | Momento da confirmação do pagamento |

---

## wallets

Carteira financeira de cada vendedor.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador da carteira |
| `seller_id` | UUID (FK) | Vendedor dono da carteira |
| `available_balance` | NUMERIC(10,2) | Saldo disponível para saque |
| `blocked_balance` | NUMERIC(10,2) | Saldo bloqueado (pedido pago mas não entregue) |

**Por que dois saldos?**
- Quando o pagamento é confirmado: o valor (90%) entra em `blocked_balance`
- Quando o pedido é marcado como `DELIVERED`: move para `available_balance`
- Isso protege contra cancelamentos e reembolsos

---

## wallet_transactions

Log imutável de todas as movimentações financeiras da carteira.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador da transação |
| `wallet_id` | UUID (FK) | Carteira afetada |
| `type` | ENUM | `CREDIT`, `DEBIT`, `BLOCK`, `UNBLOCK` |
| `amount` | NUMERIC(10,2) | Valor da movimentação |
| `description` | VARCHAR | Descrição legível ("Venda do pedido #XYZ") |
| `order_id` | UUID (FK) | Pedido relacionado (se aplicável) |

> Nunca delete ou atualize registros desta tabela. É um ledger (livro-razão).

---

## withdrawals

Solicitações de saque do vendedor.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador da solicitação |
| `wallet_id` | UUID (FK) | Carteira do vendedor |
| `amount` | NUMERIC(10,2) | Valor solicitado |
| `status` | ENUM | `PENDING`, `APPROVED`, `REJECTED`, `COMPLETED` |
| `reviewed_by` | UUID (FK) | Admin que avaliou (nullable) |
| `reviewed_at` | TIMESTAMPTZ | Quando foi avaliado |
| `notes` | TEXT | Justificativa da rejeição (opcional) |

---

## refresh_tokens

Tokens de renovação de sessão. Armazenamos o hash, não o token em si.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador |
| `user_id` | UUID (FK) | Usuário dono do token |
| `token_hash` | VARCHAR | Hash SHA-256 do refresh token |
| `expires_at` | TIMESTAMPTZ | Data de expiração (7 dias) |

> Por que armazenar o hash e não o token? Pelo mesmo motivo de senhas: se o banco vazar, os tokens não são utilizáveis.

Ver fluxo completo → [api/authentication.md](../api/authentication.md)
