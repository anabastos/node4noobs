# Estruturando o projeto

Ao final deste capítulo você vai saber organizar um projeto Node em pastas, separar responsabilidades, carregar variáveis de ambiente sem vazar segredo e configurar os scripts do `package.json`.

## Pré-requisitos

- Node 22 instalado ([instalação](./instalacao.md))
- Saber criar um projeto e instalar dependências ([NPM](./npm.md))
- Entender `import`/`export` ([módulos](./modulos.md))

## Por que se preocupar com a estrutura

No começo, tudo cabe em um `index.js`. Depois de duas semanas, esse arquivo tem rota, conexão com banco, regra de negócio e `console.log` de debug no mesmo lugar. O problema não é estético: é que ninguém (nem você daqui a um mês) consegue testar ou trocar uma peça sem quebrar outra.

Estrutura serve para responder três perguntas rápido: onde eu coloco código novo, o que pode importar o quê, e como isso roda em desenvolvimento e em produção.

## A estrutura base

```text
projeto/
├─ src/
│  ├─ config/
│  │  └─ env.js
│  ├─ modules/
│  │  └─ usuarios/
│  │     ├─ usuarios.routes.js
│  │     ├─ usuarios.controller.js
│  │     ├─ usuarios.service.js
│  │     └─ usuarios.repository.js
│  ├─ middlewares/
│  │  └─ erro.js
│  ├─ app.js
│  └─ server.js
├─ tests/
│  └─ usuarios.test.js
├─ .env
├─ .env.example
├─ .gitignore
└─ package.json
```

Duas decisões importantes aqui:

- **Código em `src/`**, não na raiz. A raiz fica para configuração (`package.json`, `.env`, `compose.yaml`, CI). Assim dá para apagar `src/` e o projeto continua sendo um projeto Node válido, e ferramentas não precisam varrer `node_modules` e `dist` para achar arquivo.
- **Pastas por funcionalidade** (`modules/usuarios/`) e não por tipo (`controllers/`, `services/` espalhados). Quando você mexe em usuários, mexe em uma pasta só. Em projetos pequenos os dois funcionam; por funcionalidade escala melhor.

## `src/app.js` e `src/server.js`: por que separar

O `app.js` monta o Express e devolve a aplicação. O `server.js` chama `listen`. Parece redundante, mas é o que permite testar a API sem subir uma porta: o teste importa o `app` direto e o Supertest fala com ele.

```js
// src/app.js
import express from 'express';
import { usuariosRoutes } from './modules/usuarios/usuarios.routes.js';
import { erroMiddleware } from './middlewares/erro.js';

export const app = express();

app.use(express.json());
app.use('/usuarios', usuariosRoutes);
app.use(erroMiddleware); // sempre por último
```

```js
// src/server.js
import { app } from './app.js';
import { env } from './config/env.js';

app.listen(env.port, () => {
  console.log(`API rodando em http://localhost:${env.port}`);
});
```

`app.js` não sabe em que porta roda, não lê `.env` diretamente e não decide nada de infraestrutura. Quem orquestra é o `server.js`.

## As camadas, na prática

O caminho de uma requisição é sempre o mesmo:

1. **rota** — qual URL e método, e qual controller responde;
2. **controller** — traduz HTTP: lê `req`, escolhe status, devolve `res`;
3. **service** — regra de negócio, sem saber o que é `req` ou `res`;
4. **repository** — acesso a dados (banco, API externa, arquivo).

```js
// src/modules/usuarios/usuarios.routes.js
import { Router } from 'express';
import { criarUsuario } from './usuarios.controller.js';

export const usuariosRoutes = Router();

usuariosRoutes.post('/', criarUsuario);
```

```js
// src/modules/usuarios/usuarios.controller.js
import { usuariosService } from './usuarios.service.js';

export async function criarUsuario(req, res) {
  const usuario = await usuariosService.criar(req.body);
  res.status(201).json(usuario);
}
```

```js
// src/modules/usuarios/usuarios.service.js
import { usuariosRepository } from './usuarios.repository.js';

export const usuariosService = {
  async criar({ nome, email }) {
    if (!nome || !email) {
      const erro = new Error('nome e email são obrigatórios');
      erro.status = 400;
      throw erro;
    }

    return usuariosRepository.criar({ nome, email });
  },
};
```

```js
// src/modules/usuarios/usuarios.repository.js
const usuarios = []; // troque por Prisma quando tiver banco

export const usuariosRepository = {
  async listar() {
    return usuarios;
  },

  async criar({ nome, email }) {
    const usuario = { id: crypto.randomUUID(), nome, email };
    usuarios.push(usuario);
    return usuario;
  },
};
```

`crypto` é global no Node 22, não precisa importar. E no Express 5 um `async` que rejeita cai direto no middleware de erro — não precisa mais de `try/catch` em toda rota.

O middleware de erro é o único com quatro parâmetros. Se você esquecer o `next`, o Express trata a função como middleware comum e o erro passa batido.

```js
// src/middlewares/erro.js
export function erroMiddleware(erro, req, res, next) {
  const status = erro.status ?? 500;
  res.status(status).json({ erro: erro.message });
}
```

## Variáveis de ambiente e `config/env.js`

Regra de ouro: **só o `src/config/env.js` lê `process.env`**. O resto do código importa `env`. Isso te dá um lugar único para validar, converter tipo e documentar o que a aplicação precisa para rodar.

```bash
npm i dotenv
# ou: pnpm add dotenv
```

```bash
# .env — nunca commite este arquivo
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/app
JWT_SECRET=troque-isto
```

```bash
# .env.example — este vai para o repositório, sem valores reais
NODE_ENV=development
PORT=3000
DATABASE_URL=
JWT_SECRET=
```

```js
// src/config/env.js
import 'dotenv/config';

function obrigatoria(chave) {
  const valor = process.env[chave];
  if (!valor) throw new Error(`Variável de ambiente ${chave} não definida`);
  return valor;
}

export const env = {
  nodeEnv: process.env.NODE_ENV ?? 'development',
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: obrigatoria('DATABASE_URL'),
  jwtSecret: obrigatoria('JWT_SECRET'),
};
```

Se faltar variável, o processo morre no boot com uma mensagem clara — melhor do que descobrir no meio de um request que o `JWT_SECRET` era `undefined`. Em produção o `.env` não deve existir: as variáveis vêm do host (Docker, CI, painel do provedor), e o `dotenv` só completa o que ainda não está definido.

Se quiser um validador de verdade, com tipo e mensagem por campo, o caminho é o Zod — é o que usamos no capítulo de validação.

## `package.json`: ESM, engines e scripts

```json
{
  "name": "minha-api",
  "version": "1.0.0",
  "type": "module",
  "engines": {
    "node": ">=22"
  },
  "scripts": {
    "dev": "node --watch src/server.js",
    "start": "node src/server.js",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "biome check ."
  }
}
```

- `"type": "module"` liga ESM em todos os `.js` do projeto.
- `engines` documenta a versão mínima. Não impede rodar em versão antiga, mas avisa no `npm install` e no CI.
- `node --watch` substitui o `nodemon`. Menos uma dependência de desenvolvimento.
- `start` não tem flag nenhuma: em produção você não quer watcher nem arquivo local.

Se preferir não instalar o `dotenv`, o Node 22 tem `--env-file=.env` (e `--env-file-if-exists=.env`) nativo. Funciona, mas escapa do `config/env.js`: escolha um caminho e use em todos os ambientes, senão metade do time roda com `.env` carregado e a outra metade não.

Com pnpm os scripts são os mesmos (`pnpm dev`, `pnpm test`); só a instalação muda.

## ESM na prática: três detalhes que quebram o build

**1. Extensão no import.** Em ESM o caminho é o nome real do arquivo:

```js
import { env } from './config/env.js'; // certo
// import { env } from './config/env';  // ERR_MODULE_NOT_FOUND
```

**2. `__dirname` não existe.** No lugar dele:

```js
import path from 'node:path';

const caminho = path.join(import.meta.dirname, 'templates');
```

`import.meta.dirname` já vem pronto no Node 22 — sem `fileURLToPath` na mão.

**3. Ordem de carregamento do `dotenv`.** Imports ESM são avaliados antes do corpo do módulo. Se um arquivo lê `process.env` no topo e o `dotenv/config` é importado depois dele, o valor vem `undefined`. Por isso o `import 'dotenv/config'` fica na primeira linha do `env.js`, e todo mundo importa `env` em vez de `process.env`.

E `import` de pacote usa o prefixo `node:` quando o módulo é nativo. Não é obrigatório, mas deixa óbvio o que é dependência externa:

```js
import fs from 'node:fs/promises';
import express from 'express';
```

## Testes e `.gitignore`

Teste mora em `tests/` na raiz quando é de integração (sobe o `app` inteiro) e ao lado do arquivo quando é unitário (`usuarios.service.test.js`). Escolha uma convenção e mantenha — o Vitest acha os dois.

```gitignore
node_modules/
.env
.env.*
!.env.example
coverage/
dist/
```

A linha `!.env.example` é a exceção que garante que o exemplo vai para o repositório mesmo com `.env.*` ignorado.

## Erros comuns

- **Regra de negócio no controller.** `if` de validação e acesso a banco dentro da rota funcionam até a segunda entidade. Quando o mesmo cálculo é necessário em outro lugar, você copia. Deixe o controller só traduzir HTTP.
- **`.env` commitado.** Chave que vazou no Git continua no histórico mesmo depois de apagada. Configure o `.gitignore` antes do primeiro commit e versione só o `.env.example`.
- **`process.env` espalhado pelo código.** Sem um `config/env.js`, cada arquivo decide se trata ausência, converte número e qual default usar. Centralize.
- **`dotenv` importado tarde.** O sintoma é `undefined` em uma variável que está no `.env`. Confira se o módulo que lê a variável importa `env` (e não `process.env` direto) e se o import do `dotenv` está no topo da cadeia.

## Resumo

- Código em `src/`, configuração na raiz; pastas por funcionalidade (`modules/usuarios`).
- `app.js` monta o Express, `server.js` escuta a porta — assim dá para testar sem subir servidor.
- Fluxo rota → controller → service → repository; cada camada só conhece a de baixo.
- Variáveis de ambiente passam por `src/config/env.js`; `.env` fica fora do Git e `.env.example` entra.
- `"type": "module"`, `node --watch` no dev e `engines` no `package.json` substituem Babel e nodemon.

## Próximo passo

Com a casa arrumada, dá para subir a API de verdade: [Express](../api/arquitetura/express.md).
