# Validação de entrada com Zod

Ao final deste capítulo você vai saber descrever o formato dos dados que a sua API aceita, validar `params`, `query` e `body` antes de tocar no banco e devolver um erro 422 legível quando alguém mandar lixo.

## Pré-requisitos

Você já deve ter o servidor rodando com rotas ([Rotas](./rotas.md)) e entender como um middleware entra na pilha de execução ([Middlewares](./middlewares.md)). O exemplo usa Node 22 com ESM (`"type": "module"` no `package.json`) e Express 5.

## Por que validar na borda

Toda requisição que chega é dado não confiável: string onde você esperava número, `null` no campo obrigatório, `status: "publshed"` (com typo), body vazio, `?limit=999999`. Se você só descobre isso lá dentro do controller, o erro vira `undefined is not a function` no meio da regra de negócio — e o cliente recebe um 500 que não explica nada.

A ideia é simples: **uma única porta de entrada** onde o dado é checado e convertido. Se passar, o resto do código pode confiar no formato. Se não passar, a resposta é 422 com a lista de campos errados, antes de qualquer query.

## Instalando

```bash
npm install zod
# ou
pnpm add zod
```

O exemplo usa Zod 4 (`zod@^4`). A API é a mesma desde a v3 para o básico; o que muda são alguns atalhos, como `z.email()` no lugar de `z.string().email()`.

## O schema é a fonte da verdade

Um schema descreve o formato esperado. Ele é declarado uma vez e usado para validar e para gerar o tipo, então não existe aquele clássico "atualizei a interface e esqueci de atualizar a validação".

Arquivo `src/schemas/post.schema.js`:

```js
import { z } from 'zod';

export const createPostSchema = z.strictObject({
  title: z.string().trim().min(3).max(120),
  content: z.string().min(1),
  status: z.enum(['draft', 'published']).default('draft'),
  tags: z.array(z.string().min(1)).max(5).default([]),
});
```

Três detalhes que economizam bug:

- `z.strictObject` recusa chaves desconhecidas. Sem isso, `{ name: "x" }` num schema de post passa calado e o campo é descartado — ou pior, chega no `INSERT`.
- `.trim()` transforma o valor. `"  "` vira `""` e aí o `min(3)` reprova de verdade.
- `.default()` preenche o valor ausente **depois** da validação. O resultado sempre tem `status` e `tags`.

Para atualização parcial, derive do mesmo schema em vez de copiar:

```js
export const updatePostSchema = createPostSchema.partial();
```

## Lendo o resultado: `parse` e `safeParse`

```js
import { createPostSchema } from './schemas/post.schema.js';

// lança ZodError se algo estiver errado
const post = createPostSchema.parse(req.body);

// devolve um resultado, sem lançar
const result = createPostSchema.safeParse(req.body);

if (!result.success) {
  console.log(result.error.issues);
  // [{ code: 'too_small', path: ['title'], message: '...' }, ...]
} else {
  console.log(result.data);
}
```

Use `parse` quando o erro pode ser lançado (é o nosso caso: o Express 5 encaminha o erro para o handler central). Use `safeParse` quando você precisa decidir na mão, por exemplo dentro de um `if` ou num script.

Repare que `result.data` **não é** o objeto original: ele passou por trim, defaults e coerções. É esse objeto que você deve usar daqui pra frente.

## Tipagem derivada

Em TypeScript você não escreve a interface: extrai do schema.

```ts
import { z } from 'zod';

export const createPostSchema = z.strictObject({
  title: z.string().trim().min(3).max(120),
  status: z.enum(['draft', 'published']).default('draft'),
});

// o que sai do schema, já com os defaults aplicados
export type CreatePostInput = z.infer<typeof createPostSchema>;

// o que pode entrar: status é opcional
export type CreatePostPayload = z.input<typeof createPostSchema>;
```

`z.infer` é o tipo de **saída**; `z.input` é o de **entrada**. Com `.default()` os dois são diferentes, e essa distinção evita aquele erro chato de "property 'status' is missing" em quem chama a função.

O ganho real: `CreatePostInput` nunca fica dessincronizado do schema, porque é o próprio schema que gera o tipo.

## Um middleware que valida params, query e body

Não vale a pena validar no controller: você repetiria o mesmo `if` em toda rota e esqueceria em uma. Um middleware resolve os três pontos de entrada de uma vez.

Arquivo `src/middlewares/validate.js`:

```js
export function validate(schemas) {
  return (req, res, next) => {
    const validated = {};

    for (const key of ['params', 'query', 'body']) {
      if (!schemas[key]) continue;

      const parsed = schemas[key].safeParse(req[key]);
      if (!parsed.success) {
        // Express 5 encaminha o erro para o handler de 4 argumentos
        return next(parsed.error);
      }
      validated[key] = parsed.data;
    }

    // guardamos separado: req.body/query continuam com o valor original
    req.validated = validated;
    next();
  };
}
```

E nas rotas:

```js
import { Router } from 'express';
import { validate } from '../middlewares/validate.js';
import { createPostSchema, listPostsQuerySchema, postIdSchema } from '../schemas/post.schema.js';
import { index, show, store } from '../controllers/post.controller.js';

export const postsRouter = Router();

postsRouter.get('/', validate({ query: listPostsQuerySchema }), index);
postsRouter.get('/:id', validate({ params: postIdSchema }), show);
postsRouter.post('/', validate({ body: createPostSchema }), store);
```

Por que `req.validated` e não `req.body = parsed.data`? Dois motivos. Primeiro, o body cru continua disponível para log e auditoria. Segundo, no Express 5 `req.query` é um **getter** — atribuir `req.query = ...` lança `TypeError` em modo estrito (e ESM é sempre estrito). Um único campo novo evita os dois problemas e deixa claro no controller de onde veio o dado.

## Validando params

Parâmetro de rota é **sempre string**. Se o `id` é UUID, valide o formato; se é número, converta:

```js
export const postIdSchema = z.strictObject({
  id: z.uuid({ error: 'id precisa ser um UUID válido' }),
});

export const commentParamsSchema = z.strictObject({
  postId: z.coerce.number().int().positive(),
  commentId: z.coerce.number().int().positive(),
});
```

`z.coerce.number()` chama `Number()` antes de validar. Ele é permissivo demais sozinho: `Number("")` é `0` e `Number("  ")` também. Por isso o `.int().positive()` vem logo depois — é ele que barra o valor vazio.

## Validando query

Query string é onde a sujeira se acumula: `page=-1`, `limit=abc`, `status=whatever`. Modele com defaults e teto:

```js
export const listPostsQuerySchema = z.strictObject({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  status: z.enum(['draft', 'published']).optional(),
  q: z.string().trim().min(2).optional(),
});
```

O `.max(100)` no `limit` não é frescura: sem teto, `?limit=100000` vira uma consulta que derruba o banco.

Cuidado com chave repetida. `?tag=node&tag=express` chega como **array** (`['node', 'express']`) no parser padrão do Express 5, e um `z.string()` reprova. Se a rota aceita múltiplos valores, declare isso:

```js
tags: z.union([z.string(), z.array(z.string())]).transform((v) => (Array.isArray(v) ? v : [v])),
```

## Respondendo 422

422 (Unprocessable Content) é o status certo para "o JSON está bem formado, mas o conteúdo não serve". Reserve o 400 para requisição malformada de verdade, como JSON quebrado.

O handler central fica **depois** das rotas e precisa dos quatro argumentos — é a assinatura que o Express usa para reconhecer um error handler:

```js
import { ZodError } from 'zod';

export function errorHandler(err, req, res, next) {
  if (err instanceof ZodError) {
    return res.status(422).json({
      error: 'validation_error',
      message: 'Um ou mais campos estão inválidos.',
      details: err.issues.map((issue) => ({
        field: issue.path.join('.') || '(raiz)',
        message: issue.message,
      })),
    });
  }

  // body com JSON inválido: o express lança esse erro no parser
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ error: 'invalid_json' });
  }

  console.error(err);
  return res.status(500).json({ error: 'internal_error' });
}
```

Resposta para `POST /posts` com `{ "title": "ab" }`:

```json
{
  "error": "validation_error",
  "message": "Um ou mais campos estão inválidos.",
  "details": [
    { "field": "title", "message": "Too small: expected string to have >=3 characters" },
    { "field": "content", "message": "Invalid input: expected string, received undefined" }
  ]
}
```

`field` vem de `issue.path`, que é o caminho dentro do objeto (`tags.0`, `author.email`). O cliente consegue destacar o campo certo no formulário sem adivinhar.

Se você preferir mensagens em português, passe `error` em cada regra:

```js
title: z.string({ error: 'título é obrigatório' }).trim().min(3, { error: 'mínimo de 3 caracteres' }),
```

E se o consumidor for um formulário HTML, `z.flattenError(err)` entrega `{ formErrors, fieldErrors }` pronto para renderizar.

No controller, o dado já chegou validado:

```js
export async function store(req, res) {
  const input = req.validated.body;
  const post = await createPost(input);
  return res.status(201).json(post);
}
```

## Erros comuns

**1. Validar dentro do controller, depois de usar o dado.** Se o `await` no banco vem antes do `safeParse`, o dado inválido já foi usado. Valide no middleware, que roda antes do handler.

**2. Achar que o TypeScript valida em runtime.** Tipos somem na compilação. Um cliente pode mandar `{"title": 42}` e o TS não vai reclamar em lugar nenhum — só o schema barra isso. Por isso o tipo deve ser derivado do schema, e não escrito à mão ao lado dele.

**3. Esquecer a coerção.** `req.params.id` é `"12"`, não `12`. Comparar com `=== 12` dá `false` e a busca não acha nada. Converta no schema com `z.coerce.number()`.

**4. Tentar sobrescrever `req.query`.** No Express 5 esse campo é read-only. `req.query = parsed.data` estoura `TypeError: Cannot set property query` e a rota cai com 500. Guarde o resultado em outro lugar, como `req.validated`.

## Resumo

- Schema Zod é a fonte da verdade: valida e gera o tipo (`z.infer` para a saída, `z.input` para a entrada).
- `safeParse` devolve `{ success, data | error }`; `parse` lança e o Express 5 leva o erro para o handler central.
- Um middleware `validate({ params, query, body })` cobre os três pontos de entrada e guarda o resultado em `req.validated`.
- Params e query chegam como string: use `z.coerce.number()` com `.int().positive()` e teto no `limit`.
- Dado inválido responde **422** com `details[].field` vindo de `issue.path`; 400 fica para JSON malformado.

## Próximo passo

Com a entrada validada, o próximo problema é saber se tudo isso continua funcionando depois da próxima alteração. Siga para [Testes com Vitest e Supertest](../testes.md) e escreva o primeiro caso mandando um body inválido para conferir o 422.
