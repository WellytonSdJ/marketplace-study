# Fase 7 — Avançado e Qualidade

← [Fase 6](phase-6-payments.md) | [Roadmap](roadmap.md)

**Foco:** tornar o projeto production-ready com testes, error handling robusto, logging e jobs.

---

## O que você vai aprender

- Como escrever testes unitários para Services (sem banco de dados)
- Como escrever testes de integração que testam a API de ponta a ponta
- Como estruturar logging em uma API
- Como implementar jobs periódicos
- Rate limiting e proteção básica da API

---

## Esta fase não tem ordem fixa

Escolha as seções na ordem que mais te interessar. Cada seção é independente.

---

## Seção A — Testes Unitários

**O que testar:** Services. Não controllers, não repositórios.

**Estratégia:** mockar os repositórios para que o teste não precise de banco de dados.

```typescript
// tests/unit/auth.service.test.ts

describe('AuthService.register', () => {
  let authService: AuthService
  let mockUserRepo: jest.Mocked<IUserRepository>

  beforeEach(() => {
    mockUserRepo = {
      findByEmail: jest.fn(),
      create: jest.fn(),
      // ...outros métodos
    }
    authService = new AuthService(mockUserRepo)
  })

  it('deve lançar ConflictError se e-mail já existe', async () => {
    mockUserRepo.findByEmail.mockResolvedValue({ id: '1', email: 'test@test.com' } as User)

    await expect(
      authService.register({ name: 'Test', email: 'test@test.com', password: 'Abc12345' })
    ).rejects.toThrow(ConflictError)
  })

  it('deve criar usuário com senha hasheada', async () => {
    mockUserRepo.findByEmail.mockResolvedValue(null)
    mockUserRepo.create.mockResolvedValue({ id: '1', email: 'test@test.com' } as User)

    await authService.register({ name: 'Test', email: 'test@test.com', password: 'Abc12345' })

    expect(mockUserRepo.create).toHaveBeenCalledWith(
      expect.objectContaining({
        passwordHash: expect.stringMatching(/^\$2[ab]\$/)  // formato bcrypt
      })
    )
  })
})
```

**Casos obrigatórios para testar:**

| Service | Casos |
|---|---|
| AuthService | email duplicado, senha inválida, usuário suspenso |
| ProductService | criação com seller errado, update de produto alheio, deletar produto com pedido |
| OrderService | checkout sem estoque, transição inválida de status, cancelamento fora do prazo |
| WalletService | saque com saldo insuficiente, saque já processado |

---

## Seção B — Testes de Integração

**O que testar:** endpoints HTTP de ponta a ponta, com banco de dados real.

**Estratégia:** usar um banco de teste separado, limpar entre os testes.

```typescript
// tests/integration/auth.test.ts
import request from 'supertest'
import { app } from '../../src/app'
import { prisma } from '../../src/shared/database/prisma.client'

beforeEach(async () => {
  // Limpar banco antes de cada teste
  await prisma.user.deleteMany()
})

afterAll(async () => {
  await prisma.$disconnect()
})

describe('POST /auth/register', () => {
  it('deve retornar 201 com dados do usuário', async () => {
    const response = await request(app)
      .post('/auth/register')
      .send({ name: 'Maria', email: 'maria@test.com', password: 'Abc12345' })

    expect(response.status).toBe(201)
    expect(response.body).toMatchObject({
      name: 'Maria',
      email: 'maria@test.com',
      role: 'CUSTOMER',
    })
    expect(response.body).not.toHaveProperty('passwordHash')
  })

  it('deve retornar 409 se e-mail já existe', async () => {
    await request(app).post('/auth/register')
      .send({ name: 'Maria', email: 'maria@test.com', password: 'Abc12345' })

    const response = await request(app).post('/auth/register')
      .send({ name: 'Outro', email: 'maria@test.com', password: 'Abc12345' })

    expect(response.status).toBe(409)
  })
})
```

Adicione ao `package.json`:
```json
{
  "scripts": {
    "test": "jest",
    "test:unit": "jest tests/unit",
    "test:integration": "jest tests/integration"
  }
}
```

---

## Seção C — Logging

Logging em produção deve ser estruturado (JSON), não só `console.log`.

Instale:
```bash
npm install pino pino-pretty
npm install -D @types/pino
```

Crie `src/shared/logger.ts`:
```typescript
import pino from 'pino'
import { env } from '../config/env'

export const logger = pino({
  level: env.NODE_ENV === 'production' ? 'info' : 'debug',
  transport: env.NODE_ENV !== 'production'
    ? { target: 'pino-pretty' }
    : undefined,
})
```

Use no middleware de erro:
```typescript
function errorMiddleware(err: Error, req: Request, res: Response, next: NextFunction) {
  if (err instanceof AppError) {
    logger.warn({ err, path: req.path, method: req.method }, 'Client error')
    return res.status(err.statusCode).json({ ... })
  }

  logger.error({ err, path: req.path }, 'Unexpected error')
  return res.status(500).json({ ... })
}
```

---

## Seção D — Job de Expiração de Pedidos

Pedidos `PENDING` por mais de 30 minutos devem ser cancelados e o estoque devolvido (RN-O12).

Solução simples sem biblioteca externa:
```typescript
// src/jobs/expire-pending-orders.job.ts
async function expirePendingOrders() {
  const cutoff = new Date(Date.now() - 30 * 60 * 1000)  // 30 min atrás

  const expiredOrders = await prisma.order.findMany({
    where: {
      status: 'PENDING',
      createdAt: { lt: cutoff },
    },
    include: { items: true },
  })

  for (const order of expiredOrders) {
    await orderService.cancel(order.id, 'SYSTEM')
    logger.info({ orderId: order.id }, 'Pedido expirado cancelado')
  }
}

// Rodar a cada 5 minutos
setInterval(expirePendingOrders, 5 * 60 * 1000)
```

Chame no `server.ts` após o servidor iniciar.

> Em produção, use BullMQ (jobs com Redis) ou um cron externo. `setInterval` não sobrevive a restarts e não escala horizontalmente.

---

## Seção E — Rate Limiting

Protege a API contra abusos e ataques de força bruta no login.

```bash
npm install express-rate-limit
```

```typescript
import rateLimit from 'express-rate-limit'

// Rate limit geral
const globalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutos
  max: 100,
  message: { code: 'TOO_MANY_REQUESTS', message: 'Muitas requisições' },
})

// Rate limit mais restrito para login
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,
  message: { code: 'TOO_MANY_REQUESTS', message: 'Muitas tentativas de login' },
})

app.use(globalLimiter)
app.use('/auth/login', authLimiter)
```

---

## Seção F — Melhorias para o CV / Portfólio

Se quiser ir além do escopo básico de estudos:

| Feature | O que aprender |
|---|---|
| Upload de imagens com S3 | Integração com AWS SDK, streams, multipart |
| Notificações por e-mail | Nodemailer, templates, filas de e-mail |
| Refresh token rotation | Segurança avançada de sessão |
| Cache com Redis | Cache-aside pattern, TTL, invalidação |
| Documentação Swagger/OpenAPI | `swagger-jsdoc` + `swagger-ui-express` |
| Deploy na AWS/Render | Docker, variáveis de ambiente em produção |
| CI/CD com GitHub Actions | Automatizar testes e deploy |

---

## Resultado Esperado (mínimo desta fase)

- [ ] Testes unitários dos Services com 100% dos cenários de erro cobertos
- [ ] Testes de integração dos 4 fluxos principais (register, login, checkout, pagamento)
- [ ] Logging estruturado no middleware de erro
- [ ] Job de expiração de pedidos rodando
- [ ] Rate limiting configurado na rota de login

---

## Parabéns

Se você chegou até aqui, você implementou:

- Autenticação JWT completa com refresh tokens
- Sistema de permissões baseado em roles (RBAC)
- Fluxo de compra completo com transações ACID
- Ledger financeiro imutável
- Mesma lógica de negócio rodando com ORM e SQL puro
- Testes unitários e de integração
- Práticas de produção: logging, rate limiting, jobs

Isso é um backend sólido e representa exatamente o que um desenvolvedor backend júnior/pleno deve saber construir.
