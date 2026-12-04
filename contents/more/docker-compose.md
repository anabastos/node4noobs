# Docker Compose: app, banco e adminer de uma vez

Ao final deste capítulo você vai subir sua API Node com PostgreSQL e Adminer usando **um único comando**, com imagem multi-stage, healthcheck e dados que sobrevivem a `docker compose down`.

## Pré-requisitos

- Leu [Dockerizando uma aplicação web com Node.js](./docker.md) — aqui a gente assume que você já sabe o que é imagem, container e camada.
- Docker Engine com o plugin **Compose v2** (`docker compose version`).
- Node 22 LTS e um projeto Express 5 em ESM.

## Por que compose, se `docker run` já funciona?

No capítulo anterior você rodou um container com `docker run -p 49160:8080`. Isso serve para brincar, mas a sua API real precisa de mais:

- um banco rodando junto;
- variáveis de ambiente que não podem vazar no histórico do shell;
- ordem de subida (app depois do banco);
- os mesmos parâmetros toda vez, sem copiar comando de um bloco de notas.

O `compose.yaml` é isso: a receita da sua stack em texto, versionada no Git. Quem clonar o repo roda `docker compose up` e tem o mesmo ambiente que você.

## O projeto de exemplo

```text
api/
├── compose.yaml
├── Dockerfile
├── .dockerignore
├── .env
├── .env.example
├── package.json
├── db/
│   └── init.sql
└── src/
    ├── db.js
    └── server.js
```

O `package.json` mínimo para o que vamos usar:

```json
{
  "name": "api-compose",
  "type": "module",
  "scripts": { "dev": "node --watch src/server.js", "start": "node src/server.js" },
  "dependencies": { "express": "^5.1.0", "pg": "^8.13.1" }
}
```

E o acesso ao banco, sem ORM, só para o compose ficar evidente:

```js
// src/db.js
import pg from 'pg'

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
})
```

```js
// src/server.js
import express from 'express'
import { pool } from './db.js'

const app = express()
app.use(express.json())

// O healthcheck do compose vai bater aqui. Ele só responde 200
// se o banco também estiver de pé.
app.get('/health', async (req, res) => {
  try {
    await pool.query('SELECT 1')
    res.json({ status: 'ok' })
  } catch {
    res.status(503).json({ status: 'sem banco' })
  }
})

const port = Number(process.env.PORT ?? 3000)
app.listen(port, '0.0.0.0', () => {
  console.log(`API em http://0.0.0.0:${port}`)
})
```

Repare no `0.0.0.0`: dentro do container, escutar em `localhost` deixa a porta inacessível para fora. Esse é o erro número um de quem dockeriza Node.

## Dockerfile multi-stage

Multi-stage resolve um problema prático: a imagem que roda em produção não precisa de `node_modules` de desenvolvimento, nem do código-fonte de teste, nem de ferramenta de build. A gente instala tudo num estágio, copia só o resultado para o estágio final.

```dockerfile
# syntax=docker/dockerfile:1

# Copia os manifests antes do código: o cache só invalida quando
# as dependências mudam.
FROM node:22-alpine AS base
WORKDIR /app
COPY package*.json ./

# Desenvolvimento: instala tudo (inclusive devDependencies) e roda com --watch.
FROM base AS dev
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
CMD ["npm", "run", "dev"]

# Só as dependências de produção, num estágio separado.
FROM base AS prod-deps
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev

# Imagem final: pequena e rodando como usuário sem privilégio.
FROM node:22-alpine AS prod
WORKDIR /app
ENV NODE_ENV=production
COPY --from=prod-deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

Três detalhes que importam:

1. `COPY package*.json` vem antes do `COPY . .` — se você mudar só o `server.js`, o Docker reaproveita a camada de dependências e o build leva segundos.
2. `npm ci` em vez de `npm install` — respeita o `package-lock.json` e falha se os dois estiverem fora de sincronia.
3. `USER node` — se alguém explorar a aplicação, não ganha root dentro do container.

## `.dockerignore`

Sem esse arquivo, o `COPY . .` manda `node_modules`, `.env` e `.git` para dentro da imagem. Além de deixar o build lento, o `node_modules` do seu host pode sobrescrever o que foi instalado no container (binário de outra plataforma, por exemplo).

```text
node_modules
npm-debug.log*
.git
.gitignore
.env
.env.*
!.env.example
coverage
dist
*.md
```

## Variáveis de ambiente: `.env` não é `env_file`

Essa confusão custa tempo. O Compose lê automaticamente um arquivo `.env` na mesma pasta do `compose.yaml` para **interpolar** valores (`${VAR}`). Já a chave `env_file:` dentro do serviço serve para **injetar** variáveis no container.

```bash
# .env.example — este vai para o Git
POSTGRES_USER=app
POSTGRES_PASSWORD=troque-esta-senha
POSTGRES_DB=appdb
APP_PORT=3000
```

Copie para `.env` e ajuste a senha. O `.env` fica no `.gitignore`.

## O `compose.yaml`

```yaml
name: api

services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      # volume nomeado: os dados sobrevivem a down/up
      - pgdata:/var/lib/postgresql/data
      # scripts .sql/.sh rodam só na primeira inicialização do volume
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      # $$ escapa o cifrão para o shell do container, não para o compose
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  app:
    build:
      context: .
      target: dev
    environment:
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
      PORT: 3000
    ports:
      - "${APP_PORT}:3000"
    volumes:
      # bind mount do código para o --watch ver suas mudanças
      - .:/app
      # volume anônimo: preserva o node_modules instalado na imagem
      - /app/node_modules
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
      interval: 10s
      timeout: 3s
      retries: 5

  adminer:
    image: adminer:4
    environment:
      ADMINER_DEFAULT_SERVER: db
    ports:
      - "8080:8080"
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:
```

O que cada peça faz:

- **`db:5432` no `DATABASE_URL`** — `db` é o nome do serviço. O Compose cria uma rede interna onde cada serviço responde pelo próprio nome. `localhost` ali dentro aponta para o próprio container da app, não para o banco.
- **`condition: service_healthy`** — o `depends_on` sozinho só espera o container *começar*. Com o healthcheck, o Compose espera o Postgres aceitar conexão de verdade.
- **`target: dev`** — no servidor você troca para `target: prod`; o capítulo de deploy cobre isso.
- **`./db/init.sql:...:ro`** — montagem read-only. O script só roda quando o volume `pgdata` está vazio; se mudar o SQL depois, recrie o volume.

O `db/init.sql` só precisa criar a tabela:

```sql
CREATE TABLE IF NOT EXISTS notas (
  id SERIAL PRIMARY KEY,
  titulo TEXT NOT NULL,
  criada_em TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Subindo a stack

```bash
# build + subir tudo em background
docker compose up -d --build

# o que está rodando e o estado de saúde
docker compose ps
```

No `ps`, `db` e `app` devem aparecer como `healthy`. API em `http://localhost:3000/health`, Adminer em `http://localhost:8080` (sistema `PostgreSQL`, servidor `db`, usuário e senha do `.env`, banco `appdb`).

## O dia a dia

```bash
docker compose logs -f app                    # logs acompanhando
docker compose exec app sh                    # shell dentro da app
docker compose exec db psql -U app -d appdb   # psql direto no banco
docker compose restart app                    # reinicia sem recriar
docker compose up -d app                      # recria após mudar o .env
docker compose up -d --build app              # rebuild da app
docker compose run --rm app sh                # container avulso
docker compose down                           # para tudo, mantém o volume
docker compose down -v                        # para tudo e apaga os dados
```

Backup e restauração sem sair do terminal:

```bash
# dump
docker compose exec -T db pg_dump -U app -d appdb > backup.sql

# restore
cat backup.sql | docker compose exec -T db psql -U app -d appdb
```

O `-T` desliga a alocação de TTY — sem ele, o `pg_dump` mistura caracteres de controle no arquivo e o restore quebra.

## Erros comuns

- **Usar `localhost` no `DATABASE_URL`.** Dentro do container da app, `localhost` é a própria app. Use o nome do serviço (`db`). Se precisar acessar o banco da sua máquina, use `host.docker.internal` (Docker Desktop) ou o IP do host.
- **`depends_on` sem healthcheck.** O container do Postgres sobe em milissegundos, mas leva alguns segundos para aceitar conexões. Sem `condition: service_healthy`, sua app estoura `ECONNREFUSED` na primeira query. Vale ter retry na conexão também, porque healthcheck não é garantia eterna.
- **`docker compose down -v` no ambiente errado.** O `-v` apaga volumes nomeados. Já vi gente perder o banco de desenvolvimento inteiro achando que era só "parar". Trate `-v` como reset, não como stop.
- **Mudar o `package.json` e não rebuildar.** O `node_modules` está dentro da imagem (e protegido pelo volume anônimo `/app/node_modules`). Rode `docker compose up -d --build app` depois de instalar dependência nova; `restart` não resolve.

## Resumo

- `compose.yaml` descreve a stack inteira: app, banco e adminer na mesma rede, subindo com um comando.
- Dockerfile multi-stage separa dependências de desenvolvimento da imagem final e roda como `node`, não como root.
- `.dockerignore` evita mandar `node_modules`, `.env` e `.git` no contexto de build.
- `healthcheck` + `depends_on: condition: service_healthy` resolvem a corrida entre app e banco.
- Volume nomeado (`pgdata`) persiste os dados; `down` mantém, `down -v` apaga.

## Próximo passo

Sua stack roda igual na sua máquina e na do colega. Falta garantir que ela continue funcionando depois de cada commit: no [próximo capítulo](./ci.md) a gente monta o GitHub Actions com lint, testes e build da imagem.
