# Fase 3 — Autenticação

← [Fase 2](phase-2-database.md) | [Roadmap](roadmap.md) | Próxima: [Fase 4 →](phase-4-products.md)

**Foco:** implementar registro, login, JWT e middleware de autenticação.

---

## O que você vai aprender

- Como fazer hash de senha com bcrypt
- Como gerar e verificar JWTs
- Como implementar o padrão Controller → Service → Repository
- Como criar middlewares de autenticação no Express
- Por que refresh tokens existem e como implementá-los de forma segura
- Como proteger rotas

---

## Leitura Obrigatória Antes de Codar

- [Autenticação (técnico)](../technical/api/authentication.md) — fluxos, endpoints, segurança
- [Regras de Usuários](../technical/business-rules/users.md) — RN-U01 a RN-U09
- [Padrões de Projeto](../technical/patterns.md) — Repository Pattern, Service Layer, DTOs

---

## Passos

### 1. Instalar dependências

```bash
npm install bcryptjs jsonwebtoken cookie-parser zod
npm install -D @types/bcryptjs @types/jsonwebtoken @types/cookie-parser
```

### 2. Criar as classes de erro

Antes de qualquer lógica, crie `src/shared/errors/`:
- `AppError.ts`
- `NotFoundError.ts`
- `ConflictError.ts`
- `UnauthorizedError.ts`
- `ForbiddenError.ts`
- `ValidationError.ts`

Veja o modelo em → [Padrões de Projeto](../technical/patterns.md#custom-error-classes)

### 3. Criar o middleware de erro global

Crie `src/shared/middlewares/error.middleware.ts`.

Registre no `app.ts` **depois** de todas as rotas:
```typescript
app.use(errorMiddleware)
```

Teste lançando um erro manualmente em `/health` e veja se a resposta é formatada corretamente.

### 4. Criar o módulo `auth`

Crie os arquivos do módulo seguindo a estrutura da [Arquitetura](../technical/architecture.md):
- `src/modules/auth/auth.dto.ts` — schemas Zod para register e login
- `src/modules/auth/auth.service.ts` — lógica de registro, login, refresh, logout
- `src/modules/users/user.repository.ts` — métodos: `findByEmail`, `create`
- `src/modules/auth/auth.controller.ts` — handlers HTTP
- `src/modules/auth/auth.routes.ts` — definição das rotas

### 5. Implementar o registro

No `AuthService.register`:
1. Valide o DTO (já foi validado no controller com Zod, mas valide por segurança no service também)
2. Chame `userRepo.findByEmail` — se existe, lance `ConflictError`
3. Gere o hash: `await bcrypt.hash(dto.password, 12)`
4. Chame `userRepo.create`
5. Retorne o `UserResponseDTO` (sem `passwordHash`)

> **Experimento:** altere o salt rounds de 12 para 4 e para 15 e meça o tempo de execução. Isso mostra por que bcrypt é lento por design.

### 6. Implementar o login

No `AuthService.login`:
1. Busque o usuário pelo e-mail
2. Se não existe, lance `UnauthorizedError` com mensagem genérica ("Credenciais inválidas")
3. Compare a senha: `await bcrypt.compare(dto.password, user.passwordHash)`
4. Se inválida, lance `UnauthorizedError` com a mesma mensagem genérica
5. Verifique `user.status === 'ACTIVE'` — se suspenso, lance `ForbiddenError`
6. Gere o access token:
   ```typescript
   jwt.sign({ sub: user.id, role: user.role }, env.JWT_SECRET, { expiresIn: env.JWT_ACCESS_EXPIRES_IN })
   ```
7. Gere o refresh token e salve o hash no banco

> **Por que a mesma mensagem de erro para "usuário não encontrado" e "senha inválida"?** Veja RN-U em [regras de usuários](../technical/business-rules/users.md).

### 7. Criar o middleware de autenticação

Crie `src/shared/middlewares/auth.middleware.ts`:

```typescript
export function authMiddleware(req: Request, res: Response, next: NextFunction) {
  const authHeader = req.headers.authorization
  if (!authHeader?.startsWith('Bearer ')) {
    throw new UnauthorizedError()
  }

  const token = authHeader.split(' ')[1]

  try {
    const payload = jwt.verify(token, env.JWT_SECRET) as JwtPayload
    req.user = { id: payload.sub!, role: payload.role }
    next()
  } catch {
    throw new UnauthorizedError('Token inválido ou expirado')
  }
}
```

Adicione `req.user` ao tipo global do Express:
```typescript
// src/@types/express/index.d.ts
declare namespace Express {
  interface Request {
    user?: { id: string; role: UserRole }
  }
}
```

### 8. Criar o middleware de role

Crie `src/shared/middlewares/role.middleware.ts`:
```typescript
export function requireRole(...roles: UserRole[]) {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!req.user || !roles.includes(req.user.role)) {
      throw new ForbiddenError()
    }
    next()
  }
}
```

### 9. Implementar refresh token

Crie `src/modules/auth/refresh-token.repository.ts` com métodos para salvar e buscar tokens.

Fluxo completo em → [Autenticação](../technical/api/authentication.md#post-authrefresh)

### 10. Registrar as rotas e testar

Registre as rotas em `src/app.ts` e teste com **Postman** ou **Insomnia**:

```
POST /auth/register  → deve retornar 201 com dados do usuário
POST /auth/login     → deve retornar 200 com accessToken
GET  /health         → com Authorization: Bearer <token> no header
GET  /health         → sem token → deve retornar 401
GET  /health         → com token expirado → deve retornar 401
```

---

## Resultado Esperado

- [ ] `POST /auth/register` cria usuário e retorna dados sem `password_hash`
- [ ] `POST /auth/login` retorna access token válido
- [ ] `authMiddleware` rejeita requisições sem token com 401
- [ ] `authMiddleware` popula `req.user` em requisições com token válido
- [ ] `requireRole('ADMIN')` retorna 403 para usuário com role CUSTOMER
- [ ] Refresh token salvo como hash no banco
- [ ] `POST /auth/logout` remove o refresh token do banco

---

## Conceitos para pesquisar

- O que é JWT e como funciona a assinatura (HS256 vs RS256)?
- O que é o problema de "token revogation" em JWTs?
- Por que cookie HTTP-only é mais seguro que localStorage para o refresh token?
- O que é "timing attack" e como `bcrypt.compare` ajuda a mitigar?
- O que são declaration merging no TypeScript? (para entender o `@types/express/index.d.ts`)

---

## Próximo passo

[Fase 4 — Produtos e Catálogo →](phase-4-products.md)
