# Autenticação

← [README](../../README.md) | [Autorização](authorization.md) | [Entidades](../database/entities.md)

---

## Estratégia

Autenticação baseada em **JWT (JSON Web Token)** com dois tokens:

| Token | Duração | Onde fica | Para que serve |
|---|---|---|---|
| **Access Token** | 15 minutos | Cabeçalho HTTP (`Authorization: Bearer ...`) | Autenticar requisições à API |
| **Refresh Token** | 7 dias | Banco de dados (hash) + cookie HTTP-only | Gerar novo access token sem fazer login novamente |

**Por que dois tokens?**
- O access token é curto para limitar o dano se vazar
- O refresh token permite renovar a sessão sem pedir senha novamente
- Armazenar o refresh no banco permite invalidação (logout, token revogado)

---

## Payload do JWT

```json
{
  "sub": "uuid-do-usuario",
  "role": "CUSTOMER",
  "iat": 1720000000,
  "exp": 1720000900
}
```

- `sub` — subject (id do usuário)
- `role` — papel no sistema (usado pelo middleware de autorização)
- `iat` — issued at (quando foi gerado)
- `exp` — expiration (quando expira)

> Não coloque dados sensíveis no JWT. O payload é apenas codificado em Base64, não criptografado — qualquer pessoa com o token pode ler seu conteúdo.

---

## Endpoints

### POST /auth/register

Cria uma nova conta de usuário.

**Request body:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "SenhaForte123!"
}
```

**Validações:**
- `name`: obrigatório, 2–100 caracteres
- `email`: formato válido, único no banco
- `password`: mínimo 8 caracteres, pelo menos 1 letra maiúscula e 1 número

**Fluxo:**
1. Validar DTO com Zod
2. Verificar se e-mail já existe → `409 Conflict` se sim
3. Gerar hash bcrypt da senha (salt rounds: 12)
4. Criar usuário com `role: CUSTOMER` e `status: ACTIVE`
5. Retornar dados do usuário (sem `password_hash`)

**Response 201:**
```json
{
  "id": "uuid",
  "name": "Maria Silva",
  "email": "maria@email.com",
  "role": "CUSTOMER",
  "createdAt": "2024-01-01T00:00:00Z"
}
```

---

### POST /auth/login

Autentica o usuário e retorna os tokens.

**Request body:**
```json
{
  "email": "maria@email.com",
  "password": "SenhaForte123!"
}
```

**Fluxo:**
1. Buscar usuário pelo e-mail
2. Verificar se `status` é `ACTIVE` → `403 Forbidden` se suspenso
3. Comparar senha com hash via `bcrypt.compare`
4. Gerar access token JWT (15 min)
5. Gerar refresh token (string aleatória de 64 bytes via `crypto.randomBytes`)
6. Salvar hash SHA-256 do refresh token no banco com `expires_at`
7. Retornar access token no body e refresh token em cookie HTTP-only

**Response 200:**
```json
{
  "accessToken": "eyJhbGci...",
  "user": {
    "id": "uuid",
    "name": "Maria Silva",
    "role": "CUSTOMER"
  }
}
```

> O refresh token é enviado via `Set-Cookie: refreshToken=...; HttpOnly; Secure; SameSite=Strict`.  
> Nunca envie o refresh token no body da resposta.

---

### POST /auth/refresh

Gera um novo access token usando o refresh token.

**Input:** cookie `refreshToken`

**Fluxo:**
1. Ler refresh token do cookie
2. Calcular hash SHA-256 do token recebido
3. Buscar no banco pelo hash
4. Verificar se não expirou (`expires_at > NOW()`)
5. Gerar novo access token
6. Retornar novo access token

**Response 200:**
```json
{
  "accessToken": "eyJhbGci..."
}
```

**Por que não girar o refresh token aqui?**
Para simplificar. Em sistemas de produção, implementa-se *refresh token rotation*: cada uso do refresh token gera um novo, invalidando o anterior.

---

### POST /auth/logout

Invalida a sessão atual.

**Input:** cookie `refreshToken`

**Fluxo:**
1. Calcular hash do refresh token
2. Deletar registro do banco
3. Limpar cookie

**Response 204:** sem body

---

## Middleware de Autenticação

Extrai e valida o JWT de todas as rotas protegidas.

```
Authorization: Bearer eyJhbGci...
```

**Lógica:**
1. Verificar se o header `Authorization` existe
2. Extrair o token após `Bearer `
3. Verificar assinatura e expiração com `jwt.verify(token, JWT_SECRET)`
4. Anexar payload decodificado ao objeto `request` (`req.user`)
5. Chamar `next()` ou retornar `401 Unauthorized`

O `req.user` fica disponível para o controller e para o middleware de autorização.

Ver como usar nas rotas → [authorization.md](authorization.md)

---

## Segurança

| Prática | Motivo |
|---|---|
| Hash bcrypt com salt rounds 12 | Dificulta ataques de força bruta |
| JWT com 15 min de expiração | Limita janela de uso se vazar |
| Refresh token como hash no banco | Token real nunca persiste no servidor |
| Cookie HTTP-only | JavaScript no browser não consegue ler o refresh token |
| Mensagem de erro genérica no login | Não revela se o e-mail existe no sistema |

---

## Próximos documentos

- [Autorização e RBAC →](authorization.md)
- [Regras de Usuários →](../business-rules/users.md)
- [Fase 3 do Guia →](../../learning-guide/phase-3-auth.md)
