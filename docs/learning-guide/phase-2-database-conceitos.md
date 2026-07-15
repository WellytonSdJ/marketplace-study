# Fase 2 (Extra) — Aula dos Conceitos de Banco de Dados

← [Fase 2](phase-2-database.md) | [Roadmap](roadmap.md)

**Isso aqui não é uma etapa obrigatória.** É o complemento — a "aula teórica" que responde aquelas 6 perguntas que a Fase 2 deixou em aberto na seção "Conceitos para pesquisar". Pule direto pro tópico que te interessa, não precisa ler em ordem.

Formato: cada conceito tem uma explicação curta, um exemplo do **nosso próprio schema**, uma analogia, e uma "cutucada" pra você testar na prática. Sem enrolação, sem parágrafo de 40 linhas.

---

## Índice rápido

1. [Normalização (1NF, 2NF, 3NF)](#1-normalização-1nf-2nf-3nf)
2. [UUID vs SERIAL](#2-uuid-vs-serial)
3. [Parameterized Queries e SQL Injection](#3-parameterized-queries-e-sql-injection)
4. [Índices](#4-índices)
5. [ACID](#5-acid)
6. [ON DELETE CASCADE vs RESTRICT vs SET NULL](#6-on-delete-cascade-vs-restrict-vs-set-null)
7. [Perguntas bônus pra ir além](#7-perguntas-bônus-pra-ir-além)

---

## 1. Normalização (1NF, 2NF, 3NF)

**Em uma frase:** normalizar é organizar as tabelas pra cada informação existir em **um único lugar**, evitando repetição e inconsistência.

Pensa assim: se você guarda o nome da loja do vendedor dentro de CADA produto, e o vendedor muda o nome da loja, você precisa atualizar 500 linhas. Se algum UPDATE falhar no meio do caminho, agora seu banco tem produtos com nomes de loja diferentes pro mesmo vendedor. Isso é inconsistência — e normalização existe pra matar esse problema na raiz.

### As 3 formas normais, sem enrolação

| Forma | Regra | O que ela evita |
|---|---|---|
| **1NF** | Cada coluna guarda **um valor atômico** (nada de "tel1, tel2" numa string separada por vírgula) | Colunas que na real são listas disfarçadas |
| **2NF** | Já está em 1NF + **toda coluna depende da chave primária inteira** (importante quando a PK é composta) | Dado duplicado quando parte da chave já basta pra saber o valor |
| **3NF** | Já está em 2NF + **nenhuma coluna depende de outra coluna que não seja a PK** | Dependências transitivas (A depende de B, que depende da PK) |

### Exemplo do nosso schema

Repara na tabela `seller_profiles`: em vez de colocar `store_name`, `store_slug` etc. direto na tabela `users`, criamos uma tabela separada com `user_id` como foreign key.

```sql
-- ERRADO (violaria a ideia de normalização):
-- users(id, name, email, role, store_name, store_slug, ...)
-- ↳ CUSTOMER e ADMIN teriam colunas de loja sempre NULL. Desperdício e confusão.

-- CERTO (como está no nosso schema):
CREATE TABLE seller_profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  store_name VARCHAR(150) NOT NULL,
  store_slug VARCHAR(150) UNIQUE NOT NULL
);
```

Cada tabela cuida da sua própria responsabilidade. Isso é 3NF na prática: `store_name` depende só de `seller_profiles.id`, não fica "penduardo" em `users`.

> **Analogia:** normalização é tipo organizar um guarda-roupa. Você não guarda "meia + camisa + calça" tudo dobrado junto numa trouxa só porque às vezes você usa os três juntos. Você separa em gavetas (tabelas), e quando precisar montar o look (JOIN), você pega uma peça de cada gaveta.

**Cutucada:** abra [entities.md](../technical/database/entities.md) e escolha 2 tabelas. Pergunte pra cada coluna: "essa informação depende de quê?". Se a resposta não for "da chave primária desta tabela", tem chance de estar no lugar errado.

---

## 2. UUID vs SERIAL

**Em uma frase:** `SERIAL` é um contador (1, 2, 3...) que só o seu banco conhece. `UUID` é um número gigante e praticamente único no universo, gerado sem precisar perguntar pra ninguém.

### Por que isso importa?

Imagina que seu marketplace cresce e você precisa dividir o banco em vários servidores (sharding), ou sincronizar dados entre sistemas diferentes (um serviço de pagamento externo, por exemplo).

Com `SERIAL`:
- O banco A tem um `product` com `id = 42`.
- O banco B (outro shard, ou um ambiente de staging) **também** gera um `id = 42` pra um produto totalmente diferente.
- Se você tentar juntar os dados dos dois bancos, colisão. Caos.

Com `UUID`:
- Cada `id` é gerado de forma independente e tem uma chance de colisão tão baixa (1 em 2¹²²) que na prática é zero.
- Você pode gerar o ID **no código, antes mesmo de salvar no banco** — útil pra criar objetos relacionados na mesma transação sem precisar fazer um INSERT primeiro só pra "descobrir o ID".

### No nosso schema

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  ...
);
```

`gen_random_uuid()` é uma função do PostgreSQL (extensão `pgcrypto`) que gera um UUID v4 aleatório toda vez que uma linha é inserida sem `id` explícito.

### E a desvantagem?

- UUID ocupa mais espaço (16 bytes vs 4 bytes do `SERIAL`/`INTEGER`).
- Índices em UUID aleatório podem ficar um pouco mais "espalhados" fisicamente no disco, o que é ligeiramente pior pra performance de inserção em volumes gigantescos (existe o UUID v7, ordenável por tempo, que resolve isso — vale pesquisar).

> **Analogia:** `SERIAL` é como numerar as senhas da padaria — só funciona porque tem **uma única fila** e **um único painel**. `UUID` é como o número de CPF: cada cartório podia emitir o dele sem falar com os outros e, mesmo assim, praticamente nunca colide.

**Cutucada:** rode `SELECT gen_random_uuid();` várias vezes no seu banco e repara que nunca repete. Depois pesquisa "UUID v4 vs UUID v7" — é uma discussão bem atual em bancos de dados de alta escala.

---

## 3. Parameterized Queries e SQL Injection

**Em uma frase:** parameterized query é quando você separa "o comando SQL" do "o dado do usuário", pra ninguém conseguir disfarçar um dado como se fosse parte do comando.

### O ataque, na prática

Digamos que seu login monta a query assim (⚠️ **NUNCA faça isso**):

```typescript
// PERIGOSO — NÃO FAÇA ISSO
const query = `SELECT * FROM users WHERE email = '${email}'`
```

Se um atacante digitar isso no campo de e-mail:

```
' OR '1'='1
```

A query vira:

```sql
SELECT * FROM users WHERE email = '' OR '1'='1'
```

`'1'='1'` é **sempre verdadeiro** — a query retorna todos os usuários da tabela, e dependendo do código, o atacante loga como o primeiro usuário do banco (geralmente um admin). Isso é **SQL Injection**.

### A defesa: parameterized query

```typescript
// SEGURO — como fazemos no projeto (Passo 5 / Passo 11 da Fase 2)
const result = await db.query(
  'SELECT * FROM users WHERE email = $1',
  [email]
)
```

Aqui, `$1` é um **placeholder**. O driver (`pg`) manda o comando SQL e os valores **separadamente** pro PostgreSQL. O banco entende `$1` como "um valor literal", nunca como "um pedaço de comando SQL". Não importa o que o atacante digite em `email` — mesmo `' OR '1'='1`, ele vira só um texto de busca (que provavelmente não vai bater com nenhum e-mail real).

O Prisma faz isso **automaticamente** por baixo dos panos, sempre que você usa `where: { email }` — por isso ORMs são "seguros por padrão" nesse quesito.

> **Analogia:** é a diferença entre entregar uma receita pro garçom escrita à mão numa folha solta (ele pode ler "cancele a mesa 5" no meio do pedido e obedecer) versus preencher um formulário com campos fixos — "nome do prato: ___", onde o campo só aceita ser interpretado como *dado*, nunca como *instrução*.

**Cutucada:** no [Passo 5 da Fase 2](phase-2-database.md#passo-5-escreva-queries-manualmente), escreva a query de "buscar produto por ID" usando concatenação de string (`+ productId +`) só pra ver a diferença de sintaxe — e depois **apague**, nunca deixe isso no código de verdade.

---

## 4. Índices

**Em uma frase:** um índice é uma estrutura auxiliar que o banco mantém pra achar linhas rapidamente, sem precisar ler a tabela inteira do início ao fim.

### Sem índice vs com índice

Sem índice, buscar `WHERE email = 'x@x.com'` numa tabela de 1 milhão de usuários faz o PostgreSQL ler **as 1 milhão de linhas** uma por uma (`sequential scan`). Com um índice na coluna `email`, o banco usa uma estrutura parecida com uma árvore binária (B-Tree) pra pular direto pra região onde aquele valor estaria — tipo o índice remissivo no final de um livro.

### No nosso schema

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  ...
);
```

Toda `PRIMARY KEY` e toda coluna `UNIQUE` já ganha um índice **automaticamente** no PostgreSQL. Por isso o login por e-mail é rápido mesmo sem você criar nada manualmente.

Mas repara: se você fizer `WHERE store_slug = 'loja-do-joao'` na tabela `seller_profiles` e essa coluna **não** for `UNIQUE` nem tiver índice, o banco vai escanear tudo. Nesses casos, você cria um índice manual:

```sql
CREATE INDEX idx_products_category_id ON products(category_id);
```

Isso ajuda muito quando você faz `WHERE category_id = '...'` ou `JOIN` usando essa coluna (que é exatamente o caso da query 1 do Passo 5: "listar produtos ativos com categoria e loja").

### O trade-off que ninguém conta

Índice não é de graça: toda vez que você faz `INSERT` ou `UPDATE`, o banco também precisa **atualizar o índice**. Ou seja, índice acelera leitura mas deixa escrita um pouco mais lenta. Por isso você não sai criando índice em toda coluna — só nas que você **realmente** filtra ou faz JOIN com frequência.

> **Analogia:** é o índice remissivo de um livro técnico. Sem ele, pra achar "todas as páginas que falam de UUID" você folheia o livro inteiro. Com ele, você vai direto na página 42. Mas toda vez que o autor edita o livro (escrita), ele também precisa atualizar o índice remissivo — dá trabalho extra.

**Cutucada:** roda `EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'algum@email.com';` no seu banco e olha se aparece `Index Scan` ou `Seq Scan` no resultado.

---

## 5. ACID

**Em uma frase:** ACID é o conjunto de 4 garantias que um banco relacional te dá pra você **confiar** que uma transação não vai deixar os dados pela metade.

| Letra | Significa | Na prática, garante que... |
|---|---|---|
| **A**tomicidade | Tudo ou nada | Se uma transação tem 3 passos e o 2º falha, os 3 são desfeitos (`ROLLBACK`) |
| **C**onsistência | Regras sempre respeitadas | Uma transação nunca deixa o banco violando constraints (FK, CHECK, UNIQUE) |
| **I**solamento | Transações não se atrapalham | Duas compras simultâneas não "veem" o estado incompleto uma da outra |
| **D**urabilidade | Uma vez commitado, é permanente | Depois do `COMMIT`, mesmo se o servidor cair 1 segundo depois, o dado sobrevive |

### Onde isso vai aparecer de verdade no nosso projeto

Isso vira crucial na **Fase 6 (Pagamentos e Caixa)**. Pensa num saque do vendedor:

```sql
BEGIN;

UPDATE wallets SET balance = balance - 100 WHERE seller_id = '...';
INSERT INTO wallet_transactions (wallet_id, amount, type) VALUES ('...', -100, 'WITHDRAWAL');

COMMIT;
```

Se o `UPDATE` funcionar mas o `INSERT` falhar (por exemplo, uma constraint quebrada), você **não pode** ficar com o saldo debitado sem o registro da transação — isso seria dinheiro "sumindo" sem rastro. É exatamente pra isso que serve o `BEGIN` / `COMMIT` / `ROLLBACK`: ou os dois comandos acontecem, ou nenhum acontece.

> **Analogia:** ACID é tipo uma transferência bancária no caixa eletrônico. Ele debita da sua conta E credita na conta do destinatário. Se a energia cair no meio, você espera que **nenhuma das duas coisas** tenha acontecido (ou as duas), nunca só uma. Ninguém aceita "debitou de mim mas o outro não recebeu".

**Cutucada:** na Fase 6, force um erro de propósito no meio de uma transação (por exemplo, insira um valor que quebra um `CHECK constraint`) e veja o `ROLLBACK` acontecer. Depois confira que o saldo NÃO mudou.

---

## 6. ON DELETE CASCADE vs RESTRICT vs SET NULL

**Em uma frase:** essas três opções dizem ao banco **o que fazer com as linhas filhas quando a linha pai é deletada**.

Imagina a relação `products` → `product_images` (um produto tem várias imagens, via `product_id` como FK).

| Opção | O que acontece ao deletar o produto | Quando faz sentido |
|---|---|---|
| `CASCADE` | Deleta **automaticamente** todas as imagens desse produto junto | Quando o "filho" não faz sentido sem o "pai" — imagem órfã é lixo |
| `RESTRICT` | **Bloqueia** o DELETE do produto enquanto existir alguma imagem apontando pra ele | Quando você quer forçar uma decisão manual antes de apagar |
| `SET NULL` | Deleta o produto e põe `product_id = NULL` nas imagens | Quando o filho pode existir de forma independente do pai |

### No nosso schema

```sql
CREATE TABLE product_images (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  url VARCHAR(500) NOT NULL
);
```

Faz sentido: se o produto some, ninguém quer imagens soltas apontando pro nada.

Já pensa em `order_items` → `products`. Se um vendedor deletar um produto que **já foi vendido**, você não quer que o histórico do pedido suma (o cliente pagou por aquilo, precisa aparecer no extrato dele). Aqui normalmente se usa `RESTRICT` (impede deletar produto com pedidos associados) — ou, mais comum ainda em e-commerce, nem se deleta produto de verdade, faz-se um "soft delete" com uma coluna `status = 'INACTIVE'`.

`SET NULL` você usaria, por exemplo, se `products` tivesse uma FK opcional pra um vendedor "destacado" ou uma categoria promocional que pode deixar de existir sem o produto sumir junto — a coluna precisa ser `NULLABLE` pra essa opção funcionar (senão o banco recusa o `CREATE TABLE`).

> **Analogia:** pensa numa estante (pai) e os livros nela (filhos). `CASCADE` é jogar a estante fora **com os livros dentro**. `RESTRICT` é o segurança da mudança dizendo "você não tira essa estante daqui enquanto tiver livro nela — esvazia primeiro". `SET NULL` é tirar a estante e deixar os livros empilhados no chão, sem estante nenhuma, mas ainda existindo.

**Cutucada:** no [schema.md](../technical/database/schema.md), procure por toda FK e anote qual regra `ON DELETE` cada uma usa. Pergunte pra cada uma: "faz sentido? o que eu esperaria que acontecesse aqui?".

---

## 7. Perguntas bônus pra ir além

Essas não estavam na lista original da Fase 2, mas são a continuação natural do que você acabou de estudar. Não precisa responder todas agora — guarda como "próximos buracos pra cavar" quando bater a curiosidade:

1. **Por que o Prisma te dá `@map`/`@@map` em vez de simplesmente usar camelCase no banco também?** (Dica: convenção do SQL é `snake_case`, convenção do JS/TS é `camelCase` — pesquise "case convention SQL vs JavaScript".)
2. **O que é um `EXPLAIN ANALYZE` e como ler o resultado dele?** Você já usou no exercício do índice — mas dá pra ir mais fundo: o que significa "Seq Scan", "Index Scan", "Nested Loop"?
3. **O que são níveis de isolamento de transação** (`READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`)? O PostgreSQL usa `READ COMMITTED` por padrão — o que isso permite e o que isso **não** impede? (Ex: "phantom read", "non-repeatable read".)
4. **O que é um `deadlock`** e como duas transações concorrentes podem travar uma esperando a outra pra sempre?
5. **Connection pooling:** por que o `pg.Pool` (Passo 11) existe em vez de abrir uma conexão nova pra cada query?
6. **O que muda entre `VARCHAR(n)` e `TEXT`** no PostgreSQL? (Spoiler: menos do que em outros bancos — vale entender por quê.)
7. **Por que `DECIMAL`/`NUMERIC` e nunca `FLOAT` pra dinheiro?** Isso vai ficar bem concreto na Fase 6 (carteira/saldo) — pesquise sobre erro de arredondamento de ponto flutuante.

---

## Voltar

← [Fase 2 — Banco de Dados](phase-2-database.md) | [Roadmap](roadmap.md)
