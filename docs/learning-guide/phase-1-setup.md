# Fase 1 — Setup do Projeto

← [Roadmap](roadmap.md) | Próxima: [Fase 2 →](phase-2-database.md)

**Foco:** configurar o ambiente, entender a estrutura de pastas e fazer o servidor responder.

---

## Pré-requisitos

- Node.js 20+ instalado
- Docker Desktop instalado (para o PostgreSQL)
- VS Code com extensões: ESLint, Prettier, Prisma

---

## O que você vai aprender

- Como inicializar um projeto Node.js com TypeScript do zero
- Como configurar o compilador TypeScript (`tsconfig.json`)
- Como estruturar pastas por módulos de domínio
- Como criar um servidor Express básico
- Como usar variáveis de ambiente com tipagem
- Como subir um banco de dados local com Docker

---

## Passos

### 1. Inicializar o projeto

```bash
mkdir marketplace-study && cd marketplace-study
git init
npm init -y
```

### 2. Instalar TypeScript e Express

```bash
npm install express
npm install -D typescript@^5.6.0 ts-node-dev @types/express @types/node
```

> Use TypeScript `^5.6.0` (não a `7.x`). O `@typescript-eslint/parser` (instalado no passo 9) ainda não suporta TypeScript 7, e a instalação do ESLint falha com erro `ERESOLVE` se você estiver numa versão mais nova.

### 3. Criar o `tsconfig.json`

Copie a configuração do documento → [Tech Stack](../technical/tech-stack.md#tsconfigjson-referência)

Leia cada opção do `tsconfig.json` e entenda o que faz. Em especial:
- `strict: true` — por que isso é importante?
- `target: ES2022` — o que isso afeta?
- `rootDir` e `outDir` — como o compilador usa esses caminhos?

### 4. Criar a estrutura de pastas

Crie a estrutura descrita em → [Arquitetura](../technical/architecture.md#estrutura-de-pastas)

Por enquanto, crie apenas os diretórios. Os arquivos virão nas fases seguintes.

### 5. Criar o servidor Express mínimo

Crie `src/app.ts`:
```typescript
import express from 'express'

const app = express()
app.use(express.json())

app.get('/health', (req, res) => {
  res.json({ status: 'ok' })
})

export { app }
```

Crie `src/server.ts`:
```typescript
import { app } from './app'

const PORT = process.env.PORT ?? 3000

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`)
})
```

### 6. Adicionar scripts ao `package.json`

```json
{
  "scripts": {
    "dev": "ts-node-dev --respawn --transpile-only src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

### 7. Configurar variáveis de ambiente

Instale `dotenv` e `zod`:
```bash
npm install dotenv zod
```

Crie `.env` (copie de `.env.example` → [Tech Stack](../technical/tech-stack.md#envexample-referência))

Crie `src/config/env.ts` para tipagem das variáveis:
```typescript
import 'dotenv/config'
import { z } from 'zod'

const envSchema = z.object({
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  JWT_ACCESS_EXPIRES_IN: z.string().default('15m'),
  JWT_REFRESH_EXPIRES_IN: z.string().default('7d'),
  PLATFORM_FEE_PERCENTAGE: z.coerce.number().default(10),
})

export const env = envSchema.parse(process.env)
```

> Ao usar `env.PORT` no código, o TypeScript sabe que é um `number`. Sem isso, `process.env.PORT` sempre seria `string | undefined`.

### 8. Subir o banco de dados com Docker

Crie `docker-compose.yml` (atenção ao nome: hífen, não ponto) → [Tech Stack](../technical/tech-stack.md#docker-composeyml-referência)

```bash
docker compose up -d
```

> Comando moderno é `docker compose` (com espaço), não `docker-compose` (com hífen). Ambos funcionam com Docker Desktop atualizado, mas prefira o com espaço.

Verifique se o banco está rodando:
```bash
docker compose ps
```

Se a tabela vier vazia (sem nenhuma linha abaixo do cabeçalho), o container não subiu. Confira se:

- Você está na pasta raiz do projeto (onde está o `docker-compose.yml`)
- O Docker Desktop está aberto e rodando

Para ver o que aconteceu, rode sem o `-d` (mostra os logs em tempo real) ou liste todos os containers, incluindo os parados:
```bash
docker compose up
docker ps -a
```

### 9. Configurar ESLint e Prettier

```bash
npm install -D eslint prettier @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-config-prettier
```

Pesquise como criar `.eslintrc.json` e `.prettierrc` básicos para TypeScript.

---

## Resultado Esperado

Ao final desta fase:

- [ ] `npm run dev` inicia o servidor sem erros
- [ ] `GET http://localhost:3000/health` retorna `{ "status": "ok" }`
- [ ] Banco PostgreSQL está rodando no Docker
- [ ] Erro de TypeScript aparece no VS Code ao fazer algo errado
- [ ] Variável de ambiente sem `DATABASE_URL` no `.env` causa erro de startup (Zod lança exceção)

---

## Conceitos para pesquisar

- Como o TypeScript é diferente de JavaScript em tempo de compilação vs runtime
- O que é `ts-node-dev` e por que é mais rápido que `ts-node` para desenvolvimento
- O que são módulos CommonJS vs ESModules no Node.js
- Como o Express processa middlewares em cadeia

> 📚 Essas perguntas (+ uma explicação de por que a arquitetura do projeto é assim) têm uma aula completa em → [Fase 1 Extra — Aula dos Conceitos](phase-1-setup-conceitos.md). Não é pré-requisito pra avançar, é conteúdo complementar pra quando bater a curiosidade.

---

## Próximo passo

[Fase 2 — Banco de Dados →](phase-2-database.md)
