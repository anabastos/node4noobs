# Autenticação

Ao final deste capítulo você sabe cadastrar usuário com senha hasheada no argon2, emitir access e refresh token, proteger rotas com middleware e responder 401/403 do jeito certo.

## Pré-requisitos

- [Express](./arquitetura/express.md) e [Rotas](./arquitetura/rotas.md) — vamos criar um `Router` novo.
- [Middlewares](./arquitetura/middlewares.md) — o `autentica` é só mais um deles.
- [Validação com Zod](./arquitetura/validacao.md) — validamos o body de cadastro e login.
- [Prisma + PostgreSQL](./database/prisma.md) — é onde usuário e refresh token ficam.

## Instalando

```bash
npm i argon2 jsonwebtoken cookie-parser   # com pnpm: pnpm add argon2 jsonwebtoken cookie-parser
```

O `argon2` é módulo nativo: em imagem Alpine, instale `python3 make g++` antes do build ou o `npm i` quebra.

## O modelo no banco

Duas tabelas: o usuário (com o hash, nunca a senha) e cada refresh token emitido, para poder revogar.

```prisma
model User {
  id            String         @id @default(cuid())
  email         String         @unique
  name          String
  passwordHash  String
  role          String         @default("USER")
  refreshTokens RefreshToken[]
}

model RefreshToken {
  id        String    @id @default(cuid())
  tokenHash String    @unique
  userId    String
  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  expiresAt DateTime
  revokedAt DateTime?
}
```

## Hash de senha com argon2

Senha não se guarda, se transforma — e o hash precisa ser **lento de propósito**. `md5`/`sha256` fazem bilhões de tentativas por segundo numa GPU; `argon2id` faz poucas, porque exige memória. É a recomendação atual da OWASP; bcrypt ainda serve, mas tem teto de 72 bytes e custo só de CPU.

```js
// src/lib/password.js
import argon2 from 'argon2';

// parâmetros recomendados pela OWASP: 19 MiB, 2 iterações, 1 thread
const OPCOES = { type: argon2.argon2id, memoryCost: 19456, timeCost: 2, parallelism: 1 };

export function hashSenha(senha) {
  return argon2.hash(senha, OPCOES); // o salt aleatório vem embutido no hash
}

export async function confereSenha(hash, senha) {
  try {
    return await argon2.verify(hash, senha);
  } catch {
    return false; // hash corrompido não pode derrubar o login
  }
}
```

## Tokens: access e refresh

- **access token** — JWT curto (15 min), vai em todo request. Stateless: o servidor não consulta banco.
- **refresh token** — JWT longo (30 dias), só serve para pedir um access novo. Guardamos o hash dele no banco para revogar.

```js
// src/lib/tokens.js
import jwt from 'jsonwebtoken';
import { createHash } from 'node:crypto';

const { JWT_ACCESS_SECRET, JWT_REFRESH_SECRET, ACCESS_TTL = '15m', REFRESH_TTL_DIAS = '30' } =
  process.env;

if (!JWT_ACCESS_SECRET || !JWT_REFRESH_SECRET) {
  throw new Error('Defina JWT_ACCESS_SECRET e JWT_REFRESH_SECRET no .env'); // sem default!
}

const opcoes = (expiresIn) => ({ algorithm: 'HS256', issuer: 'n4n-api', expiresIn });
// política fixa de algoritmos: sem ela a lib confia no "alg" do header (confusão HS/RS)
const verificar = (token, segredo) =>
  jwt.verify(token, segredo, { algorithms: ['HS256'], issuer: 'n4n-api' });

// payload é público (base64 puro): só id e papel, nada de senha ou e-mail
export const geraAccessToken = (u) => jwt.sign({ sub: u.id, role: u.role }, JWT_ACCESS_SECRET, opcoes(ACCESS_TTL));
export const geraRefreshToken = (u) => jwt.sign({ sub: u.id }, JWT_REFRESH_SECRET, opcoes(`${REFRESH_TTL_DIAS}d`));
export const verificaAccessToken = (t) => verificar(t, JWT_ACCESS_SECRET);
export const verificaRefreshToken = (t) => verificar(t, JWT_REFRESH_SECRET);

// o refresh já é longo e aleatório: sha256 basta, não precisa de argon2
export const hashToken = (token) => createHash('sha256').update(token).digest('hex');
```

## Cadastro e login

```js
// src/routes/auth.js
import { Router } from 'express';
import { z } from 'zod';
import { prisma } from '../lib/prisma.js';
import { hashSenha, confereSenha } from '../lib/password.js';
import { geraAccessToken, geraRefreshToken, verificaRefreshToken, hashToken } from '../lib/tokens.js';

export const authRouter = Router();

const credenciais = z.object({ email: z.string().trim().toLowerCase().email(), password: z.string().min(1) });
const cadastro = credenciais.extend({ name: z.string().trim().min(2), password: z.string().min(12, 'mínimo 12') });

// hash descartável: usado quando o e-mail não existe, para o tempo de resposta não denunciar quem tem conta
const HASH_DUMMY = await hashSenha('senha-que-ninguem-usa');

authRouter.post('/register', async (req, res) => {
  const dados = cadastro.parse(req.body); // ZodError vira 400 no error handler

  try {
    const usuario = await prisma.user.create({
      data: { name: dados.name, email: dados.email, passwordHash: await hashSenha(dados.password) },
      select: { id: true, name: true, email: true, role: true }, // nunca devolva passwordHash
    });
    return res.status(201).json(usuario);
  } catch (erro) {
    if (erro.code === 'P2002') return res.status(409).json({ erro: 'E-mail já cadastrado' });
    throw erro;
  }
});

authRouter.post('/login', async (req, res) => {
  const { email, password } = credenciais.parse(req.body);
  const usuario = await prisma.user.findUnique({ where: { email } });

  const confere = await confereSenha(usuario?.passwordHash ?? HASH_DUMMY, password);
  if (!usuario || !confere) {
    return res.status(401).json({ erro: 'E-mail ou senha inválidos' }); // mensagem genérica
  }

  return enviaTokens(res, usuario);
});

async function enviaTokens(res, usuario) {
  const accessToken = geraAccessToken(usuario);
  const refreshToken = geraRefreshToken(usuario);
  const dias30 = 30 * 24 * 60 * 60 * 1000;

  await prisma.refreshToken.create({
    data: { tokenHash: hashToken(refreshToken), userId: usuario.id, expiresAt: new Date(Date.now() + dias30) },
  });

  res.cookie('refresh_token', refreshToken, {
    httpOnly: true, // JS não lê: XSS não rouba o refresh
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    path: '/auth',
    maxAge: dias30,
  });

  return res.json({ accessToken }); // o access fica na memória do cliente
}
```

## Renovando com rotação

O refresh antigo morre a cada uso. Se alguém reapresentar um token já revogado, é sinal de roubo: derrubamos todas as sessões daquele usuário.

```js
authRouter.post('/refresh', async (req, res) => {
  const token = req.cookies?.refresh_token;
  if (!token) return res.status(401).json({ erro: 'Sessão ausente' });

  let payload;
  try {
    payload = verificaRefreshToken(token);
  } catch {
    return res.status(401).json({ erro: 'Sessão inválida' });
  }

  const salvo = await prisma.refreshToken.findUnique({ where: { tokenHash: hashToken(token) } });
  if (!salvo || salvo.revokedAt || salvo.expiresAt < new Date()) {
    // assinatura válida mas token já usado: pode ser roubo, então derruba tudo
    const where = { userId: payload.sub, revokedAt: null };
    await prisma.refreshToken.updateMany({ where, data: { revokedAt: new Date() } });
    return res.status(401).json({ erro: 'Sessão expirada, faça login de novo' });
  }

  await prisma.refreshToken.update({ where: { id: salvo.id }, data: { revokedAt: new Date() } });

  const usuario = await prisma.user.findUnique({ where: { id: payload.sub } });
  if (!usuario) return res.status(401).json({ erro: 'Usuário não existe mais' });

  return enviaTokens(res, usuario);
});

authRouter.post('/logout', async (req, res) => {
  const token = req.cookies?.refresh_token ?? '';
  const where = { tokenHash: hashToken(token) };
  await prisma.refreshToken.updateMany({ where, data: { revokedAt: new Date() } });
  return res.clearCookie('refresh_token', { path: '/auth' }).status(204).end();
});
```

## O middleware que protege a rota

```js
// src/middlewares/auth.js
import { verificaAccessToken } from '../lib/tokens.js';

export function autentica(req, res, next) {
  const [esquema, token] = (req.headers.authorization ?? '').split(' ');

  if (esquema !== 'Bearer' || !token) {
    res.set('WWW-Authenticate', 'Bearer');
    return res.status(401).json({ erro: 'Token ausente' });
  }

  try {
    const payload = verificaAccessToken(token);
    req.usuario = { id: payload.sub, role: payload.role }; // as rotas leem daqui
    return next();
  } catch (erro) {
    if (erro.name === 'TokenExpiredError') {
      return res.status(401).json({ erro: 'Token expirado', codigo: 'TOKEN_EXPIRADO' });
    }
    return res.status(401).json({ erro: 'Token inválido' });
  }
}

export function exigeRole(...roles) {
  return (req, res, next) =>
    roles.includes(req.usuario?.role) ? next() : res.status(403).json({ erro: 'Sem permissão' });
}
```

A diferença que quase todo mundo erra:

- **401 Unauthorized** — "não sei quem você é": token ausente, expirado ou com assinatura errada. O cliente deve logar ou renovar.
- **403 Forbidden** — "sei quem você é, e você não pode": usuário comum em rota de admin. Renovar token não resolve.

```js
import express from 'express';
import cookieParser from 'cookie-parser';
import { authRouter } from './routes/auth.js';
import { autentica, exigeRole } from './middlewares/auth.js';

const app = express();
app.use(express.json(), cookieParser()); // sem cookieParser, req.cookies é undefined

app.use('/auth', authRouter);
app.get('/me', autentica, (req, res) => res.json(req.usuario));
app.delete('/users/:id', autentica, exigeRole('ADMIN'), apagaUsuario);
```

## Segredos fora do código

```bash
node -p "require('node:crypto').randomBytes(48).toString('base64url')"   # rode 2x
```

Cole os dois resultados no `.env` (que fica no `.gitignore`):

```bash
DATABASE_URL="postgresql://user:senha@localhost:5432/app"
JWT_ACCESS_SECRET="cole-o-primeiro-aqui"
JWT_REFRESH_SECRET="cole-o-segundo-aqui"
```

Em produção, esses valores vêm do ambiente do container, nunca de arquivo commitado. Trocar o segredo invalida **todos** os tokens emitidos: é o único "logout global" que o JWT te dá de graça.

## O que NÃO fazer

- **Segredo no código.** `jwt.sign(payload, 'minha-api')` é o mesmo que não ter autenticação: quem lê o repositório forja um token de admin. Sem default — se a env faltar, a app morre no boot (como no `if` do `tokens.js`).
- **Token no `localStorage`.** Qualquer script da página lê, então um XSS rouba a sessão inteira. Access em memória e refresh em cookie `httpOnly` + `sameSite`; `sessionStorage` tem o mesmo defeito.
- **"Criptografar" a senha.** Hash não é criptografia (não tem volta) e `md5`/`sha1`/`sha256` são rápidos demais. Use `argon2id` e nunca compare com `===`.
- **Dado sensível no payload do JWT.** Qualquer um faz `atob` e lê; a assinatura garante que ninguém *alterou*, não que ninguém *leu*. E não devolva `passwordHash` no JSON — use `select`.

## Erros comuns

1. **Esquecer o `await` no `argon2.verify`.** `if (!confereSenha(...))` recebe uma Promise, sempre truthy — o login passa com qualquer senha. O TypeScript pega, o JavaScript não.
2. **`jwt.verify` sem `algorithms`.** Sem a lista `['HS256']`, a lib decide pelo `alg` que vem no header do token: é o caminho da confusão HS/RS (trocar RS256 por HS256 usando a chave pública como segredo).
3. **Responder 401 onde era 403 (ou 200 com `{ erro }`).** O cliente decide pelo status: 401 → renovar, 403 → "sem permissão". 200 com erro no corpo quebra o front.
4. **Não tratar `TokenExpiredError`.** Cai no `catch` genérico e vira 500; o front nunca chama `/auth/refresh` e o usuário é deslogado sem motivo.
5. **Refresh token em texto puro no banco.** Um dump vira sessão válida de todo mundo; guarde o `sha256` e compare por hash.

## Resumo

- Senha vai para o banco como hash `argon2id` (19 MiB, 2 iterações) — nunca em texto, nunca com hash rápido.
- Access é JWT de 15 min com `sub` e `role`; refresh é JWT longo com hash salvo no banco para revogação.
- Refresh em cookie `httpOnly` + `sameSite`, access só na memória do cliente.
- Middleware `autentica` valida o `Bearer` e popula `req.usuario` (401); `exigeRole` barra por papel (403).
- Segredo em variável de ambiente, sem default, e `algorithms` fixo em todo `verify`.

## Próximo passo

Agora que as rotas estão protegidas, falta provar que funcionam — e que ninguém entra sem token. Siga para [Testes de API com Vitest e Supertest](./testes.md).
