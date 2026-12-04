<p align="center">
  <a href="https://github.com/anabastos/node4noobs">
    <img src="./assets/node.svg" alt="Logo" height="120">
  </a>
</p>

<h3 align="center">
  Node4Noobs
  <br />
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License MIT"></a>
  <img src="https://img.shields.io/badge/node-22%20LTS-3c873a.svg" alt="Node 22 LTS">
  <img src="https://img.shields.io/badge/ESM-import%2Fexport-95ff77.svg" alt="ESM">
</h3>

<p align="center">
  Do zero à API madura — com autenticação, banco, testes e deploy.<br />
  <a href="#sumário">Sumário</a> · <a href="https://github.com/anabastos/node4noobs/issues">Issues</a>
</p>

## Por que esse tutorial existe

O tutorial ensina o ecossistema Node.js **fazendo**: um projeto de linha de comando pra entender o core
e, depois, uma API que chega em produção com validação, autenticação, banco, testes automatizados,
container e CI. Nada de "aqui está a sintaxe, boa sorte".

Ferramental de 2026, não de 2016: **Node 22 LTS**, **ESM**, **Express 5**, **Zod**, **Prisma +
PostgreSQL**, **Vitest + Supertest**, **Docker Compose**, **GitHub Actions** e **argon2** — com o
alternativo (CommonJS, Jest, Mongoose) explicado quando faz sentido.

### Pré-requisitos

Linha de comando e JavaScript básico. Se faltar base, dá um pulo em
[javascript4noobs](https://github.com/ThiagoDellaNoce/javascript4noobs) ou
[zsh4noobs](https://github.com/edersonferreira/zsh4noobs).

### O que é Node.js?

Não é linguagem nem framework: é um ecossistema cross-platform pra rodar JavaScript fora do navegador —
com I/O assíncrono, biblioteca padrão grande e o `npm` do lado. Hoje é usado nos dois lados (front e back).

## Sumário

### 1. Primeiros passos

- [O que é Node.js](./contents/primeiros-passos/sobre.md)
- [Instalação](./contents/primeiros-passos/instalacao.md)
- [NPM](./contents/primeiros-passos/npm.md)
- [Módulos](./contents/primeiros-passos/modulos.md)
- [Configurações iniciais](./contents/primeiros-passos/config.md)
- [Estrutura de um projeto](./contents/primeiros-passos/estrutura.md) — `src/`, camadas, `.env`, scripts
- [Event loop](./contents/primeiros-passos/event-loop.md)

### 2. Projeto de API

**2.1 Arquitetura**

- [Básicos de HTTP](./contents/api/arquitetura/http.md)
- [Express](./contents/api/arquitetura/express.md)
- [Rotas](./contents/api/arquitetura/rotas.md)
- [Config](./contents/api/arquitetura/config.md)
- [Middlewares](./contents/api/arquitetura/middlewares.md)
- [Controllers](./contents/api/arquitetura/controllers.md)
- [Validação com Zod](./contents/api/arquitetura/validacao.md)

**2.2 Banco de dados**

- [Mongoose (MongoDB)](./contents/api/database/mongoose.md)
- [Prisma + PostgreSQL](./contents/api/database/prisma.md)

**2.3 Autenticação**

- [Login, JWT e senha com argon2](./contents/api/autenticacao.md)

**2.4 Testes**

- [Vitest + Supertest](./contents/api/testes.md)

**2.5 Rodando e publicando**

- [Docker Compose: app, banco e adminer](./contents/more/docker-compose.md)
- [CI com GitHub Actions](./contents/more/ci.md)
- [Deploy: do compose local pro servidor](./contents/more/deploy.md)

### 3. Node no dia a dia

- [Console](./contents/more/console.md)
- [NPX](./contents/more/npx.md)
- [Node.js via Docker](./contents/more/docker.md)

### 4. Roadmap (o que ainda falta)

Issues abertas, contribuição bem-vinda:

- [ ] Projeto de linha de comando (file system, streams, path, os)
- [ ] Promises, callbacks e async/await a fundo
- [ ] TypeScript num projeto Node
- [ ] Documentação de API com Swagger/OpenAPI
- [ ] NestJS (quando faz sentido sair do Express)
- [ ] Escala: cluster, workers, filas

## Quero contribuir

1. Faça um fork do repositório
2. Crie um branch com o padrão `feature/commit-maneiro`
3. Escreva o conteúdo **completo** (sem "TODO" e sem "em breve")
4. Abra um pull-request explicando o que entrou
5. Espera a revisão — e tchadam, tá pronto o sorvetinho ✨

Cada capítulo segue o mesmo formato: o que você vai saber fazer → pré-requisitos → conteúdo em seções →
**erros comuns** → **resumo** → **próximo passo**.

## Contribuidores

<a href="https://github.com/anabastos"><img src="https://avatars3.githubusercontent.com/u/10088900" title="anabastos" width="72" height="72"></a>
<a href="https://github.com/PoorlyDefinedBehaviour"><img src="https://avatars0.githubusercontent.com/u/17282221" title="PoorlyDefinedBehaviour" width="72" height="72"></a>
<a href="https://github.com/hugogomess"><img src="https://avatars3.githubusercontent.com/u/30708062" title="hugogomess" width="72" height="72"></a>
<a href="https://github.com/kkfuri"><img src="https://avatars0.githubusercontent.com/u/42350846" title="kkfuri" width="72" height="72"></a>

## Autores

- **Ana Luiza Portello Bastos (anabastos)** — _Software Engineer & Member of He4rt Developers_ · [Twitter](https://twitter.com/naluhh)

<p align="center">Made with 💜</p>
