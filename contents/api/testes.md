# Testes de API com Vitest e Supertest

Ao final deste capítulo você vai saber escrever testes de integração para a sua API: subir o app sem ocupar porta, bater nas rotas com `supertest`, isolar o banco de teste, criar factories e rodar tudo em watch no dia a dia e em CI.

## Pré-requisitos

- Ter lido [Express](./arquitetura/express.md), [Rotas](./arquitetura/rotas.md) e [Middlewares](./arquitetura/middlewares.md).
- Node 22 LTS e um projeto com `"type": "module"` no `package.json`.
- Um banco PostgreSQL acessível (o mesmo do [docker compose](../more/docker-compose.md) serve).

## Por que Vitest e não Jest

Testar API é disparar requisição HTTP de verdade contra o seu app e conferir status, corpo e headers. Isso é **teste de integração**: passa por rota, middleware, controller e banco. São duas peças: o **runner** que descobre e executa os arquivos de teste (Vitest) e o **cliente HTTP** que fala com o app sem `curl` (Supertest).

O Vitest roda em ESM nativo, lê o mesmo `vitest.config` e tem watch rápido. Jest ainda funciona, mas exige configuração extra para ESM. Como o resto do tutorial é ESM puro, ficamos com o Vitest.

## Instalando

```bash
npm i -D vitest supertest @vitest/coverage-v8
```

Com pnpm, troque por `pnpm add -D vitest supertest @vitest/coverage-v8`.

Adicione os scripts no `package.json`:

```json
{
  "scripts": {
    "dev": "node --watch src/server.js",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage"
  }
}
```

`vitest` sozinho entra em watch e roda só o que mudou. `vitest run` roda uma vez e sai — é o que a CI usa.

## Separe o app do `listen`

Esse é o ponto que mais quebra suíte de teste de API. Se o seu `src/index.js` cria o app **e** chama `app.listen()`, importar esse arquivo no teste abre uma porta, deixa o processo vivo e trava a execução.

Divida em dois arquivos. O app só monta middlewares e rotas:

```js
// src/app.js
import express from 'express';

const app = express();

app.use(express.json());

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.post('/users', (req, res) => {
  const { name, email } = req.body ?? {};

  if (!name || !email) {
    return res.status(400).json({ error: 'name e email são obrigatórios' });
  }

  return res.status(201).json({ id: '1', name, email });
});

export default app;
```

O `server.js` é o único que escuta:

```js
// src/server.js
import app from './app.js';

const port = process.env.PORT ?? 3000;

app.listen(port, () => {
  console.log(`Servidor rodando em http://localhost:${port}`);
});
```

Agora o teste importa `app` e o Supertest escolhe uma porta livre sozinho, sem `listen` nenhum.

## O primeiro teste

Crie `tests/health.test.js`:

```js
// tests/health.test.js
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import app from '../src/app.js';

describe('GET /health', () => {
  it('responde 200 com status ok', async () => {
    const response = await request(app).get('/health');

    expect(response.status).toBe(200);
    expect(response.body).toEqual({ status: 'ok' });
    expect(response.headers['content-type']).toMatch(/application\/json/);
  });
});
```

Rode:

```bash
npm test
```

Duas coisas importantes nesse arquivo: o `await` antes de `request(app)` e o fato de você não chamar `listen`. O Supertest sobe um servidor efêmero, faz a requisição e derruba — o teste termina limpo.

## Testando entrada inválida

Teste de rota feliz é o começo, mas o que costuma quebrar em produção é a entrada errada. Cubra o caminho de erro:

```js
// tests/users.test.js
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import app from '../src/app.js';

describe('POST /users', () => {
  it('cria o usuário e devolve 201', async () => {
    const response = await request(app)
      .post('/users')
      .send({ name: 'Ana', email: 'ana@example.com' });

    expect(response.status).toBe(201);
    expect(response.body).toMatchObject({ name: 'Ana', email: 'ana@example.com' });
  });

  it('devolve 400 quando falta o email', async () => {
    const response = await request(app).post('/users').send({ name: 'Ana' });

    expect(response.status).toBe(400);
    expect(response.body.error).toMatch(/email/);
  });
});
```

Regra prática: para cada rota, um teste de sucesso, um de validação e um de "não encontrado" (`404`). Autenticação e permissão ganham testes próprios — sem token, token expirado, usuário sem permissão.

## Banco de teste separado

Se o teste usa banco, ele **não pode** apontar para o banco de desenvolvimento: um `TRUNCATE` no lugar errado apaga seus dados. Use um banco só de teste, de preferência no mesmo Postgres, com outro nome.

```ini
# .env.test
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/app_test?schema=public"
```

Carregue esse arquivo na execução. O Node 22 tem `--env-file`, e o Vitest aceita a variável via script:

```json
{
  "scripts": {
    "test": "node --env-file=.env.test ./node_modules/vitest/vitest.mjs run",
    "test:watch": "node --env-file=.env.test ./node_modules/vitest/vitest.mjs"
  }
}
```

Crie o banco uma vez (com o Postgres do compose rodando):

```bash
docker compose exec db createdb -U postgres app_test
npx prisma migrate deploy
```

E trave a segurança no começo da suíte: se a URL não tiver `test` no nome, o processo morre antes de qualquer `DELETE`.

```js
// tests/setup.js
import { beforeAll, afterAll, beforeEach } from 'vitest';
import { prisma } from '../src/lib/prisma.js';

if (!process.env.DATABASE_URL?.includes('test')) {
  throw new Error('Os testes precisam rodar contra um banco de teste');
}

beforeAll(async () => {
  await prisma.$connect();
});

beforeEach(async () => {
  await prisma.$executeRawUnsafe(
    'TRUNCATE TABLE "User" RESTART IDENTITY CASCADE'
  );
});

afterAll(async () => {
  await prisma.$disconnect();
});
```

O `beforeEach` limpando a tabela é o que torna os testes independentes: cada um começa do zero, então a ordem não importa e um teste que falha não derruba os seguintes.

## Factories

Escrever o objeto inteiro em cada teste vira ruído e, quando o schema muda, você edita trinta arquivos. Uma **factory** monta o objeto com valores padrão e deixa o teste sobrescrever só o que importa.

```js
// tests/factories/user.js
import { prisma } from '../../src/lib/prisma.js';

let counter = 0;

export function buildUser(overrides = {}) {
  counter += 1;

  return {
    name: `Usuário ${counter}`,
    email: `user${counter}@example.com`,
    ...overrides,
  };
}

export async function createUser(overrides = {}) {
  const data = buildUser(overrides);

  return prisma.user.create({ data });
}
```

No teste, basta `const user = await createUser({ name: 'Ana' });`. O `buildUser` serve para payload de requisição (não toca no banco). `createUser` serve quando você precisa do registro já persistido, por exemplo para testar `GET /users/:id`.

## Cobertura

Cobertura mostra quais linhas e branches seus testes passaram. Ela é um mapa de buracos, não uma nota.

```js
// vitest.config.js
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'node',
    setupFiles: ['./tests/setup.js'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      include: ['src/**/*.js'],
      exclude: ['src/server.js'],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 70,
      },
    },
  },
});
```

```bash
npm run test:coverage
```

O relatório HTML fica em `coverage/index.html`. Não persiga 100%: os últimos pontos costumam ser handlers de erro impossíveis de disparar. Persiga 100% dos caminhos que já quebraram de verdade e das validações de entrada.

## Watch no dia a dia, `run` na CI

Durante o desenvolvimento:

```bash
npm run test:watch
```

O Vitest reexecuta só os arquivos afetados pela última alteração. `p` pausa, `q` sai, `f` roda só os que falharam.

Na CI, sem watch, com relatório legível em log e parando no primeiro erro:

```bash
npm ci
npm run test -- --coverage --reporter=dot --bail=1
```

Se a suíte usa banco, a CI precisa de um serviço Postgres e do `prisma migrate deploy` antes do teste. O workflow completo está em [CI](../more/ci.md); o essencial é: banco de teste no ar, migrations aplicadas, `vitest run`.

## Erros comuns

- **Importar o arquivo que chama `listen`.** A suíte trava, o processo não termina ou dá `EADDRINUSE` no segundo arquivo. Exporte `app` de `src/app.js` e deixe o `listen` só em `src/server.js`.
- **Esquecer o `await` no `request(app)`.** Sem `await`, o `expect` roda antes da resposta chegar e você recebe `undefined` no `status`. Todo `request` em teste é `await`.
- **Usar o banco de desenvolvimento.** Um teste passa sozinho e falha na suíte porque outro deixou lixo na tabela. Banco separado, `TRUNCATE` no `beforeEach` e guarda na `DATABASE_URL`.
- **Testar só o status.** `expect(res.status).toBe(200)` não garante nada sobre o contrato. Verifique também o corpo, os campos obrigatórios e o `content-type`.

## Resumo

- Vitest roda os testes; Supertest faz as requisições HTTP sem abrir porta fixa.
- O app precisa ser exportado separado do `listen`, senão a suíte não termina.
- Banco de teste é obrigatório: URL própria, `TRUNCATE` entre testes e uma guarda que falha cedo.
- Factories reduzem duplicação e sobrevivem a mudanças de schema.
- `vitest` para desenvolver, `vitest run --coverage` para a CI.

## Próximo passo

Com a API testada, falta o banco definitivo. No próximo capítulo você troca o acesso manual por [Prisma + PostgreSQL](./database/prisma.md): schema, migrations, seed e como isso conversa com o que você já viu de Mongoose.
