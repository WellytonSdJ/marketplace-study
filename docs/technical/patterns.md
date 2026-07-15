# Padrões de Projeto

← [README](../README.md) | [Arquitetura](architecture.md)

---

## Repository Pattern

**Problema:** o Service não deve saber se os dados vêm de um ORM, SQL puro, ou de qualquer outra fonte.

**Solução:** definir uma **interface** que o Service conhece, e criar implementações separadas para cada tecnologia.

```typescript
// Contrato — o Service depende disso
interface IUserRepository {
  findById(id: string): Promise<User | null>
  findByEmail(email: string): Promise<User | null>
  create(data: CreateUserData): Promise<User>
  update(id: string, data: UpdateUserData): Promise<User>
}

// Implementação Prisma
class UserRepository implements IUserRepository {
  async findByEmail(email: string) {
    return prisma.user.findUnique({ where: { email } })
  }
  // ...
}

// Implementação SQL puro
class UserRepositoryRaw implements IUserRepository {
  async findByEmail(email: string) {
    const result = await db.query(
      'SELECT * FROM users WHERE email = $1',
      [email]
    )
    return result.rows[0] ?? null
  }
  // ...
}
```

**Benefício para o estudo:** você pode implementar as duas versões e comparar como o Prisma esconde o SQL que você escreve manualmente.

---

## Service Layer

**Problema:** controllers ficam gordos com lógica de negócio, difíceis de testar e de reutilizar.

**Solução:** toda lógica fica no Service. O Controller só faz três coisas: extrair dados da requisição, chamar o Service, e formatar a resposta.

```typescript
// Controller — fino, sem lógica
class UserController {
  async register(req: Request, res: Response) {
    const dto = CreateUserSchema.parse(req.body) // valida
    const user = await this.userService.register(dto) // delega
    return res.status(201).json(user) // responde
  }
}

// Service — toda a lógica aqui
class UserService {
  async register(dto: CreateUserDTO) {
    const exists = await this.userRepo.findByEmail(dto.email)
    if (exists) throw new ConflictError('E-mail já cadastrado')

    const hash = await bcrypt.hash(dto.password, 12)
    return this.userRepo.create({ ...dto, passwordHash: hash })
  }
}
```

---

## DTO (Data Transfer Object)

**Problema:** você precisa controlar exatamente o que entra e o que sai da API, sem expor campos internos (como `password_hash`).

**Solução:** usar Zod para definir schemas de entrada e tipos TypeScript para saída.

```typescript
// Schema de entrada (valida e parseia o request body)
const CreateUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  password: z.string().min(8).regex(/[A-Z]/).regex(/[0-9]/),
})
type CreateUserDTO = z.infer<typeof CreateUserSchema>

// Tipo de saída (o que a API retorna — nunca inclui password_hash)
type UserResponseDTO = {
  id: string
  name: string
  email: string
  role: UserRole
  createdAt: Date
}

// Função que converte a entidade do banco para o DTO de resposta
function toUserResponse(user: User): UserResponseDTO {
  return {
    id: user.id,
    name: user.name,
    email: user.email,
    role: user.role,
    createdAt: user.createdAt,
  }
}
```

---

## Custom Error Classes

**Problema:** lançar erros genéricos (`throw new Error('not found')`) dificulta o tratamento centralizado e a formatação de resposta HTTP.

**Solução:** criar classes de erro tipadas com `statusCode`.

```typescript
// Classe base
class AppError extends Error {
  constructor(
    public readonly message: string,
    public readonly statusCode: number,
    public readonly code?: string,
  ) {
    super(message)
  }
}

// Especializações
class NotFoundError extends AppError {
  constructor(message = 'Recurso não encontrado') {
    super(message, 404, 'NOT_FOUND')
  }
}

class ConflictError extends AppError {
  constructor(message: string) {
    super(message, 409, 'CONFLICT')
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Não autenticado') {
    super(message, 401, 'UNAUTHORIZED')
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Sem permissão') {
    super(message, 403, 'FORBIDDEN')
  }
}

class ValidationError extends AppError {
  constructor(public readonly errors: ZodIssue[]) {
    super('Dados inválidos', 422, 'VALIDATION_ERROR')
  }
}
```

**Middleware global que captura tudo:**
```typescript
function errorMiddleware(err: Error, req: Request, res: Response, next: NextFunction) {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      code: err.code,
      message: err.message,
    })
  }

  // Erro inesperado
  console.error(err)
  return res.status(500).json({ code: 'INTERNAL_ERROR', message: 'Erro interno' })
}
```

---

## Factory / Dependency Injection Manual

**Problema:** como conectar Service com Repository sem acoplamento direto?

**Solução simples (sem framework DI):** uma função factory que monta as dependências.

```typescript
// src/modules/users/user.factory.ts
export function makeUserService() {
  const repository = new UserRepository()          // ou UserRepositoryRaw()
  return new UserService(repository)
}

export function makeUserController() {
  const service = makeUserService()
  return new UserController(service)
}

// src/modules/users/user.routes.ts
const controller = makeUserController()
router.post('/register', (req, res) => controller.register(req, res))
```

Isso permite trocar `UserRepository` por `UserRepositoryRaw` em um único lugar.

---

## Próximos documentos

- [Arquitetura →](architecture.md)
- [Fase 2 do Guia →](../learning-guide/phase-2-database.md)
