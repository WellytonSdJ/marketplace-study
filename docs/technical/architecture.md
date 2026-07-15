# Arquitetura

← [README](../README.md) | [Visão Geral](overview.md) | [Tech Stack](tech-stack.md)

---

## Estilo Arquitetural

**Arquitetura em Camadas (Layered Architecture)** com organização por módulos de domínio.

Cada módulo representa um contexto de negócio independente e contém suas próprias camadas internas.

---

## Camadas

```
Request HTTP
     ↓
[ Controller ]   — recebe a requisição, valida o DTO, devolve a resposta HTTP
     ↓
[  Service   ]   — contém a lógica de negócio, orquestra repositórios
     ↓
[ Repository ]   — acessa o banco de dados (ORM ou SQL puro)
     ↓
[ Database   ]   — PostgreSQL
```

### Regras das camadas

| Camada | Pode depender de | Não pode depender de |
|---|---|---|
| Controller | Service, DTOs | Repository, Database |
| Service | Repository, outros Services | Controller, HTTP |
| Repository | Database client | Service, Controller |

> **Regra de ouro:** lógica de negócio mora no Service. Controller não decide nada. Repository não valida nada.

---

## Estrutura de Pastas

```
marketplace-study/
├── docs/                        ← esta wiki
├── src/
│   ├── modules/
│   │   ├── users/
│   │   │   ├── user.controller.ts
│   │   │   ├── user.service.ts
│   │   │   ├── user.repository.ts       ← versão ORM (Prisma)
│   │   │   ├── user.repository.raw.ts   ← versão SQL puro (pg)
│   │   │   ├── user.dto.ts
│   │   │   ├── user.entity.ts
│   │   │   └── user.routes.ts
│   │   ├── products/
│   │   ├── orders/
│   │   ├── payments/
│   │   └── auth/
│   ├── shared/
│   │   ├── middlewares/
│   │   │   ├── auth.middleware.ts       ← verifica JWT
│   │   │   ├── role.middleware.ts       ← verifica role/permissão
│   │   │   └── error.middleware.ts      ← handler global de erros
│   │   ├── errors/
│   │   │   ├── AppError.ts              ← classe base de erro
│   │   │   ├── NotFoundError.ts
│   │   │   ├── UnauthorizedError.ts
│   │   │   └── ValidationError.ts
│   │   ├── validators/
│   │   │   └── zod.validator.ts
│   │   └── database/
│   │       ├── prisma.client.ts         ← instância do Prisma
│   │       └── pg.client.ts             ← instância do node-postgres
│   ├── config/
│   │   └── env.ts                       ← variáveis de ambiente tipadas
│   ├── app.ts                           ← configura Express + middlewares
│   └── server.ts                        ← inicia o servidor
├── prisma/
│   └── schema.prisma
├── sql/
│   ├── migrations/                      ← migrations em SQL puro
│   └── seeds/                           ← dados iniciais
├── tests/
│   ├── unit/
│   └── integration/
├── .env.example
├── docker-compose.yml
├── tsconfig.json
└── package.json
```

---

## Padrões Aplicados

### Repository Pattern
Cada módulo tem um repositório que abstrai o acesso ao banco. O Service não sabe se os dados vêm do Prisma ou de SQL puro — ele só chama o repositório.

```
interface IUserRepository {
  findById(id: string): Promise<User | null>
  findByEmail(email: string): Promise<User | null>
  create(data: CreateUserDTO): Promise<User>
  update(id: string, data: UpdateUserDTO): Promise<User>
}

// Implementação com Prisma
class UserRepository implements IUserRepository { ... }

// Implementação com SQL puro
class UserRepositoryRaw implements IUserRepository { ... }
```

Ver detalhes → [Padrões de Projeto](patterns.md)

### DTO (Data Transfer Object)
Objetos que definem o formato dos dados na entrada e saída da API. Validados com Zod.

```
// Entrada (request body)
type CreateUserDTO = {
  name: string
  email: string
  password: string
}

// Saída (response) — nunca expõe password_hash
type UserResponseDTO = {
  id: string
  name: string
  email: string
  role: UserRole
  createdAt: Date
}
```

### Error Handling Centralizado
Todos os erros são instâncias de `AppError` (com `statusCode` e `message`). Um middleware global captura e formata a resposta.

```
// Em qualquer service:
throw new NotFoundError('Produto não encontrado')

// O middleware global devolve:
{ "error": "Produto não encontrado", "statusCode": 404 }
```

---

## Roteamento

Cada módulo registra suas próprias rotas e as expõe para o `app.ts` montar.

```
// src/app.ts
app.use('/auth', authRoutes)
app.use('/users', userRoutes)
app.use('/products', productRoutes)
app.use('/orders', orderRoutes)
app.use('/payments', paymentRoutes)
app.use('/wallet', walletRoutes)
```

---

## Dual Repository: ORM vs SQL Puro

Para cada módulo, existirão **duas implementações do repositório**:

| Arquivo | Tecnologia | Objetivo |
|---|---|---|
| `user.repository.ts` | Prisma (ORM) | Aprender como ORMs abstraem SQL |
| `user.repository.raw.ts` | node-postgres | Aprender SQL de verdade |

As duas implementam a mesma interface. Você pode trocar uma pela outra sem mudar nada no Service.

Ver detalhes → [Tech Stack](tech-stack.md)

---

## Próximos documentos

- [Tech Stack →](tech-stack.md)
- [Schema do Banco →](database/schema.md)
- [Padrões de Projeto →](patterns.md)
