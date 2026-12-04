---
title: Integração contínua com GitHub Actions
layout: docs.hbs
---

# Integração contínua com GitHub Actions

Ao final deste capítulo você vai ter um workflow que roda lint, testes (com um Postgres de verdade) e build a cada pull request e a cada push na `main`, sem gastar minutos à toa.

## Antes de começar

Você precisa de:

- o projeto publicado no GitHub (o mesmo que montamos até aqui);
- `package-lock.json` commitado — é ele que o cache e o `npm ci` usam;
- três scripts no `package.json`: `lint`, `test` e `build`;
- Node 22 LTS na sua máquina, para reproduzir localmente o que o runner faz.

Se você ainda não tem os scripts, comece por eles. Um exemplo com Biome, Vitest e `tsc`:

```json
{
  "type": "module",
  "scripts": {
    "lint": "biome check .",
    "test": "vitest run",
    "build": "tsc -p tsconfig.json"
  }
}
```

Se você usa ESLint, `lint` vira `eslint .`. O nome do script é o contrato: o workflow chama `npm run lint`, então o resto do capítulo não muda.

Vale revisitar o capítulo de [npm](../primeiros-passos/npm.md) se `scripts` ainda parecer mágica, e o de [Docker](./docker.md) se você não sabe o que é uma imagem `postgres:16`.

## O workflow mínimo

Workflow é um arquivo YAML em `.github/workflows/`. Crie `ci.yml`:

```yaml
name: CI

# Só roda em PR para a main e em push na main.
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

# O workflow só lê o código: nada de escrever no repo.
permissions:
  contents: read

# Se você empurrar três commits seguidos no mesmo PR,
# cancela as execuções antigas em vez de rodar tudo.
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    name: lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npm run lint
```

Três coisas acontecem aqui e todas importam:

1. `actions/checkout@v4` clona o repo no runner. Sem isso, o diretório está vazio.
2. `actions/setup-node@v4` instala o Node e liga o cache do npm.
3. `npm ci` instala exatamente o que está no lockfile. Se `package.json` e lockfile divergirem, ele **falha** — e é isso que você quer num CI.

## Cache do npm

O `cache: npm` no `setup-node` guarda `~/.npm` e cria a chave a partir do hash do seu lockfile. Mudou dependência, muda a chave; não mudou, o download é instantâneo.

Funciona só se o lockfile estiver na raiz. Em monorepo ou se o lockfile mora em outra pasta, aponte o caminho:

```yaml
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: packages/api/package-lock.json
```

Se o time usa **pnpm**, o cache muda de dono — quem guarda o store é o `pnpm/action-setup`:

```yaml
      - uses: pnpm/action-setup@v4
        with:
          version: 9

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm

      - run: pnpm install --frozen-lockfile
```

`--frozen-lockfile` é o `npm ci` do pnpm: falha se o lockfile precisar mudar.

## Matrix de versões

Matrix é um laço: o GitHub cria uma cópia do job para cada combinação. Aqui, uma por versão de Node:

```yaml
  test:
    name: test (node ${{ matrix.node-version }})
    runs-on: ubuntu-latest
    timeout-minutes: 15
    strategy:
      # Um erro em uma versão não cancela as outras:
      # você quer ver o relatório completo, não o primeiro que quebrou.
      fail-fast: false
      matrix:
        node-version: [22, 24]
    env:
      DATABASE_URL: postgresql://ci:ci@localhost:5432/app_test
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - run: npm ci
      - run: npm test
```

O nome do job usa `${{ matrix.node-version }}`, então a aba de checks mostra `test (node 22)` e `test (node 24)`. Sem isso, os dois aparecem como `test` e você não sabe qual falhou.

Duas versões bastam na prática: a LTS que você usa em produção e a mais nova que você pretende adotar. Cada versão extra custa minutos e quase nunca pega bug diferente.

## Um Postgres de verdade no job

Teste que mocka o banco testa o mock. O GitHub Actions deixa você subir serviços ao lado do job:

```yaml
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        node-version: [22, 24]
    env:
      DATABASE_URL: postgresql://ci:ci@localhost:5432/app_test
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: ci
          POSTGRES_PASSWORD: ci
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
        # O runner só começa os steps quando isto responder.
        options: >-
          --health-cmd "pg_isready -U ci -d app_test"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm
      - run: npm ci

      # Migrations antes dos testes: o banco sobe vazio.
      - run: npx prisma migrate deploy

      - run: npm test
```

Detalhes que economizam meia hora de debug:

- A senha `ci` é descartável. O container morre no fim do job — isso **não** é secret e não precisa de `secrets`.
- Com `ports:`, o job acessa `localhost:5432`. Se o job rodasse dentro de um container, o host seria `postgres`, o nome do serviço. Os dois erros são clássicos e a mensagem é sempre `ECONNREFUSED`.
- `--health-cmd "pg_isready -U ci -d app_test"` faz o runner esperar o Postgres aceitar conexão. Sem isso, o passo de migration às vezes acorda antes do banco.
- `prisma migrate deploy` aplica o que já está versionado em `prisma/migrations`. Nunca use `migrate dev` no CI: ele tenta criar migration e pede confirmação interativa.
- Se o seu teste sobe e limpa o banco sozinho (truncate entre casos), não precisa de nada além disso. Cada combinação da matrix tem o seu próprio container, então as execuções não se atrapalham.

## Build separado, depois dos testes

Build é o passo que prova que o código compila para produção. Ele não precisa rodar em toda versão do Node: um build verde em uma versão já diz o que você quer saber.

```yaml
  build:
    name: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    # Só faz sentido buildar se lint e todos os testes passaram.
    needs: [lint, test]
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npm run build

      # O artefato fica disponível para download na página da execução.
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
          retention-days: 7
```

`needs: [lint, test]` é o que transforma três jobs soltos em um pipeline: se o lint quebrar, o build nem começa, e o check final fica vermelho por um motivo só.

## Rodar só em PR e na main

O gatilho é a parte que mais gente erra. Compare:

```yaml
# Roda em tudo: toda branch, todo push, todo PR. Desperdício.
on: [push, pull_request]
```

```yaml
# Roda no que importa: PR mirando main e commits na main.
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
```

A diferença é o custo. Num repo com dez pessoas, a primeira opção multiplica execuções por branch abandonada. A segunda cobre o fluxo real: PR é onde o código é revisado, `main` é o que vai para produção — e é ali que você quer o selo verde antes do deploy.

Dois comportamentos que valem saber:

- `pull_request` roda o código **do PR** em um contexto isolado e não entrega secrets para PRs de fork. Isso é proteção, não bug.
- Se você quer que o merge só aconteça com CI verde, marque os jobs como obrigatórios em *Settings → Branches → Branch protection rules*. O workflow sozinho não bloqueia nada.

Para testar o YAML sem empurrar commit, instale o [`act`](https://github.com/nektos/act) e rode:

```bash
act pull_request -j test
```

Ele usa Docker para simular o runner. Não é idêntico ao GitHub, mas pega erro de sintaxe e de caminho em segundos.

## Erros comuns

**1. `cache: npm` sem lockfile.** O job morre com `Dependencies lock file is not found in /home/runner/work/...`. Ou você commita o `package-lock.json`, ou aponta `cache-dependency-path` para onde ele está. Cache não substitui lockfile.

**2. Usar `npm install` no CI.** `install` pode atualizar o lockfile silenciosamente e instalar versões que ninguém testou. Use `npm ci` (ou `pnpm install --frozen-lockfile`). Ele é mais rápido e falha quando o lockfile está dessincronizado — o que é o comportamento correto.

**3. Teste conectando antes do banco subir.** Sintoma: `ECONNREFUSED 127.0.0.1:5432` ou `database "app_test" does not exist`. Faltou o bloco `options` com `pg_isready`, faltou `prisma migrate deploy`, ou o job está tentando `postgres` como host quando deveria ser `localhost` (job na máquina do runner).

**4. `push` sem filtro de branch.** Sem `branches: [main]`, todo push em toda branch dispara o pipeline inteiro, incluindo o Postgres. Em duas semanas alguém desativa o CI "porque demora". Filtre o gatilho, não o teste.

## Resumo

- Workflow mora em `.github/workflows/ci.yml`; `on:` define quando roda e `jobs:` define o que roda.
- `npm ci` + `cache: npm` no `setup-node` dão instalação reprodutível e rápida; pnpm troca por `pnpm/action-setup` + `cache: pnpm`.
- `strategy.matrix` replica o job por versão de Node; `fail-fast: false` mostra todos os resultados.
- `services:` sobe um Postgres real no job; `--health-cmd pg_isready` e `migrate deploy` evitam a corrida na largada.
- `build` com `needs: [lint, test]` fecha o pipeline; `on:` filtrado em `pull_request` e `push` para `main` mantém o custo baixo.

## Próximo passo

CI verde é o pré-requisito, não o fim. No próximo capítulo você leva a aplicação do compose local para um servidor de verdade: variáveis de ambiente, proxy reverso, logs e backup.

➡️ [Do compose local para o servidor](./deploy.md)
