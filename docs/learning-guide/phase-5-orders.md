# Fase 5 — Pedidos e Compras

← [Fase 4](phase-4-products.md) | [Roadmap](roadmap.md) | Próxima: [Fase 6 →](phase-6-payments.md)

**Foco:** carrinho, checkout e ciclo de vida do pedido. O coração das transações SQL.

---

## O que você vai aprender

- Como implementar transações SQL (ACID) no Prisma e no `pg`
- Por que transações são obrigatórias em operações que afetam múltiplas tabelas
- Como implementar uma máquina de estados
- O perigo do "race condition" em controle de estoque
- Como usar `SELECT ... FOR UPDATE` para lock de linha

---

## Leitura Obrigatória Antes de Codar

- [Regras de Pedidos](../technical/business-rules/orders.md) — todas as RN-O
- [Schema — cart_items e orders](../technical/database/schema.md)
- [Entidades — carts e orders](../technical/database/entities.md)

---

## Módulos a criar

```
src/modules/carts/
  cart.controller.ts
  cart.service.ts
  cart.repository.ts
  cart.dto.ts
  cart.routes.ts

src/modules/orders/
  order.controller.ts
  order.service.ts
  order.repository.ts
  order.dto.ts
  order.routes.ts
```

---

## Passos — Carrinho

### 1. Lógica de "get or create" do carrinho

```typescript
// CartService
async getOrCreateCart(userId: string): Promise<Cart> {
  const existing = await this.cartRepo.findByUserId(userId)
  if (existing) return existing
  return this.cartRepo.create(userId)
}
```

Toda operação no carrinho começa assim — o usuário não precisa criar o carrinho manualmente.

### 2. Adicionar item ao carrinho

Implemente `CartService.addItem` com as seguintes verificações (em ordem):
1. O produto existe? (`NotFoundError` se não)
2. O produto é do próprio usuário? (`ForbiddenError` — RN-O06)
3. O produto está ativo? (`status === 'ACTIVE'` — RN-O07)
4. Há estoque suficiente? (`stock_quantity >= quantity` — RN-O04)
5. O item já está no carrinho? → incrementar quantidade; se não → criar novo item

> Você vai precisar buscar o produto no ProductRepository dentro do CartService. Services podem depender de outros repositories.

### 3. Atualizar quantidade

```typescript
// RN-O03: quantity <= 0 → remover item
async updateItemQuantity(cartId: string, itemId: string, quantity: number) {
  if (quantity <= 0) {
    return this.cartRepo.removeItem(cartId, itemId)
  }
  return this.cartRepo.updateItemQuantity(cartId, itemId, quantity)
}
```

---

## Passos — Checkout e Pedido

### 4. O checkout — operação mais importante da aplicação

O checkout deve ser **uma única transação SQL** que:
1. Busca todos os itens do carrinho com lock (`SELECT ... FOR UPDATE`)
2. Valida estoque de cada item
3. Cria o pedido (`orders`)
4. Cria cada `order_item`
5. Decrementa o estoque de cada produto
6. Atualiza status dos produtos que zerou estoque (`OUT_OF_STOCK`)
7. Esvazia o carrinho
8. Cria o registro de pagamento (`PENDING`)

Se **qualquer etapa falhar**, tudo é revertido (rollback).

**Com Prisma:**
```typescript
await prisma.$transaction(async (tx) => {
  // todos os prisma.* calls aqui usam "tx" no lugar de "prisma"
  const items = await tx.cartItem.findMany({ where: { cartId } })
  
  for (const item of items) {
    const product = await tx.product.findUnique({
      where: { id: item.productId },
      // lock pessimista não é nativo no Prisma — use raw query
    })
    if (!product || product.stockQuantity < item.quantity) {
      throw new Error(`Estoque insuficiente: ${product?.name}`)
    }
  }
  
  const order = await tx.order.create({ data: { ... } })
  // ... resto da transação
})
```

**Com SQL puro:**
```typescript
const client = await db.connect()
try {
  await client.query('BEGIN')
  
  // Lock pessimista: ninguém mais pode atualizar esses produtos enquanto processa
  const { rows: items } = await client.query(
    `SELECT p.*, ci.quantity AS requested_quantity
     FROM cart_items ci
     JOIN products p ON ci.product_id = p.id
     WHERE ci.cart_id = $1
     FOR UPDATE OF p`,  // ← lock na linha do produto
    [cartId]
  )
  
  // validar estoque, criar pedido, decrementar estoque...
  
  await client.query('COMMIT')
} catch (err) {
  await client.query('ROLLBACK')
  throw err
} finally {
  client.release()
}
```

> **O que é `FOR UPDATE`?** É um lock pessimista: enquanto a sua transação está rodando, nenhuma outra pode atualizar as linhas lockadas. Isso evita que dois clientes comprem o último item do estoque ao mesmo tempo (race condition).

### 5. Máquina de estados do pedido

```typescript
const VALID_TRANSITIONS: Record<OrderStatus, OrderStatus[]> = {
  PENDING:    ['PAID', 'CANCELLED'],
  PAID:       ['PROCESSING', 'REFUNDED'],
  PROCESSING: ['SHIPPED'],
  SHIPPED:    ['DELIVERED'],
  DELIVERED:  [],
  CANCELLED:  [],
  REFUNDED:   [],
}

function canTransition(from: OrderStatus, to: OrderStatus): boolean {
  return VALID_TRANSITIONS[from].includes(to)
}
```

No `OrderService.updateStatus`:
```typescript
if (!canTransition(order.status, newStatus)) {
  throw new UnprocessableEntityError(
    `Não é possível mudar de ${order.status} para ${newStatus}`
  )
}
```

### 6. Cancelamento com rollback financeiro

Ao cancelar (RN-O18):
1. Verificar se pode cancelar (role + status atual)
2. Em uma transação:
   - Atualizar `orders.status = CANCELLED`
   - Devolver estoque: `UPDATE products SET stock_quantity = stock_quantity + $quantity WHERE id = $id`
   - Se `payment.status = CONFIRMED`: atualizar para `REFUNDED` e reverter carteira do vendedor

---

## Resultado Esperado

- [ ] `POST /cart/items` adiciona produto ao carrinho
- [ ] Adicionar o mesmo produto incrementa a quantidade
- [ ] Adicionar produto com estoque 0 retorna 422
- [ ] `POST /orders/checkout` cria pedido e esvazia carrinho em uma transação
- [ ] Checkout com estoque insuficiente retorna erro e não cria pedido nem altera estoque
- [ ] `PATCH /orders/:id/status` com transição inválida retorna 422
- [ ] Cancelar pedido `PENDING` devolve estoque
- [ ] `GET /orders` retorna apenas os pedidos do usuário autenticado (CUSTOMER)

---

## Conceitos para pesquisar

- O que são as propriedades ACID de uma transação?
- O que é deadlock e como evitar em transações paralelas?
- Diferença entre lock pessimista (`FOR UPDATE`) e lock otimista (`version column`)?
- O que é "overselling" e como transações previnem?
- O que é `ROLLBACK` e quando ele acontece automaticamente?

---

## Próximo passo

[Fase 6 — Pagamentos e Caixa →](phase-6-payments.md)
