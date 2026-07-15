# Fase 1 (Extra) — Aula dos Conceitos de Setup

← [Fase 1](phase-1-setup.md) | [Roadmap](roadmap.md)

**Isso aqui não é uma etapa obrigatória.** É o complemento — a "aula teórica" que responde as perguntas da seção "Conceitos para pesquisar" da Fase 1, mais uma segunda parte explicando **por que a arquitetura do projeto é assim**. Pule direto pro tópico que te interessa.

Mesmo formato de sempre: explicação curta, exemplo do **nosso próprio código**, analogia, e uma "cutucada" pra testar na prática.

---

## Índice rápido

**Parte 1 — Conceitos técnicos:**

- [1. TypeScript: compilação vs runtime](#1-typescript-compilação-vs-runtime)
- [2. ts-node-dev vs ts-node](#2-ts-node-dev-vs-ts-node)
- [3. CommonJS vs ESModules](#3-commonjs-vs-esmodules)
- [4. Middlewares em cadeia no Express](#4-middlewares-em-cadeia-no-express)
- [5. Bônus: strict, target, rootDir/outDir e Zod](#5-bônus-strict-target-rootdiroutdir-e-zod)

**Parte 2 — Por que essa arquitetura?**

- [6. Camadas: Controller → Service → Repository](#6-camadas-controller--service--repository)
- [7. Por que separar por módulo de domínio, não por camada técnica](#7-por-que-separar-por-módulo-de-domínio-não-por-camada-técnica)
- [8. Repository Pattern e o Dual Repository (Prisma vs SQL puro)](#8-repository-pattern-e-o-dual-repository-prisma-vs-sql-puro)
- [9. app.ts vs server.ts](#9-appts-vs-serverts)
- [10. Error handling centralizado](#10-error-handling-centralizado)
- [11. Perguntas bônus pra ir além](#11-perguntas-bônus-pra-ir-além)

---

## Parte 1 — Conceitos técnicos

### 1. TypeScript: compilação vs runtime

**Em uma frase:** TypeScript só existe **antes** do código rodar. Quando chega no Node, já virou JavaScript puro — os tipos somem completamente.

O `tsc` (TypeScript compiler) faz uma coisa só: checa se os tipos batem, e depois **apaga** todas as anotações de tipo, gerando um `.js` normal. Isso se chama "type erasure".

```typescript
// src/config/env.ts (TypeScript)
const PORT: number = env.PORT
```

vira, depois de compilado:

```javascript
// dist/config/env.js (JavaScript puro)
const PORT = env.PORT
```

Repara: o `: number` simplesmente sumiu. Isso significa que **erro de tipo nunca acontece em runtime** — ele só existe no momento da compilação (ou no editor, que roda o compilador em segundo plano). Se algo passar pelo `tsc` sem erro, mas o dado errado chegar em produção (por exemplo, uma API externa te manda `"3000"` como string em vez de number), o TypeScript **não vai te salvar** — ele já cumpriu seu papel antes disso.

> **Analogia:** TypeScript é como o revisor de um livro antes de mandar pra gráfica. Ele risca, comenta, corrige — mas o livro que **sai impresso** (o `.js`) não tem nenhum post-it colado, nenhuma marcação a lápis. Se depois de impresso alguém arrancar uma página e colar outra (dado errado em runtime), o revisor já foi embora, não tem como ele impedir.

**Cutucada:** roda `npx tsc --showConfig` no projeto pra ver a configuração completa que o TypeScript está realmente usando (incluindo os defaults que você nem escreveu no `tsconfig.json`). Depois, compile o projeto (`npm run build`) e abra um arquivo em `dist/` pra ver o JavaScript "cru" que sobrou.

---

### 2. ts-node-dev vs ts-node

**Em uma frase:** `ts-node` roda TypeScript direto (sem gerar `.js` primeiro), e `ts-node-dev` faz a mesma coisa **mais o watch mode** — reinicia o servidor sozinho quando você salva um arquivo.

O nosso script de dev:

```json
"dev": "ts-node-dev --respawn --transpile-only src/server.ts"
```

Duas flags que fazem toda diferença:

- `--respawn`: mantém o processo "quente" entre reinícios (mais rápido que matar e criar um processo Node do zero a cada salvamento).
- `--transpile-only`: **pula a checagem de tipos** e só transforma TS em JS (transpilação pura). Ou seja, no modo dev, se você escrever um erro de tipo, o servidor **sobe normalmente** — o erro só vai aparecer no seu editor (VS Code) ou quando você rodar `npm run build` de verdade.

Isso é uma troca consciente: checar tipos em todo save deixaria o watch lento. Você abre mão de "checagem de tipo no terminal" em troca de "reinício instantâneo".

> **Analogia:** é a diferença entre revisar cada frase enquanto escreve (lento, mas seguro) e escrever tudo de rascunho primeiro pra manter o fluxo, revisando só no final antes de entregar (`npm run build`). O `--transpile-only` te deixa escrever rápido; a responsabilidade de revisar antes de "entregar" (buildar/commitar) é sua.

**Cutucada:** escreva um erro de tipo de propósito em `src/app.ts` (por exemplo, `const x: number = "oi"`) com o `npm run dev` rodando. Repare que o servidor não quebra. Depois rode `npm run build` e veja o erro aparecer.

---

### 3. CommonJS vs ESModules

**Em uma frase:** são dois sistemas diferentes (e não 100% compatíveis) de organizar `import`/`export` de arquivos no JavaScript. Node nasceu com um (CommonJS) e a linguagem JS moderna adotou outro (ESModules).

| | CommonJS (CJS) | ESModules (ESM) |
|---|---|---|
| Importar | `const x = require('./x')` | `import x from './x'` |
| Exportar | `module.exports = x` | `export default x` |
| Quando carrega | Em tempo de execução (síncrono) | Estaticamente, antes de rodar (permite "tree-shaking") |
| Extensão típica | `.js` (padrão do Node) | `.mjs` ou `.js` com `"type": "module"` no `package.json` |

No nosso projeto, escrevemos sintaxe ESM (`import express from 'express'`), mas o `tsconfig.json` compila isso pra CommonJS por baixo dos panos (é o que a propriedade `module` no tsconfig decide) — porque é o formato que o Node entende nativamente sem configuração extra. Ou seja: **você escreve ESM, mas o que roda de fato pode ser CJS**, dependendo de como o `tsconfig` está configurado.

Isso importa na prática quando você mistura bibliotecas: algumas só existem em CJS, outras só em ESM puro, e ocasionalmente isso gera erros de import que parecem bizarros (`require() of ES Module not supported`, por exemplo).

> **Analogia:** pensa em dois formatos de arquivo de vídeo — um mais antigo e universalmente suportado (CJS), outro mais novo e mais eficiente mas nem todo player toca (ESM). Seu editor de vídeo (TypeScript) deixa você trabalhar num formato e exportar no outro — mas se você tentar abrir o projeto certo no player errado, dá erro.

**Cutucada:** abra o `tsconfig.json` do projeto e ache a linha `"module": "..."`. Pesquise o valor que está lá (provavelmente `commonjs` ou `CommonJS`) e o que ele faz.

---

### 4. Middlewares em cadeia no Express

**Em uma frase:** um middleware é uma função que recebe a requisição, pode fazer algo com ela, e decide se **passa adiante** (chamando `next()`) ou **encerra ali** (respondendo direto).

```typescript
// Exemplo de um middleware de log simples
function logRequest(req, res, next) {
  console.log(`${req.method} ${req.url}`)
  next() // ← sem isso, a requisição TRAVA aqui pra sempre
}

app.use(logRequest)
app.use(express.json())

app.get('/health', (req, res) => {
  res.json({ status: 'ok' })
})
```

A ordem de registro **importa muito**. `express.json()` (que já usamos em [app.ts](phase-1-setup.md#5-criar-o-servidor-express-mínimo)) precisa vir **antes** de qualquer rota que espera ler `req.body` — porque é ele quem "traduz" o corpo bruto da requisição (bytes) em um objeto JavaScript utilizável. Se você registrar uma rota antes do `express.json()`, `req.body` chega `undefined` nela.

Isso vai ficar mais concreto nas próximas fases, quando você criar `auth.middleware.ts` (verifica o JWT) e `role.middleware.ts` (verifica permissão) — eles rodam **em cadeia**, um depois do outro, cada um decidindo se deixa a requisição seguir pro Controller ou se corta ali com um erro 401/403.

> **Analogia:** é uma linha de produção de fábrica. Cada estação (middleware) faz uma etapa (rotular, embalar, inspecionar) e empurra a esteira pra frente (`next()`). Se uma estação nunca empurrar a esteira, o produto fica parado ali pra sempre — é exatamente isso que acontece se você esquecer o `next()`.

**Cutucada:** adicione o `logRequest` do exemplo acima no seu `app.ts`, **antes** de `express.json()`, e faça uma requisição `POST` com corpo JSON. Depois mova ele pra **depois**. Veja se muda alguma coisa no que aparece no console.

---

### 5. Bônus: strict, target, rootDir/outDir e Zod

Pontos que a Fase 1 já menciona mas não explica — resposta rápida de cada um:

**`strict: true`** — na real é um "atalho" que liga várias checagens de uma vez (`strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, entre outras). A mais sentida no dia a dia é `strictNullChecks`: sem ela, `null`/`undefined` podem ser atribuídos em qualquer lugar sem erro — a maior fonte histórica de bugs em JavaScript ("cannot read property of undefined"). Com `strict: true`, o compilador te obriga a tratar esse caso explicitamente.

**`target: ES2022`** — diz ao compilador **até que versão de sintaxe JavaScript** ele pode gerar no `.js` final, assumindo que o ambiente que vai rodar (o Node, no nosso caso) já entende essa versão nativamente. Como rodamos em Node 20+ (que suporta ES2022 tranquilamente), não precisamos que o TypeScript "traduza pra baixo" recursos modernos (como `Array.at()` ou top-level `await`) pra uma sintaxe mais antiga.

**`rootDir` e `outDir`** — dizem ao compilador "de onde ler" (`rootDir`, geralmente `src/`) e "pra onde escrever" (`outDir`, geralmente `dist/`) o resultado compilado, preservando a mesma estrutura de pastas. `src/modules/users/user.controller.ts` vira `dist/modules/users/user.controller.js`.

**Zod no `env.ts`** — o TypeScript garante tipos em **tempo de compilação**, mas `process.env` vem de fora do programa (do sistema operacional), então o compilador não tem como saber se `DATABASE_URL` realmente existe quando o programa roda. É exatamente a lacuna do item 1 (compilação vs runtime): o `envSchema.parse(process.env)` do Zod faz a checagem que o TypeScript **não consegue fazer sozinho** — valida de verdade, em runtime, se as variáveis de ambiente existem e têm o formato esperado, e derruba o app imediatamente se não tiverem (fail-fast, antes de qualquer requisição ser aceita).

---

## Parte 2 — Por que essa arquitetura?

Baseado no [documento técnico de Arquitetura](../technical/architecture.md) — aqui a ideia é explicar o **porquê**, não repetir o **o quê** (isso já está lá).

### 6. Camadas: Controller → Service → Repository

**Em una frase:** cada camada tem uma responsabilidade só, e só pode "conversar" com a camada logo abaixo dela — nunca pular etapas.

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

Por que não deixar o Controller falar direto com o banco (pulando Service e Repository)? Porque, cedo ou tarde, sua "regra de negócio" (ex: "vendedor só pode ter 3 categorias de produto simultâneas") vai precisar ser reaproveitada em outro lugar — um job agendado, um teste automatizado, um outro endpoint. Se essa regra estiver espalhada dentro do Controller (que só existe pra falar HTTP), você não consegue reaproveitar sem duplicar código.

A regra da tabela do documento técnico resume isso:

| Camada | Pode depender de | Não pode depender de |
|---|---|---|
| Controller | Service, DTOs | Repository, Database |
| Service | Repository, outros Services | Controller, HTTP |
| Repository | Database client | Service, Controller |

Repara que é uma via de mão única: `Controller → Service → Repository`. Nunca o contrário. Se o `Repository` chamasse o `Service`, ou o `Service` conhecesse `req`/`res` do Express, a "regra de negócio" ficaria acoplada a detalhes de implementação que não deveriam interessar a ela.

> **Analogia:** é como um restaurante. O garçom (Controller) anota o pedido e leva a resposta pra mesa, mas não cozinha. O cozinheiro (Service) decide como o prato é feito, mas não sai correndo pra estocar ingredientes — quem faz isso é o estoquista (Repository). O garçom nunca vai direto no estoque, e o cozinheiro nunca atende mesa. Cada um só fala com quem está "ao lado" na cadeia.

**Cutucada:** na Fase 3 (Auth), quando você criar `user.controller.ts`, tente **não** importar `prisma` nem `pg.client` diretamente nesse arquivo. Se sentir vontade de fazer isso, é sinal de que a lógica deveria estar no Service ou Repository.

---

### 7. Por que separar por módulo de domínio, não por camada técnica

**Em uma frase:** o projeto organiza pastas por **assunto de negócio** (`users/`, `products/`, `orders/`) em vez de por **tipo técnico de arquivo** (`controllers/`, `services/`, `repositories/`).

Duas formas possíveis de organizar o mesmo projeto:

```
❌ Por camada técnica (não é o que usamos)     ✅ Por módulo de domínio (o que usamos)
src/                                           src/modules/
├── controllers/                               ├── users/
│   ├── user.controller.ts                     │   ├── user.controller.ts
│   └── product.controller.ts                  │   ├── user.service.ts
├── services/                                  │   ├── user.repository.ts
│   ├── user.service.ts                        │   └── user.routes.ts
│   └── product.service.ts                     └── products/
└── repositories/                                  ├── product.controller.ts
    ├── user.repository.ts                          ├── product.service.ts
    └── product.repository.ts                       ├── product.repository.ts
                                                      └── product.routes.ts
```

Na organização por camada técnica, pra entender **tudo** sobre "produtos" você precisa abrir 3 pastas diferentes e caçar o arquivo certo em cada uma. Na organização por módulo (a nossa), tudo que é sobre "produtos" está fisicamente junto, numa pasta só — inclusive o dia em que você quiser deletar o módulo inteiro (ou extraí-lo pra um microsserviço próprio no futuro), é literalmente apagar/mover uma pasta.

Isso também **limita o dano de acoplamento**: como cada módulo tende a ser bem coeso (tudo relacionado mora junto), fica mais fácil perceber quando um módulo está "invadindo" o outro (ex: `orders/` importando direto de dentro de `products/` sem passar por uma interface pública).

> **Analogia:** é a diferença entre organizar uma casa "por cômodo" (quarto, cozinha, sala — cada um com suas próprias coisas) versus organizar "por tipo de objeto" (todos os móveis de madeira da casa numa sala, todos os eletrônicos em outra, independente de onde são usados). Pra montar o quarto todo, você não quer correr a casa inteira catando peças em salas diferentes.

**Cutucada:** quando chegar na Fase 4 (Produtos), compare quantos arquivos você precisa abrir pra entender o fluxo completo de "criar um produto" nesse projeto (organizado por módulo) versus como seria num projeto legado que você conheça organizado por camada técnica.

---

### 8. Repository Pattern e o Dual Repository (Prisma vs SQL puro)

**Em uma frase:** o Repository Pattern esconde **como** os dados são buscados atrás de uma interface fixa — o Service pede "me dá o usuário com esse e-mail" sem saber (nem se importar) se isso vira uma chamada Prisma ou uma query SQL manual.

```typescript
interface IUserRepository {
  findById(id: string): Promise<User | null>
  findByEmail(email: string): Promise<User | null>
  create(data: CreateUserDTO): Promise<User>
  update(id: string, data: UpdateUserDTO): Promise<User>
}

// Implementação com Prisma
class UserRepository implements IUserRepository { /* ... */ }

// Implementação com SQL puro
class UserRepositoryRaw implements IUserRepository { /* ... */ }
```

Isso é o que viabiliza a proposta pedagógica inteira do projeto: como as duas classes implementam a **mesma interface**, o `UserService` chama `this.userRepository.findByEmail(email)` sem precisar saber qual das duas está por trás. Você pode literalmente trocar qual implementação é injetada no Service sem tocar em uma linha da lógica de negócio — é isso que te permite comparar ORM vs SQL puro (como no [Passo de comparação da Fase 2](phase-2-database.md#comparação-orm-vs-sql-puro)) sem duplicar o Service inteiro.

Fora do contexto de estudo, o Repository Pattern também importa por outro motivo bem prático: **testes**. Em um teste unitário do `UserService`, você troca a implementação real por uma versão "fake" em memória, sem precisar de um banco de dados de verdade rodando.

> **Analogia:** pensa numa tomada de energia. Você (o Service) só precisa saber que existe uma tomada padrão (a interface `IUserRepository`) — não importa se a energia vem de uma usina hidrelétrica ou de um gerador a diesel (Prisma ou SQL puro) do outro lado da parede. Trocar a fonte de energia não deveria exigir trocar todos os aparelhos da casa.

**Cutucada:** na Fase 2/4, depois de implementar as duas versões do `user.repository`, tente rodar o mesmo `UserService` trocando manualmente qual repositório ele recebe (via construtor). Confirme que o resultado é idêntico dos dois lados.

---

### 9. app.ts vs server.ts

**Em uma frase:** `app.ts` **configura** o Express (middlewares, rotas) mas não faz ele escutar nenhuma porta; `server.ts` é quem de fato "liga a tomada" (`app.listen(...)`).

```typescript
// src/app.ts — só configuração, nunca "sobe" nada
const app = express()
app.use(express.json())
app.get('/health', (req, res) => res.json({ status: 'ok' }))
export { app }

// src/server.ts — aqui sim o servidor "liga"
import { app } from './app'
app.listen(PORT, () => console.log(`Server running on port ${PORT}`))
```

O motivo principal disso é **testabilidade**. Ferramentas de teste de integração (como `supertest`, que você vai usar na Fase 7) precisam só do objeto `app` configurado — elas simulam requisições HTTP **sem precisar abrir uma porta de rede de verdade**. Se `app.listen(...)` estivesse dentro do mesmo arquivo que a configuração, cada teste literalmente subiria um servidor na porta 3000 (ou precisaria de portas aleatórias, cleanup manual, risco de conflito entre testes rodando em paralelo).

> **Analogia:** `app.ts` é montar o carro na fábrica (motor, rodas, painel — tudo pronto pra rodar). `server.ts` é a chave girando no contato que liga o motor de verdade. Um mecânico testando o painel elétrico do carro não precisa ligar o motor pra isso — só precisa do carro montado.

**Cutucada:** na Fase 7, quando escrever o primeiro teste de integração, repare que ele importa `{ app }` de `app.ts` — nunca `server.ts`. Pergunte-se por quê, à luz do que você acabou de ler.

---

### 10. Error handling centralizado

**Em uma frase:** em vez de cada rota decidir sozinha o formato de erro que devolve, todo erro do sistema vira uma instância de `AppError` e passa por **um único middleware** no final da cadeia, que decide o `statusCode` e o formato da resposta.

```typescript
// Em qualquer Service, em qualquer módulo:
throw new NotFoundError('Produto não encontrado')

// O middleware global (error.middleware.ts) captura e devolve, sempre no mesmo formato:
{ "error": "Produto não encontrado", "statusCode": 404 }
```

Sem isso, você acabaria com cada Controller escrevendo seu próprio `try/catch` e decidindo na mão o `res.status(...).json(...)` — inevitavelmente um endpoint devolve `{ error: "..." }`, outro devolve `{ message: "..." }`, outro esquece de settar o `statusCode` certo. Isso é péssimo pro frontend que consome a API, que precisa tratar erro de formato imprevisível.

Com `AppError` como classe base (`NotFoundError`, `UnauthorizedError`, `ValidationError` — todas herdando dela), o Service só **lança** o erro semântico ("não encontrado", "não autorizado") sem se preocupar em formatar resposta HTTP nenhuma — isso é responsabilidade do middleware, que é chamado automaticamente pelo Express sempre que uma função de rota lança (`throw`) ou repassa (`next(err)`) um erro.

> **Analogia:** é como um sistema de atendimento ao cliente com um único guichê de "resolução de problemas", em vez de cada balconista inventar sua própria forma de lidar com reclamação. Não importa qual balconista (Service) recebeu o problema — todos encaminham pro mesmo guichê final (middleware), que sempre responde no mesmo formato padronizado.

**Cutucada:** na Fase 3, ao implementar login, tente lançar um erro **sem** usar `AppError` (por exemplo, `throw new Error('deu ruim')`, puro) e veja o que o middleware global devolve pro cliente — comparado ao que acontece quando você usa `throw new UnauthorizedError(...)`.

---

## 11. Perguntas bônus pra ir além

1. **Por que Controllers não deveriam ter lógica condicional de negócio** (tipo `if (user.role === 'ADMIN')`) — onde isso deveria morar, à luz do que você leu na seção 6?
2. **O que é Dependency Injection** e por que ela facilita trocar `UserRepository` por `UserRepositoryRaw` sem reescrever o `UserService`?
3. **O que são "DTOs de entrada" vs "DTOs de saída"**, e por que a Fase 2/3 nunca deveria devolver `passwordHash` num `UserResponseDTO`?
4. **O que é uma "interface" em TypeScript** e por que ela é só um conceito de **compilação** (o item 1 desta aula) — ou seja, ela desaparece completamente do JavaScript gerado?
5. **Por que o projeto usa `export { app }` em vez de `export default app`?** (Dica: pesquise vantagens de named exports vs default exports em TypeScript — tem a ver com refatoração e autocomplete.)
6. **O que aconteceria se dois módulos (`orders/` e `payments/`) precisassem um do outro ao mesmo tempo** (dependência circular)? Como isso normalmente é resolvido?

---

## Voltar

← [Fase 1 — Setup do Projeto](phase-1-setup.md) | [Roadmap](roadmap.md)
