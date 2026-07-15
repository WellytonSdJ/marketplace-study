# Regras de Negócio — Pedidos

← [Índice](index.md) | [Pagamentos](payments.md)

---

## Carrinho

**RN-O01:** Cada usuário autenticado tem exatamente um carrinho persistido no banco. Ele é criado automaticamente na primeira vez que o usuário adiciona um item.

**RN-O02:** Ao adicionar um produto que já está no carrinho, a quantidade é incrementada (não duplica o item).

**RN-O03:** A quantidade mínima por item é 1. Ao tentar atualizar para 0 ou menos, o item deve ser removido.

**RN-O04:** Ao adicionar ao carrinho, o sistema deve verificar se há estoque suficiente disponível. Se não houver: `422 Unprocessable Entity`.

**RN-O05:** O preço salvo em `cart_items.unit_price` é o preço atual do produto no momento de adicionar. Se o vendedor alterar o preço depois, o carrinho **não é atualizado automaticamente**.

**RN-O06:** Um vendedor não pode adicionar seus próprios produtos ao carrinho. Verificar no momento de adicionar.

**RN-O07:** Produtos `INACTIVE` ou `OUT_OF_STOCK` não podem ser adicionados ao carrinho.

---

## Checkout

**RN-O08:** O checkout converte o carrinho em um pedido. O carrinho é esvaziado após o checkout com sucesso.

**RN-O09:** Antes de criar o pedido, o sistema deve revalidar o estoque de todos os itens do carrinho dentro de uma **transação SQL**. Se qualquer item não tiver estoque suficiente, o checkout falha com lista dos itens problemáticos.

**RN-O10:** O `total_amount` do pedido é calculado no backend como `SUM(quantity * unit_price)` de todos os `order_items`. Nunca confie em totais enviados pelo cliente.

**RN-O11:** O estoque é decrementado no momento do checkout, não do pagamento. Isso reserva o estoque enquanto o cliente conclui o pagamento.

> **Decisão de design:** decrementar no checkout e não no pagamento cria risco de estoque "preso" se o cliente abandona o pagamento. Soluções para isso: job de expiração de pedidos `PENDING` (libera estoque de pedidos abandonados). Implementar isso na Fase 7.

**RN-O12:** Um pedido com `status: PENDING` expirado (mais de 30 minutos sem pagamento) deve ter o estoque devolvido e o status alterado para `CANCELLED`. Isso é feito por um job periódico.

---

## Ciclo de Vida do Pedido

```
PENDING ──(pagamento confirmado)──► PAID
                                      │
                              (vendedor inicia)
                                      │
                                      ▼
                                PROCESSING
                                      │
                              (vendedor envia)
                                      │
                                      ▼
                                  SHIPPED
                                      │
                            (cliente confirma ou
                             timeout de 7 dias)
                                      │
                                      ▼
                                 DELIVERED

PENDING ──(cliente cancela)──► CANCELLED
PAID ──(estorno)──► REFUNDED
```

**RN-O13:** Transições permitidas por role:

| De | Para | Quem pode |
|---|---|---|
| `PENDING` | `PAID` | Sistema (após confirmação do pagamento) |
| `PENDING` | `CANCELLED` | CUSTOMER (dono), ADMIN |
| `PAID` | `PROCESSING` | SELLER (que tem item no pedido), ADMIN |
| `PROCESSING` | `SHIPPED` | SELLER, ADMIN |
| `SHIPPED` | `DELIVERED` | CUSTOMER (dono), ADMIN, ou automaticamente após 7 dias |
| `PAID` | `REFUNDED` | ADMIN |

**RN-O14:** Qualquer outra transição de status deve ser rejeitada com `422 Unprocessable Entity`.

**RN-O15:** Um pedido `DELIVERED` ou `REFUNDED` é imutável — nenhuma atualização de status é permitida.

---

## Cancelamento

**RN-O16:** Cliente só pode cancelar pedidos com status `PENDING`.

**RN-O17:** Admin pode cancelar pedidos com status `PENDING` ou `PAID`.

**RN-O18:** Ao cancelar um pedido:
1. Status muda para `CANCELLED`
2. Estoque dos produtos é devolvido
3. Se o pagamento estava `CONFIRMED`: status do pagamento muda para `REFUNDED` e saldo bloqueado na carteira do vendedor é revertido

---

## Histórico

**RN-O19:** Um CUSTOMER só pode listar seus próprios pedidos.

**RN-O20:** Um SELLER pode listar pedidos que contenham pelo menos um item de sua loja.

**RN-O21:** Um ADMIN pode listar todos os pedidos com filtros (status, data, cliente).

---

## Próximos documentos

- [Regras de Pagamentos →](payments.md)
- [Fase 5 do Guia →](../../learning-guide/phase-5-orders.md)
