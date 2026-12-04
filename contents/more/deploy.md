# Do compose local ao servidor

Ao final deste capítulo você vai saber colocar no ar a API que hoje roda só na sua máquina: domínio próprio, HTTPS, logs que não enchem o disco, backup testado e um caminho de volta se o deploy der errado.

## Pré-requisitos

- [Dockerizando uma aplicação web com Node.js](./docker.md) — imagem, contêiner e volume.
- O `compose.yaml` com API e banco do [capítulo de Docker Compose](./docker-compose.md).
- Uma VPS com Ubuntu 24.04 (1 vCPU e 2 GB já bastam) e um domínio apontável para ela.
- SSH por chave: senha de root exposta na internet é convite para invasão.

Não precisa de Kubernetes. Um servidor, três contêineres (`api`, `db`, `caddy`) e um script resolvem a maioria dos projetos.

## Preparando o servidor

Entre como root uma vez e crie um usuário comum: sua API não roda como root.

```bash
adduser deploy
usermod -aG sudo deploy
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy
apt install -y ufw
ufw allow OpenSSH && ufw allow 80,443/tcp && ufw --force enable

# /etc/ssh/sshd_config.d/99-hardening.conf
echo 'PasswordAuthentication no' | tee /etc/ssh/sshd_config.d/99-hardening.conf
echo 'PermitRootLogin no'        | tee -a /etc/ssh/sshd_config.d/99-hardening.conf
systemctl reload ssh
```

**Teste o SSH num terminal novo** antes de fechar o atual: trancado do lado de fora, só o console da VPS salva. Depois, o Docker pelo script oficial:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker deploy   # saia e entre de novo para valer
docker run --rm hello-world
```

## Variáveis de ambiente e segredos

Regra número um: **o `.env` de produção nunca entra no Git e nunca entra na imagem**. Se o `COPY . .` do Dockerfile copiar o arquivo, qualquer um que baixar a imagem lê a senha do banco com `docker history`.

No servidor, `install -m 600 -o deploy -g deploy /dev/null /srv/app/.env` e `chmod 700 /srv/app`. Um `.env` mínimo:

```bash
# /srv/app/.env — chmod 600, dono deploy
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://app:senha-forte@db:5432/appdb?schema=public
JWT_SECRET=valor-aleatorio-de-48-bytes
JWT_REFRESH_SECRET=outro-valor-diferente
LOG_LEVEL=info
POSTGRES_USER=app
POSTGRES_PASSWORD=senha-forte
POSTGRES_DB=appdb
```

Gere os segredos com `openssl rand -base64 48` e mantenha no repositório um `.env.example` só com os nomes das chaves. Para o que é realmente sensível, `secrets` monta o valor em `/run/secrets/<nome>` — o Postgres oficial lê `POSTGRES_PASSWORD_FILE`, mas sua API não entende esse sufixo: ou ela lê o arquivo no boot, ou fica no `env_file`. Dois detalhes que mordem: `environment:` sobrescreve o `env_file` (veja com `docker compose config`), e trocar o `JWT_SECRET` invalida **todos** os tokens — é o jeito certo de expulsar todo mundo num incidente.

## O compose de produção

Não reaproveite o `compose.yaml` de dev sem pensar: em produção você não quer Adminer, código por bind mount nem a porta do banco publicada.

```yaml
# compose.prod.yaml
services:
  api:
    image: ghcr.io/seu-usuario/minha-api:${TAG:-latest}
    restart: unless-stopped
    env_file: .env
    environment: { NODE_ENV: production }
    depends_on:
      db: { condition: service_healthy }
    expose: ["3000"]        # só na rede do compose, não na internet
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]

  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
    # sem "ports": o banco só existe dentro do compose

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config

volumes:
  pgdata:
  caddy_data:
  caddy_config:
```

Repare no `expose` em vez de `ports` na API: `ports` publica no host e passa por cima do `ufw`, que não filtra tráfego de contêiner. Quem fala com a internet é o Caddy, e só ele.

```bash
docker compose -f compose.prod.yaml config --quiet   # valida antes
docker compose -f compose.prod.yaml up -d
```

## Reverse proxy com HTTPS

O Caddy resolve HTTPS sozinho: pede o certificado ao Let's Encrypt, renova e redireciona HTTP para HTTPS. O arquivo inteiro é isso:

```caddyfile
# Caddyfile
api.seudominio.com {
    encode gzip
    reverse_proxy api:3000
}
```

Se você já tem Nginx em outros serviços, o equivalente é um `server` na porta 80 redirecionando para `https://$host$request_uri` e outro na 443 com:

```nginx
listen 443 ssl;
server_name api.seudominio.com;
ssl_certificate     /etc/letsencrypt/live/api.seudominio.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/api.seudominio.com/privkey.pem;

location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

O certificado sai com `sudo certbot --nginx -d api.seudominio.com`. Nos dois casos o proxy manda `X-Forwarded-For` e `X-Forwarded-Proto`, mas o Express ignora esses cabeçalhos até você dizer que confia nele:

```js
// src/app.js
app.set('trust proxy', 1); // 1 salto: Caddy ou Nginx na frente
```

Sem isso, `req.ip` vira o IP do contêiner do proxy (rate limit quebrado) e `req.secure` fica `false` (redirect em loop). Só teste com `curl -I https://api.seudominio.com/health` depois que o DNS propagar — antes disso o Let's Encrypt não valida o domínio.

## Logs sem encher o disco

Sua aplicação escreve em `stdout`/`stderr`, não em arquivo. Quem guarda e rotaciona é o Docker, e é isso que faz `docker logs` funcionar. Com `pino` o log sai estruturado em JSON, que é o que ferramenta de busca entende:

```js
// src/logger.js
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  // produção: JSON puro; no terminal: colorido
  ...(process.env.NODE_ENV !== 'production' && { transport: { target: 'pino-pretty' } }),
});
```

```bash
npm i pino && npm i -D pino-pretty
```

Sem rotação, o `json-file` cresce até encher o disco e derrubar o banco junto. Configure no daemon inteiro:

```json
// /etc/docker/daemon.json
{ "log-driver": "json-file", "log-opts": { "max-size": "10m", "max-file": "3" } }
```

Depois `sudo systemctl restart docker`, o que reinicia os contêineres. Também dá para limitar por serviço com `logging.options.max-size` no compose. No dia a dia:

```bash
docker compose -f compose.prod.yaml logs -f --tail=100 api
docker compose -f compose.prod.yaml logs --since 30m api | grep '"level":50'  # 50 = error
docker stats --no-stream                                                     # quem come CPU
```

Para histórico além de 30 MB, mande para um coletor (Loki, Better Stack) em vez de inflar o `max-size`.

## Backup do banco

Backup que nunca foi restaurado não é backup, é esperança. Então: dump, cópia fora da máquina e teste de restauração.

```bash
#!/usr/bin/env bash
# /srv/app/scripts/backup.sh
set -euo pipefail

cd /srv/app
set -a; source .env; set +a          # POSTGRES_USER/DB no shell
STAMP=$(date +%F-%H%M); DIR=/srv/backups
mkdir -p "$DIR"

# -T desliga o TTY: sem isso o redirecionamento corrompe o arquivo
docker compose -f compose.prod.yaml exec -T db \
  pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc > "$DIR/db-$STAMP.dump"

find "$DIR" -name 'db-*.dump' -mtime +14 -delete
```

`-Fc` é o formato customizado: comprimido e restaurável com `pg_restore`, inclusive tabela por tabela. Agende no cron:

```bash
# crontab -e, como deploy
0 3 * * * /srv/app/scripts/backup.sh >> /var/log/backup.log 2>&1
```

E leve para fora da VPS com `restic -r s3:s3.amazonaws.com/seu-bucket/backups backup /srv/backups`: se o provedor perder a máquina, o backup no mesmo disco foi junto.

Restaurar é o teste que importa. Faça num banco descartável, nunca no de produção:

```bash
docker compose -f compose.prod.yaml exec -T db psql -U "$POSTGRES_USER" -d postgres \
  -c 'CREATE DATABASE restore_test;'
docker compose -f compose.prod.yaml exec -T db pg_restore -U "$POSTGRES_USER" \
  -d restore_test --no-owner < /srv/backups/db-2026-01-01-0300.dump
```

Se o `pg_restore` reclamar de versão, o dump veio de um `pg_dump` mais novo que o servidor: versione os dois juntos. E faça isso mensalmente, não no dia do incidente.

## Rollback

Rollback de aplicação é fácil se você taguear a imagem com o commit. `latest` sozinho não volta para lugar nenhum — não existe "versão anterior do latest". No CI:

```bash
docker build -t ghcr.io/seu-usuario/minha-api:$GITHUB_SHA \
             -t ghcr.io/seu-usuario/minha-api:latest .
docker push ghcr.io/seu-usuario/minha-api:$GITHUB_SHA
```

Voltar é trocar a tag e subir de novo; o volume do banco não é tocado:

```bash
cd /srv/app
TAG=1a2b3c4 docker compose -f compose.prod.yaml pull api
TAG=1a2b3c4 docker compose -f compose.prod.yaml up -d api
curl -fsS https://api.seudominio.com/health
```

O deploy completo vira um script só:

```bash
#!/usr/bin/env bash
# /srv/app/scripts/deploy.sh
set -euo pipefail
cd /srv/app
docker compose -f compose.prod.yaml pull
docker compose -f compose.prod.yaml run --rm api npx prisma migrate deploy
docker compose -f compose.prod.yaml up -d --remove-orphans
docker image prune -f
```

Migration é onde o rollback deixa de ser trivial. `prisma migrate deploy` só anda para frente, não existe `migrate down` confiável. Por isso: dump antes do deploy, migrations compatíveis com a versão anterior (coluna nullable primeiro, remoção só dois deploys depois) e, se a migration quebrou dados, restaure o dump em vez de reverter SQL na pressa.

## Checklist de go-live

- [ ] `NODE_ENV=production` e nada de `dotenv` sobrescrevendo variável do sistema.
- [ ] `.env` com `chmod 600`, fora do Git e fora da imagem.
- [ ] Abertas só 22, 80 e 443; `docker compose ps` não mostra `5432` publicado.
- [ ] DNS apontando para a VPS e `curl -I https://...` retornando 200.
- [ ] `app.set('trust proxy', 1)` e rate limit usando `req.ip`.
- [ ] `/health` respondendo e o `healthcheck` em `healthy`.
- [ ] Rotação de log configurada e `docker system df` estável.
- [ ] Cron de backup rodando, com dump de ontem no disco **e** no bucket, e restauração testada num banco descartável.
- [ ] Monitoramento externo batendo em `/health` a cada minuto.
- [ ] Tag da imagem anterior anotada, para o rollback ser um comando.

## Erros comuns

**Publicar o Postgres com `ports: "5432:5432"`.** O firewall do host não protege porta publicada por contêiner, e em poucas horas alguém tenta senha no seu banco. Banco não precisa de porta no host: os outros serviços falam com ele por `db:5432`.

**Rodar `docker compose up -d` sem `-f` na pasta errada.** O comando pega o `compose.yaml` de dev, sobe Adminer e monta o código por bind mount — você passa a debugar um ambiente que não é o de produção. Deixe `-f compose.prod.yaml` dentro do script.

**Descobrir no incidente que o backup não restaura.** O script roda há meses, mas o dump sai vazio: TTY ligado, `pg_dump` falhando e o cron engolindo o erro. Rode a restauração de teste uma vez por mês e faça o script falhar alto com `set -euo pipefail`.

**Deixar `X-Forwarded-Proto` sem `trust proxy`.** O Express acha que a requisição é HTTP, redireciona para HTTPS, o proxy repassa: loop de redirect que só aparece atrás do Caddy. Um `app.set('trust proxy', 1)` resolve; sem ele o bug nasce direto em produção.

## Resumo

- Servidor é usuário comum, chave SSH, firewall fechado e Docker pelo script oficial.
- Segredo vive no `.env` com `chmod 600`, nunca na imagem e nunca no Git.
- Caddy (ou Nginx + certbot) termina o HTTPS; a API fica em `expose`, sem porta publicada.
- Log em `stdout` com rotação, e backup só vale depois de restaurado.
- Rollback é trocar a tag da imagem; migration exige dump anterior e mudanças compatíveis.

## Próximo passo

Você tem a API no ar, com HTTPS, log e backup. Falta automatizar lint, teste e build a cada push, publicando a imagem que o `deploy.sh` puxa — é o que a gente monta no [capítulo de CI](./ci.md).

## Fim da jornada

Se chegou até aqui, saiu de um `node index.js` e terminou com uma API em ESM, validada com Zod, autenticada com JWT, testada com Vitest e Supertest, com banco migrado por Prisma, dockerizada, com CI e rodando num servidor com domínio e HTTPS. Isso é back-end de produção.

O índice com todos os capítulos, e o convite para abrir uma issue ou mandar um pull request, está no [README do projeto](../../README.md).
