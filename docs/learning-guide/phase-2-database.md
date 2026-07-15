# Fase 2 — Banco de Dados

← [Fase 1](phase-1-setup.md) | [Roadmap](roadmap.md) | Próxima: [Fase 3 →](phase-3-auth.md)

**Foco:** criar o banco de dados em SQL puro, entender cada decisão, depois recriar com Prisma.

---

## O que você vai aprender

- Como criar tabelas, constraints, índices e tipos ENUM no PostgreSQL
- Por que usamos `UUID` em vez de `SERIAL` como chave primária
- O que são foreign keys e como elas garantem integridade referencial
- A diferença entre `ON DELETE CASCADE`, `SET NULL` e `RESTRICT`
- O que é normalização de banco de dados
- Como o Prisma traduz o schema SQL para código TypeScript
- Como rodar migrations

---

## Parte 1 — SQL Puro

### Passo 1: Leia o schema completo

Leia → [Schema do Banco](../technical/database/schema.md)

Para cada tabela, pergunte:
- Por que esses campos existem?
- Por que essa constraint foi adicionada?
- Qual é a relação com outras tabelas?

Leia também → [Entidades](../technical/database/entities.md) para entender o *porquê* de cada campo.

### Passo 2: Execute o schema no banco

Crie `sql/migrations/001_initial_schema.sql` com todo o DDL do schema.

Conecte ao banco e execute:
```bash
docker exec -it <nome-do-container> psql -U marketplace -d marketplace_db
```

Ou use uma ferramenta GUI como **DBeaver** ou **TablePlus** (recomendado para visualizar as relações).

Execute o arquivo:
```sql
\i /caminho/para/001_initial_schema.sql
```

### Passo 3: Verifique o schema criado

```sql
-- Liste todas as tabelas
\dt

-- Veja a estrutura de uma tabela
\d users

-- Veja todos os índices
\di

-- Veja os tipos ENUM criados
\dT
```

### Passo 4: Crie seeds de dados

Crie `sql/seeds/001_seed_data.sql` com dados iniciais para testar:
- 1 usuário ADMIN
- 2 usuários CUSTOMER
- 1 usuário SELLER com seller_profile
- 3 categorias (2 raiz, 1 subcategoria)
- 3 produtos

Use `INSERT INTO ... VALUES (...)` manualmente. Isso te força a entender as dependências entre tabelas (você precisa criar o user antes do seller_profile, etc.).

### Passo 5: Escreva queries manualmente

Escreva as seguintes queries e salve em `sql/queries/` para referência futura:

```sql
-- 1. Listar todos os produtos ativos com categoria e loja
-- 2. Buscar um produto por ID com todas as suas imagens
-- 3. Listar pedidos de um cliente com itens e total
-- 4. Saldo atual de um vendedor
-- 5. Histórico de transações de uma carteira
-- 6. Produtos de um vendedor com quantidade de vendas (JOIN com order_items)
```

---

## Parte 2 — Prisma (ORM)

### Passo 6: Instalar o Prisma

```bash
npm install prisma @prisma/client
npx prisma init
```

Isso cria o arquivo `prisma/schema.prisma` e adiciona `DATABASE_URL` ao `.env`.

### Passo 7: Modelar o schema no Prisma

Traduza o SQL que você escreveu para a sintaxe do Prisma. Exemplo:

```prisma
// SQL:
// CREATE TYPE user_role AS ENUM ('CUSTOMER', 'SELLER', 'ADMIN');
// CREATE TABLE users (id UUID PRIMARY KEY DEFAULT gen_random_uuid(), ...)

enum UserRole {
  CUSTOMER
  SELLER
  ADMIN
}

model User {
  id           String     @id @default(uuid())
  name         String     @db.VarChar(100)
  email        String     @unique @db.VarChar(255)
  passwordHash String     @map("password_hash") @db.VarChar(255)
  role         UserRole   @default(CUSTOMER)
  status       UserStatus @default(ACTIVE)
  createdAt    DateTime   @default(now()) @map("created_at")
  updatedAt    DateTime   @updatedAt @map("updated_at")

  @@map("users")
}
```

> Compare a sintaxe Prisma com o SQL equivalente. O `@map` e `@@map` garantem que o Prisma use os nomes de colunas do banco em snake_case enquanto o TypeScript usa camelCase.

### Passo 8: Rodar a migration

Em vez de criar um novo banco, instrua o Prisma a usar o banco já existente (que você criou com SQL puro):

```bash
# Cria a migration sem rodar (para inspecionar)
npx prisma migrate dev --name initial --create-only

# Aplica a migration
npx prisma migrate dev
```

> **Atenção:** se o banco já tem tabelas, o Prisma pode conflitar. Neste caso de estudo, você pode dropar e recriar com o Prisma a partir do schema — ou usar `prisma db pull` para importar o schema existente.

### Passo 9: Gerar o client Prisma

```bash
npx prisma generate
```

Isso gera tipos TypeScript automaticamente. Abra `node_modules/@prisma/client` e veja o que foi gerado — especialmente os tipos das entidades.

### Passo 10: Criar o client singleton

Crie `src/shared/database/prisma.client.ts`:
```typescript
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient }

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: ['query', 'error', 'warn'],
  })

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

> O padrão com `globalThis` evita criar múltiplas instâncias do Prisma em desenvolvimento (onde o hot-reload pode recriar o módulo).

### Passo 11: Criar o client node-postgres

Crie `src/shared/database/pg.client.ts`:
```typescript
import { Pool } from 'pg'
import { env } from '../../config/env'

export const db = new Pool({
  connectionString: env.DATABASE_URL,
})
```

---

## Comparação: ORM vs SQL Puro

Implemente a mesma query das duas formas e compare:

**Buscar usuário por email:**

```typescript
// Prisma (ORM)
const user = await prisma.user.findUnique({
  where: { email }
})

// SQL puro (pg)
const result = await db.query(
  'SELECT * FROM users WHERE email = $1',
  [email]
)
const user = result.rows[0] ?? null
```

**Diferenças que você vai perceber:**
- O Prisma retorna objetos TypeScript tipados automaticamente
- O SQL puro retorna `any[]` em `result.rows` — você precisa tipar manualmente
- O Prisma gera a query SQL internamente (você pode ver com `log: ['query']`)
- O SQL puro é mais verboso, mas você controla 100% da query

---

## Resultado Esperado

- [ ] Banco criado com SQL puro, todas as tabelas existem
- [ ] Seeds rodados, dados de teste inseridos
- [ ] Queries manuais escritas e funcionando no cliente SQL
- [ ] Schema Prisma completo e sem erros (`npx prisma validate`)
- [ ] `npx prisma studio` abre e mostra os dados
- [ ] `prisma.client.ts` e `pg.client.ts` funcionam sem erro

---

## Conceitos para pesquisar

- O que é normalização de banco de dados (1NF, 2NF, 3NF)?
- Por que `UUID` é melhor que `SERIAL` em sistemas distribuídos?
- O que são `parameterized queries` e por que previnem SQL injection?
- O que é um índice e quando usá-lo?
- O que é `ACID` em transações SQL?
- O que é `ON DELETE CASCADE` vs `RESTRICT`?

> 📚 Essas 6 perguntas têm uma aula completa (com exemplos do nosso schema, analogias e exercícios) em → [Fase 2 Extra — Aula dos Conceitos](phase-2-database-conceitos.md). Não é pré-requisito pra avançar, é conteúdo complementar pra quando bater a curiosidade.

---

## Próximo passo

[Fase 3 — Autenticação →](phase-3-auth.md)
