# Fase 6 — Pagamentos e Caixa

← [Fase 5](phase-5-orders.md) | [Roadmap](roadmap.md) | Próxima: [Fase 7 →](phase-7-advanced.md)

**Foco:** confirmação de pagamento, ledger financeiro e carteira do vendedor.

---

## O que você vai aprender

- Como implementar um ledger (livro-razão) imutável
- Por que saldo bloqueado vs disponível existe
- Como calcular e distribuir taxas entre partes
- Como implementar saques com aprovação
- Transações financeiras: nunca falham silenciosamente

---

## Leitura Obrigatória Antes de Codar

- [Regras de Pagamentos](../technical/business-rules/payments.md) — todas as RN-PAY
- [Entidades — wallets e wallet_transactions](../technical/database/entities.md)
- [Schema — payments, wallets](../technical/database/schema.md)

---

## Módulos a criar

```
src/modules/payments/
  payment.controller.ts
  payment.service.ts
  payment.repository.ts
  payment.routes.ts

src/modules/wallet/
  wallet.controller.ts
  wallet.service.ts
  wallet.repository.ts
  wallet.routes.ts
```

---

## Passos

### 1. Simulação de gateway de pagamento

Crie `src/shared/services/payment-gateway.mock.ts`:

```typescript
interface GatewayResult {
  transactionId: string
  status: 'approved' | 'rejected'
}

export async function processPayment(amount: number, method: PaymentMethod): Promise<GatewayResult> {
  // Simula latência do gateway real
  await new Promise(resolve => setTimeout(resolve, 100))
  
  return {
    transactionId: `TXN-${Date.now()}`,
    status: 'approved',  // sempre aprova neste mock
  }
}
```

### 2. Confirmar pagamento — transação crítica

`POST /payments/:id/confirm` deve executar em uma única transação:

```typescript
async confirmPayment(paymentId: string) {
  // Em uma transação:
  // 1. Buscar payment com order
  // 2. Verificar que payment.status === 'PENDING'
  // 3. Chamar gateway mock
  // 4. Se aprovado:
  //    a. payment.status = 'CONFIRMED', payment.paid_at = NOW()
  //    b. order.status = 'PAID'
  //    c. Para cada order_item, calcular valor do vendedor e creditar na carteira
  // 5. Se rejeitado:
  //    a. payment.status = 'FAILED'
  //    b. order.status = 'CANCELLED'
  //    c. Devolver estoque de cada item
}
```

### 3. Calcular e distribuir o valor

```typescript
const PLATFORM_FEE = env.PLATFORM_FEE_PERCENTAGE / 100  // 0.10

// Por cada order_item, agrupado por vendedor
for (const [sellerId, items] of groupedBySeller) {
  const sellerSubtotal = items.reduce((sum, i) => sum + i.subtotal, 0)
  const sellerAmount = Number((sellerSubtotal * (1 - PLATFORM_FEE)).toFixed(2))
  
  // Creditar no saldo bloqueado
  await walletRepo.addToBlocked(sellerId, sellerAmount)
  
  // Registrar no ledger
  await walletTransactionRepo.create({
    walletId: wallet.id,
    type: 'BLOCK',
    amount: sellerAmount,
    description: `Venda referente ao pedido #${order.id.slice(0, 8)}`,
    orderId: order.id,
  })
}
```

> **Por que `toFixed(2)` e depois `Number()`?** Aritmética de ponto flutuante em JavaScript gera imprecisões: `0.1 + 0.2 = 0.30000000000000004`. Para dinheiro, ou use inteiros (centavos) ou arredonde explicitamente. Em produção real, use uma biblioteca como `decimal.js`.

### 4. Mover saldo de bloqueado para disponível

Quando o pedido muda para `DELIVERED`, em uma transação:

```typescript
async releaseBlockedBalance(orderId: string) {
  const orderItems = await orderItemRepo.findByOrderId(orderId)
  
  for (const [sellerId, items] of groupedBySeller) {
    const amount = calculatedSellerAmount(items)
    
    await walletRepo.moveBlockedToAvailable(sellerId, amount)
    
    await walletTransactionRepo.create({
      walletId: ...,
      type: 'CREDIT',
      amount,
      description: `Pedido #${orderId.slice(0, 8)} entregue`,
      orderId,
    })
  }
}
```

Chame `releaseBlockedBalance` no `OrderService.updateStatus` quando `newStatus === 'DELIVERED'`.

### 5. Implementar saque

`POST /wallet/withdrawals`:

```typescript
async requestWithdrawal(sellerId: string, amount: number) {
  const wallet = await walletRepo.findBySellerId(sellerId)

  if (amount <= 0) throw new ValidationError('Valor deve ser positivo')
  if (amount > wallet.availableBalance) {
    throw new UnprocessableEntityError('Saldo insuficiente')
  }

  // Em transação:
  // 1. wallet.available_balance -= amount
  // 2. INSERT INTO withdrawals (status: 'PENDING')
  // 3. wallet_transactions: DEBIT
}
```

### 6. Admin aprova ou rejeita saque

`PATCH /withdrawals/:id` (apenas ADMIN):

```typescript
async reviewWithdrawal(withdrawalId: string, action: 'APPROVE' | 'REJECT', adminId: string) {
  const withdrawal = await withdrawalRepo.findById(withdrawalId)
  
  if (withdrawal.status !== 'PENDING') {
    throw new ConflictError('Saque já foi processado')
  }

  if (action === 'REJECT') {
    // Em transação:
    // 1. withdrawal.status = 'REJECTED'
    // 2. wallet.available_balance += withdrawal.amount (devolve)
    // 3. wallet_transactions: CREDIT (descrição: 'Saque rejeitado devolvido')
  } else {
    // 1. withdrawal.status = 'APPROVED' → 'COMPLETED'
    // (simulamos a transferência bancária como instantânea)
  }
}
```

### 7. Visualizar extrato da carteira

`GET /wallet` deve retornar:
```json
{
  "availableBalance": 90.00,
  "blockedBalance": 45.00,
  "transactions": [
    {
      "type": "CREDIT",
      "amount": 90.00,
      "description": "Pedido #abc12345 entregue",
      "createdAt": "2024-01-15T10:00:00Z"
    }
  ]
}
```

---

## Resultado Esperado

- [ ] `POST /payments/:id/confirm` confirma pagamento e credita carteira do vendedor
- [ ] Carteira do vendedor tem `blocked_balance > 0` após pagamento
- [ ] Ao marcar pedido como `DELIVERED`, `blocked_balance` move para `available_balance`
- [ ] `wallet_transactions` registra cada movimentação (imutável — sem update/delete)
- [ ] `POST /wallet/withdrawals` com valor maior que saldo retorna 422
- [ ] Admin rejeita saque e valor retorna ao `available_balance`
- [ ] `GET /wallet/transactions` retorna histórico completo

---

## Conceitos para pesquisar

- O que é um "ledger" financeiro e por que é imutável?
- O que é idempotência e por que é importante em pagamentos? (se o webhook do gateway chegar duas vezes...)
- O que é floating point problem com dinheiro e como resolver?
- O que é "two-phase commit" em sistemas distribuídos?
- Como funciona um webhook de gateway de pagamento real? (ex: Stripe, PagSeguro)

---

## Próximo passo

[Fase 7 — Avançado →](phase-7-advanced.md)
