# Fase 4 — Produtos e Catálogo

← [Fase 3](phase-3-auth.md) | [Roadmap](roadmap.md) | Próxima: [Fase 5 →](phase-5-orders.md)

**Foco:** CRUD completo de produtos, paginação, busca e a comparação ORM vs SQL puro.

---

## O que você vai aprender

- Como implementar o Repository Pattern com duas implementações (Prisma e SQL puro)
- Como fazer paginação eficiente no PostgreSQL
- Como busca full-text funciona no PostgreSQL
- Como proteger rotas com roles e ownership
- Como usar transações no Prisma e no `pg`

---

## Leitura Obrigatória Antes de Codar

- [Regras de Produtos](../technical/business-rules/products.md) — todas as RN-P
- [Autorização](../technical/api/authorization.md) — matriz de permissões para produtos
- [Padrões de Projeto](../technical/patterns.md) — Repository Pattern, Factory

---

## Estrutura do Módulo

```
src/modules/products/
  product.controller.ts
  product.service.ts
  product.repository.ts        ← implementação Prisma
  product.repository.raw.ts    ← implementação SQL puro
  product.dto.ts
  product.entity.ts
  product.routes.ts
  product.factory.ts
```

---

## Passos

### 1. Definir os DTOs

Em `product.dto.ts`, crie com Zod:
- `CreateProductSchema` — name, price, stock_quantity, category_id (opcional), description (opcional)
- `UpdateProductSchema` — todos os campos opcionais (use `.partial()` do Zod)
- `ListProductsQuerySchema` — page, limit, category_id, min_price, max_price, search, seller_id
- `ProductResponseDTO` — tipo TypeScript de saída

### 2. Implementar a interface do repositório

```typescript
interface IProductRepository {
  create(data: CreateProductData): Promise<Product>
  findById(id: string): Promise<Product | null>
  update(id: string, data: UpdateProductData): Promise<Product>
  delete(id: string): Promise<void>
  list(filters: ListProductsFilters): Promise<{ products: Product[]; total: number }>
  findByIdWithDetails(id: string): Promise<ProductWithDetails | null>
  decrementStock(id: string, quantity: number): Promise<void>
  incrementStock(id: string, quantity: number): Promise<void>
}
```

### 3. Implementação Prisma (`product.repository.ts`)

Implemente cada método usando o Prisma Client.

Para o método `list`, use `prisma.product.findMany` com `where`, `skip`, `take` e `include`.

```typescript
async list(filters: ListProductsFilters) {
  const where = {
    status: 'ACTIVE' as const,
    ...(filters.categoryId && { categoryId: filters.categoryId }),
    ...(filters.sellerId && { sellerId: filters.sellerId }),
    ...(filters.minPrice && { price: { gte: filters.minPrice } }),
    ...(filters.maxPrice && { price: { lte: filters.maxPrice } }),
    ...(filters.search && {
      name: { contains: filters.search, mode: 'insensitive' as const }
    }),
  }

  const [products, total] = await prisma.$transaction([
    prisma.product.findMany({
      where,
      skip: (filters.page - 1) * filters.limit,
      take: filters.limit,
      include: { seller: true, category: true, images: { orderBy: { position: 'asc' } } },
      orderBy: { createdAt: 'desc' },
    }),
    prisma.product.count({ where }),
  ])

  return { products, total }
}
```

### 4. Implementação SQL puro (`product.repository.raw.ts`)

Implemente a mesma interface usando queries SQL diretamente.

Para o `list`, você vai aprender a construir queries dinâmicas com parâmetros:

```typescript
async list(filters: ListProductsFilters) {
  const conditions = ['p.status = $1']
  const params: unknown[] = ['ACTIVE']
  let paramCount = 1

  if (filters.categoryId) {
    conditions.push(`p.category_id = $${++paramCount}`)
    params.push(filters.categoryId)
  }

  if (filters.search) {
    conditions.push(`to_tsvector('portuguese', p.name) @@ plainto_tsquery('portuguese', $${++paramCount})`)
    params.push(filters.search)
  }

  const offset = (filters.page - 1) * filters.limit

  const query = `
    SELECT 
      p.*,
      c.name AS category_name,
      sp.store_name
    FROM products p
    LEFT JOIN categories c ON p.category_id = c.id
    JOIN seller_profiles sp ON p.seller_id = sp.id
    WHERE ${conditions.join(' AND ')}
    ORDER BY p.created_at DESC
    LIMIT $${++paramCount} OFFSET $${++paramCount}
  `
  params.push(filters.limit, offset)

  const result = await db.query(query, params)
  // ... count query similar
  return { products: result.rows, total: ... }
}
```

> **Compare as duas implementações:** a SQL pura é mais verbosa mas você vê exatamente o que vai para o banco. Ative os logs do Prisma (`log: ['query']`) e veja o SQL que ele gera.

### 5. Implementar o Service

No `ProductService`, aplique todas as regras de negócio:

- `create`: verificar se `req.user` é SELLER, pegar o `seller_profile` do usuário, calcular status inicial (RN-P06)
- `update`: verificar ownership (RN-P07), calcular novo status de estoque automaticamente (RN-P09, RN-P10)
- `delete`: verificar se tem pedidos associados antes de deletar (RN-P12)
- `list`: sempre filtrar por `status: ACTIVE` no endpoint público

### 6. Implementar o middleware de ownership

No controller de update/delete, antes de chamar o service:

```typescript
// controller
async update(req: Request, res: Response) {
  const product = await this.productService.findById(req.params.id)
  if (!product) throw new NotFoundError('Produto não encontrado')
  
  if (req.user!.role !== 'ADMIN' && product.sellerId !== req.user!.sellerProfileId) {
    throw new ForbiddenError()
  }

  const updated = await this.productService.update(req.params.id, dto)
  return res.json(updated)
}
```

### 7. Criar a factory

```typescript
// product.factory.ts
export function makeProductController(useRaw = false) {
  const repository = useRaw ? new ProductRepositoryRaw() : new ProductRepository()
  const service = new ProductService(repository)
  return new ProductController(service)
}
```

Altere `useRaw` para `true` e veja que tudo continua funcionando — essa é a beleza do Repository Pattern.

### 8. Registrar rotas

```typescript
router.get('/', listProductsController)                              // público
router.get('/:id', getProductController)                             // público
router.post('/', authMiddleware, requireRole('SELLER'), createProductController)
router.patch('/:id', authMiddleware, requireRole('SELLER', 'ADMIN'), updateProductController)
router.delete('/:id', authMiddleware, requireRole('SELLER', 'ADMIN'), deleteProductController)
```

---

## Resultado Esperado

- [ ] `GET /products` retorna lista paginada com `{ data: [...], total, page, limit }`
- [ ] `GET /products?search=notebook` filtra por nome (full-text)
- [ ] `GET /products?min_price=100&max_price=500` filtra por faixa de preço
- [ ] `POST /products` com token de CUSTOMER retorna 403
- [ ] `POST /products` com token de SELLER cria produto e retorna 201
- [ ] `PATCH /products/:id` com token de SELLER diferente do dono retorna 403
- [ ] Atualizar `stock_quantity` para 0 muda `status` para `OUT_OF_STOCK`
- [ ] As duas implementações do repositório funcionam — trocar `useRaw` não quebra nada

---

## Conceitos para pesquisar

- Como funciona paginação com `LIMIT` e `OFFSET` no SQL? Quais são as limitações de performance?
- O que é cursor-based pagination e quando preferi-la ao offset?
- O que é full-text search e como o `to_tsvector` funciona no PostgreSQL?
- O que é SQL injection e como parameterized queries previnem?
- O que significa "denormalizar" dados no banco (veja `seller_id` em `order_items`)?

---

## Próximo passo

[Fase 5 — Pedidos e Compras →](phase-5-orders.md)
