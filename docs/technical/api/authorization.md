# Autorização e Permissionamento

← [README](../../README.md) | [Autenticação](authentication.md)

---

## Modelo: RBAC (Role-Based Access Control)

Cada usuário tem exatamente **um role** (papel), e cada role define quais ações pode executar.

| Role | Quem é |
|---|---|
| `CUSTOMER` | Qualquer pessoa que criou uma conta |
| `SELLER` | Usuário que também possui uma loja (`seller_profile`) |
| `ADMIN` | Operador interno da plataforma |

> Um usuário pode ser `SELLER` e ainda assim comprar como `CUSTOMER`. O role não é exclusivo de função, mas de permissão.

---

## Matriz de Permissões por Endpoint

### Auth
| Endpoint | Público | CUSTOMER | SELLER | ADMIN |
|---|---|---|---|---|
| POST /auth/register | ✅ | — | — | — |
| POST /auth/login | ✅ | — | — | — |
| POST /auth/refresh | ✅ | — | — | — |
| POST /auth/logout | — | ✅ | ✅ | ✅ |

### Usuários
| Endpoint | Público | CUSTOMER | SELLER | ADMIN |
|---|---|---|---|---|
| GET /users/me | — | ✅ | ✅ | ✅ |
| PATCH /users/me | — | ✅ | ✅ | ✅ |
| POST /users/become-seller | — | ✅ | — | — |
| GET /users | — | — | — | ✅ |
| PATCH /users/:id/suspend | — | — | — | ✅ |

### Produtos
| Endpoint | Público | CUSTOMER | SELLER | ADMIN |
|---|---|---|---|---|
| GET /products | ✅ | — | — | — |
| GET /products/:id | ✅ | — | — | — |
| POST /products | — | — | ✅ | — |
| PATCH /products/:id | — | — | ✅ (dono) | ✅ |
| DELETE /products/:id | — | — | ✅ (dono) | ✅ |

### Carrinho
| Endpoint | Público | CUSTOMER | SELLER | ADMIN |
|---|---|---|---|---|
| GET /cart | — | ✅ | ✅ | — |
| POST /cart/items | — | ✅ | ✅ | — |
| PATCH /cart/items/:id | — | ✅ | ✅ | — |
| DELETE /cart/items/:id | — | ✅ | ✅ | — |

### Pedidos
| Endpoint | Público | CUSTOMER | SELLER | ADMIN |
|---|---|---|---|---|
| POST /orders/checkout | — | ✅ | ✅ | — |
| GET /orders | — | ✅ (próprios) | ✅ (próprios) | ✅ (todos) |
| GET /orders/:id | — | ✅ (dono) | ✅ (se tem item) | ✅ |
| PATCH /orders/:id/cancel | — | ✅ (dono) | — | ✅ |
| PATCH /orders/:id/status | — | — | ✅ (se tem item) | ✅ |

### Carteira (Vendedor)
| Endpoint | Público | CUSTOMER | SELLER | ADMIN |
|---|---|---|---|---|
| GET /wallet | — | — | ✅ | — |
| GET /wallet/transactions | — | — | ✅ | — |
| POST /wallet/withdrawals | — | — | ✅ | — |
| PATCH /withdrawals/:id | — | — | — | ✅ |

---

## Middlewares

### `authMiddleware`

Verifica se a requisição tem um JWT válido. Deve ser aplicado em todas as rotas protegidas.

```
req → [authMiddleware] → req.user = { id, role } → next()
```

Se não há token ou token inválido: `401 Unauthorized`
Se token expirado: `401 Unauthorized` (cliente deve usar `/auth/refresh`)

### `requireRole(...roles)`

Verifica se o usuário autenticado tem o role necessário. Sempre vem **depois** do `authMiddleware`.

```
[authMiddleware] → [requireRole('ADMIN')] → controller
```

Se role não permitido: `403 Forbidden`

**Exemplo de uso nas rotas:**
```typescript
// Rota pública
router.get('/products', listProductsController)

// Apenas autenticados
router.get('/cart', authMiddleware, getCartController)

// Apenas SELLERs
router.post('/products', authMiddleware, requireRole('SELLER'), createProductController)

// Apenas ADMINs
router.get('/users', authMiddleware, requireRole('ADMIN'), listUsersController)

// Múltiplos roles permitidos
router.patch('/orders/:id/status', authMiddleware, requireRole('SELLER', 'ADMIN'), updateOrderStatusController)
```

### `requireOwnership(resourceType)`

Verifica se o usuário autenticado é dono do recurso. Necessário para casos como "editar apenas o próprio produto".

**Lógica:**
1. Buscar o recurso pelo `:id` da rota
2. Comparar o `owner_id` do recurso com `req.user.id`
3. Admins bypassam essa verificação

Se não é dono: `403 Forbidden`
Se recurso não existe: `404 Not Found`

---

## Regras especiais

### Vendedor comprando seus próprios produtos
- Impedido no momento do checkout
- O Service deve verificar se algum `cart_item` tem `product.seller_id === req.user.seller_profile.id`

### Seller atualizando status do pedido
- Um SELLER só pode atualizar pedidos que contenham pelo menos um item do qual ele é vendedor
- Ele só muda o status dos seus próprios `order_items`, não do pedido inteiro (na prática, o pedido agrupa, mas o fluxo operacional é por vendedor)

---

## Próximos documentos

- [Regras de Negócio →](../business-rules/index.md)
- [Fase 3 do Guia (Auth) →](../../learning-guide/phase-3-auth.md)
