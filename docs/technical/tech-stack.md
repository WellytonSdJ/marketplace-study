# Tech Stack

← [README](../README.md) | [Arquitetura](architecture.md)

---

## Visão Geral

| Categoria | Tecnologia | Versão mínima |
|---|---|---|
| Runtime | Node.js | 20 LTS |
| Linguagem | TypeScript | 5.x |
| Framework HTTP | Express.js | 4.x |
| Banco de Dados | PostgreSQL | 16 |
| ORM | Prisma | 5.x |
| SQL direto | node-postgres (`pg`) | 8.x |
| Autenticação | jsonwebtoken | 9.x |
| Hash de senha | bcryptjs | 2.x |
| Validação | Zod | 3.x |
| Ambiente | dotenv | 16.x |
| Testes | Jest + Supertest | — |
| Container DB | Docker + docker-compose | — |
| Linting | ESLint + Prettier | — |

---

## Por que cada escolha

### Node.js + TypeScript
TypeScript adiciona tipagem estática ao JavaScript, eliminando uma classe inteira de bugs em runtime. Para estudo, força você a pensar em contratos entre camadas (interfaces, tipos de retorno).

### Express.js
Framework minimalista e sem opinião. Você monta tudo do zero — routing, middlewares, error handling — o que é ideal para aprender como um servidor HTTP funciona de verdade. Alternativa mais moderna: Fastify (mais rápido, schemas nativos).

### PostgreSQL
Banco relacional robusto, open source e com suporte excelente a recursos avançados (CTEs, window functions, JSONB, transações). É o padrão de mercado para aplicações sérias.

### Prisma (ORM)
ORM de primeira classe para TypeScript. Gera tipos automaticamente a partir do schema. Facilita o dia a dia, mas pode esconder o que acontece no banco. Por isso usaremos os dois.

### node-postgres (`pg`)
Cliente direto para PostgreSQL. Você escreve SQL puro e lida com os resultados manualmente. Ensina como o banco realmente funciona, como preparar queries com segurança (parameterized queries) e como lidar com transações.

### jsonwebtoken
Implementação de JWT (JSON Web Tokens) para Node.js. Você vai aprender a assinar, verificar e decodificar tokens.

### bcryptjs
Biblioteca de hashing de senhas. Usa o algoritmo bcrypt, que é lento por design (dificulta ataques de força bruta). Nunca armazene senha em texto puro.

### Zod
Biblioteca de validação e parsing de schemas com TypeScript-first. Valida dados de entrada (request body, query params) e gera tipos TypeScript a partir dos schemas. Substitui soluções como Joi.

### Docker + docker-compose
Sobe o PostgreSQL localmente sem instalar nada no sistema operacional. O arquivo `docker-compose.yml` define o banco, porta, usuário e senha.

---

## Setup Inicial de Dependências

```bash
# Dependências de produção
npm install express prisma @prisma/client pg bcryptjs jsonwebtoken zod dotenv

# Tipos TypeScript
npm install -D @types/express @types/pg @types/bcryptjs @types/jsonwebtoken

# Dev tools
npm install -D typescript ts-node-dev eslint prettier jest ts-jest @types/jest supertest @types/supertest
```

---

## docker-compose.yml (referência)

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: marketplace
      POSTGRES_PASSWORD: marketplace123
      POSTGRES_DB: marketplace_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## .env.example (referência)

```env
# Servidor
PORT=3000
NODE_ENV=development

# Banco de dados
DATABASE_URL=postgresql://marketplace:marketplace123@localhost:5432/marketplace_db

# JWT
JWT_SECRET=sua-chave-super-secreta-aqui
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Plataforma
PLATFORM_FEE_PERCENTAGE=10
```

---

## tsconfig.json (referência)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

> `"strict": true` habilita todas as verificações rígidas do TypeScript. Vai dar mais erros no início, mas vai te forçar a escrever código mais correto.

---

## Próximos documentos

- [Arquitetura →](architecture.md)
- [Schema do Banco →](database/schema.md)
- [Fase 1 do Guia →](../learning-guide/phase-1-setup.md)
