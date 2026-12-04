# 6. Prisma e PostgreSQL

Até aqui você guardou dados em memória ou em arquivo. Neste capítulo você sobe um PostgreSQL, modela as tabelas no `schema.prisma`, roda migrations, cria um seed e expõe um CRUD de verdade numa rota Express — com o banco versionado junto do código.

## Pré-requisitos

- Node 22.18 ou maior (o Prisma 7 gera o client em TypeScript e você vai importar isso direto; se estiver em versão anterior, rode tudo com `tsx`).
- `"type": "module"` no `package.json` — o Prisma 7 é ESM.
- Docker instalado, ou um PostgreSQL seu já rodando ([Docker](../../more/docker.md)).
- Express e rotas na mão: [Express](../arquitetura/express.md) e [Rotas](../arquitetura/rotas.md).

## Prisma ou Mongoose?

O [capítulo de Mongoose](./mongoose.md) usa MongoDB: documento solto, schema escrito em JS, sem migrations. O Prisma conversa com banco relacional e o schema é um arquivo `.prisma` versionado no Git. Na prática:

- **Prisma/PostgreSQL** quando os dados têm relação de verdade (usuário tem pedidos, pedido tem itens), quando precisa de transação, `JOIN` e constraint no banco, ou quando o time é grande e alguém vai mexer na tabela sem avisar.
- **Mongoose/MongoDB** quando o formato do documento muda o tempo todo, o dado é aninhado e você não quer pensar em tabela.

Para back-end de verdade, comece com Postgres. Trocar de NoSQL para SQL depois é bem mais caro do que o contrário.

## 1. Subindo o PostgreSQL

```bash
docker run -d --name n4n-pg \
  -e POSTGRES_PASSWORD=n4n_dev \
  -e POSTGRES_DB=heartdevs \
  -p 5432:5432 \
  postgres:17-alpine
```

E no `.env` (que **não** vai pro Git):

```bash
DATABASE_URL="postgres://postgres:n4n_dev@localhost:5432/heartdevs"
```

Se o container já existia, `docker start n4n-pg` resolve.

## 2. Instalando o Prisma

```bash
# npm
npm i @prisma/client@7 @prisma/adapter-pg@7
npm i -D prisma@7 dotenv

# pnpm
pnpm add @prisma/client@7 @prisma/adapter-pg@7
pnpm add -D prisma@7 dotenv
```

Agora inicialize. O `init` cria o schema, o arquivo de config e mexe no `.env`/`.gitignore`:

```bash
npx prisma init --datasource-provider postgresql --output ../src/generated/prisma
```

Ele gera `prisma/schema.prisma` e um `prisma.config.ts` (em algumas versões sai como `prisma7.config.ts` — renomeie para `prisma.config.ts`, o nome importa).

Esse arquivo de config é quem diz ao CLI onde está o schema, onde ficam as migrations e qual é a URL do banco:

```ts
// prisma.config.ts
import 'dotenv/config'
import { defineConfig } from 'prisma/config'

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    path: 'prisma/migrations',
    seed: 'node prisma/seed.js',
  },
  datasource: {
    url: process.env.DATABASE_URL,
  },
})
```

O `import 'dotenv/config'` não é enfeite: **o Prisma 7 não carrega o `.env` sozinho**. Sem ele o CLI não acha o `DATABASE_URL` e o `migrate` para com `The datasource.url property is required`.

## 3. O schema

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model User {
  id        String   @id @default(uuid())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
  posts     Post[]
}

model Post {
  id        String   @id @default(uuid())
  title     String
  content   String?
  published Boolean  @default(false)
  authorId  String
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)

  @@index([authorId])
}
```

O que importa aqui:

- `@id @default(uuid())` — o banco gera o id. `autoincrement()` também vale, mas uuid não vaza quantos usuários você tem.
- `@unique` vira índice único no Postgres: o banco recusa e-mail repetido, não é o seu `if` que protege. `String?` é nullable; `String` é obrigatório.
- `author User @relation(...)` é o lado que guarda a foreign key. `onDelete: Cascade` apaga os posts quando o usuário some.
- `@@index([authorId])` acelera o "posts do usuário", que é a consulta que você mais vai fazer.

## 4. Migrations

```bash
npx prisma migrate dev --name init
```

Isso faz três coisas: gera o SQL em `prisma/migrations/<timestamp>_init/migration.sql`, aplica no banco e roda `generate`. O SQL fica no Git — é o histórico do banco, igual o Git é o histórico do código.

Mudou o schema? Roda de novo com outro nome (`--name add_avatar`). Regras:

- Nunca edite uma migration já aplicada. Crie outra.
- Em produção use `npx prisma migrate deploy` (aplica o que já existe, não pergunta nada).
- `npx prisma db push` só para protótipo: ele sincroniza na marra e não gera migration.

## 5. O client

```js
// src/lib/prisma.js
import { PrismaPg } from '@prisma/adapter-pg'
import { PrismaClient } from '../generated/prisma/client.ts'

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL })

export const prisma = new PrismaClient({ adapter })
```

Três detalhes que quebram gente no primeiro dia:

1. O Prisma 7 **exige um adapter**. `new PrismaClient()` sozinho estoura `A driver adapter is required to connect to your database`.
2. O import aponta para o arquivo gerado, com extensão `.ts`. O Node 22.18+ remove os tipos na hora de carregar, então funciona em projeto JavaScript puro.
3. Exporte **uma** instância. Cada `new PrismaClient()` abre um pool de conexões; em dev com hot reload isso vira "too many clients" em minutos.

## 6. CRUD numa rota Express

```js
// src/routes/users.js
import { Router } from 'express'
import { prisma } from '../lib/prisma.js'

export const usersRouter = Router()

usersRouter.get('/', async (req, res) => {
  const users = await prisma.user.findMany({ include: { posts: true } })
  res.json(users)
})

usersRouter.get('/:id', async (req, res) => {
  const user = await prisma.user.findUnique({
    where: { id: req.params.id },
    include: { posts: true },
  })
  if (!user) return res.status(404).json({ error: 'usuário não encontrado' })
  res.json(user)
})

usersRouter.post('/', async (req, res) => {
  try {
    const user = await prisma.user.create({ data: req.body })
    res.status(201).json(user)
  } catch (err) {
    if (err.code === 'P2002') return res.status(409).json({ error: 'e-mail já cadastrado' })
    throw err
  }
})

usersRouter.patch('/:id', async (req, res) => {
  try {
    const user = await prisma.user.update({ where: { id: req.params.id }, data: req.body })
    res.json(user)
  } catch (err) {
    if (err.code === 'P2025') return res.status(404).json({ error: 'usuário não encontrado' })
    throw err
  }
})

usersRouter.delete('/:id', async (req, res) => {
  await prisma.user.delete({ where: { id: req.params.id } })
  res.status(204).end()
})
```

`findUnique` devolve `null`, `update` e `delete` **estouram** se o id não existe — por isso o `P2025` no `catch`. No Express 5 erro em handler `async` cai no middleware de erro automaticamente, então `throw err` basta.

Amarrando tudo:

```js
// src/app.js
import express from 'express'
import { usersRouter } from './routes/users.js'

export const app = express()
app.use(express.json())
app.use('/users', usersRouter)

// src/server.js
import 'dotenv/config'
import { app } from './app.js'

app.listen(process.env.PORT ?? 3000, () => console.log('http://localhost:3000'))
```

```bash
curl -X POST localhost:3000/users -H 'content-type: application/json' -d '{"name":"Ana","email":"ana@example.com"}'
```

## 7. Seed

Seed é o dado inicial: usuário de teste, admin, catálogo. Fica em `prisma/seed.js` e usa `upsert` para poder rodar quantas vezes quiser sem duplicar.

```js
// prisma/seed.js
import 'dotenv/config'
import { prisma } from '../src/lib/prisma.js'

await prisma.user.upsert({
  where: { email: 'ana@example.com' },
  update: {},
  create: {
    name: 'Ana',
    email: 'ana@example.com',
    posts: {
      create: [
        { title: 'Primeiro post', content: 'Oi!', published: true },
        { title: 'Rascunho', published: false },
      ],
    },
  },
})

console.log('seed ok')
await prisma.$disconnect()
```

O `seed: 'node prisma/seed.js'` dentro do `prisma.config.ts` é o que liga o comando:

```bash
npm pkg set scripts.db:seed="prisma db seed"
npm run db:seed
```

## 8. Relações na prática

```js
// usuário + posts
await prisma.user.findMany({ include: { posts: true } })

// só os campos que a tela usa
await prisma.user.findMany({ select: { name: true, email: true } })

// quem publicou pelo menos um post
await prisma.user.findMany({ where: { posts: { some: { published: true } } } })

// criar post junto com o autor
await prisma.post.create({
  data: { title: 'Novo', author: { connect: { id: userId } } },
})
```

`include` traz a relação inteira, `select` escolhe campos. Em rota de listagem, prefira `select` — devolver senha (ou 200 posts) sem querer é clássico.

## Erros comuns

- **`Can't reach database server at 127.0.0.1:5432`** — ou o container não está de pé (`docker ps`), ou o `.env` não foi carregado. No Prisma 7, faltou `import 'dotenv/config'` no config, no server ou no seed.
- **`A driver adapter is required`** — você instanciou `new PrismaClient()` sem passar `{ adapter }`. Instale `@prisma/adapter-pg` e passe o `PrismaPg`.
- **`P2002` virando 500** — e-mail duplicado não é bug do Prisma, é regra de negócio. Sem `try/catch` o Express devolve 500 com stack trace; com ele, 409 e uma mensagem que o front entende.
- **Mexer no schema e esquecer de migrar** — o client passa a pedir uma coluna que não existe no banco. Rode `npx prisma migrate dev --name <descrição>` e reinicie o servidor.

## Resumo

- Prisma é ORM para banco relacional: schema em `.prisma`, SQL gerado e versionado, client tipado.
- `prisma migrate dev` cria e aplica migration em dev; `migrate deploy` aplica em produção; `db push` é só para rascunho.
- O client é gerado em `src/generated/prisma` e precisa do adapter `@prisma/adapter-pg` para conectar.
- Um único `PrismaClient` exportado no projeto inteiro; `P2002` e `P2025` são erros esperados, trate com `catch`.
- Seed com `upsert` deixa o ambiente reproduzível: `prisma db seed` recria o mesmo estado sempre.

## Próximo passo

Subir Postgres com `docker run` funciona, mas ninguém quer decorar flag de container. No próximo capítulo você junta app, banco e Adminer num `compose.yaml` com healthcheck: [Docker Compose](../../more/docker-compose.md).
