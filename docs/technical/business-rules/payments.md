# Regras de Negócio — Pagamentos e Caixa

← [Índice](index.md) | [Pedidos](orders.md)

---

## Pagamento

**RN-PAY01:** Cada pedido tem exatamente um registro de pagamento (`payments`), criado no momento do checkout com `status: PENDING`.

**RN-PAY02:** Neste projeto, o gateway de pagamento é simulado (mock). A confirmação do pagamento é feita chamando `POST /payments/:id/confirm` que sempre retorna sucesso (simula webhook do gateway).

**RN-PAY03:** Ao confirmar o pagamento:
1. `payments.status` → `CONFIRMED`
2. `payments.paid_at` → `NOW()`
3. `orders.status` → `PAID`
4. Estoque permanece como decrementado (já foi no checkout)
5. Crédito na carteira do vendedor é gerado (veja RN-PAY06)

**RN-PAY04:** Se o pagamento falhar (`FAILED`), o pedido volta para `CANCELLED` e o estoque é devolvido.

**RN-PAY05:** Toda a sequência do RN-PAY03 e RN-PAY04 deve acontecer dentro de uma única **transação SQL** com rollback total em caso de erro.

---

## Distribuição do Valor

**RN-PAY06:** A plataforma retém **10%** de cada venda. Os **90% restantes** vão para a carteira do vendedor.

**Cálculo:**
```
valor_total_pedido = R$ 100,00
taxa_plataforma   = R$ 10,00  (10%)
valor_vendedor    = R$ 90,00  (90%)
```

**RN-PAY07:** A taxa é calculada sobre o `subtotal` de cada `order_item` separadamente. Em pedidos com múltiplos vendedores, cada vendedor recebe 90% dos seus próprios itens.

**RN-PAY08:** A porcentagem da taxa é configurável via variável de ambiente `PLATFORM_FEE_PERCENTAGE`. O valor padrão é `10`.

---

## Carteira do Vendedor

**RN-PAY09:** Cada `seller_profile` tem exatamente uma carteira (`wallet`), criada automaticamente quando o usuário vira SELLER.

**RN-PAY10:** A carteira tem dois saldos:
- `available_balance`: disponível para saque
- `blocked_balance`: retido até a entrega ser confirmada

**RN-PAY11:** No momento da confirmação do pagamento, o valor do vendedor (90%) entra em `blocked_balance`.

**RN-PAY12:** No momento em que o pedido é marcado como `DELIVERED`, o valor move de `blocked_balance` para `available_balance`.

**RN-PAY13:** Em caso de cancelamento com pagamento já confirmado, o valor é removido de `blocked_balance` sem ir para `available_balance`.

**RN-PAY14:** Toda movimentação na carteira deve gerar um registro em `wallet_transactions`. Essa tabela é um **ledger imutável** — nunca sofre UPDATE ou DELETE.

**RN-PAY15:** O saldo nunca pode ser negativo. A constraint `CHECK (available_balance >= 0)` no banco é a última linha de defesa.

---

## Saque

**RN-PAY16:** O vendedor pode solicitar saque apenas sobre o `available_balance`.

**RN-PAY17:** O valor do saque deve ser maior que zero e menor ou igual ao `available_balance` atual.

**RN-PAY18:** Ao solicitar saque, o valor é debitado imediatamente de `available_balance` e um registro é criado em `withdrawals` com `status: PENDING`. Isso evita que o vendedor solicite dois saques do mesmo saldo.

**RN-PAY19:** O admin aprova ou rejeita saques:
- `APPROVED` → status muda para `APPROVED`, depois para `COMPLETED` quando o dinheiro for efetivamente transferido (simulado)
- `REJECTED` → valor é devolvido ao `available_balance` e um registro de crédito é criado em `wallet_transactions`

**RN-PAY20:** Um saque `COMPLETED` não pode ser revertido.

---

## Fluxo Completo Ilustrado

```
Cliente faz checkout
        │
        ▼
Pedido criado (PENDING) + estoque decrementado
        │
Cliente paga
        │
        ▼
Pagamento confirmado ──────────────────────────────────────────┐
        │                                                       │
        ▼                                                       ▼
Pedido → PAID                                    Carteira do vendedor:
                                                   + R$90 em blocked_balance
                                                   wallet_transactions: BLOCK
        │
Vendedor processa e envia
        │
        ▼
Pedido → SHIPPED → DELIVERED
                        │
                        ▼
                  Carteira do vendedor:
                    - R$90 de blocked_balance
                    + R$90 em available_balance
                    wallet_transactions: UNBLOCK + CREDIT

                        │
                  Vendedor solicita saque R$90
                        │
                        ▼
                  available_balance -= 90
                  withdrawals: PENDING
                        │
                  Admin aprova
                        │
                        ▼
                  withdrawals: COMPLETED
                  wallet_transactions: DEBIT
```

---

## Próximos documentos

- [Schema do Banco →](../database/schema.md)
- [Fase 6 do Guia →](../../learning-guide/phase-6-payments.md)
