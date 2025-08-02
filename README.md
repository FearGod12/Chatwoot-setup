# 🚀 Chatwoot Deployment with Docker (macOS)

This guide walks you through setting up [Chatwoot](https://github.com/chatwoot/chatwoot) on your **MacBook Pro** using Docker for local production-like deployment. Tested as of **2025-08-02**.

---

## 📋 Prerequisites

Make sure you have the following installed:

- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- Docker Compose (comes with Docker Desktop v2+)
- Terminal and `curl`

Check versions:

```bash
docker --version
docker compose version
```

---

## 📁 1. Create Project Directory

```bash
mkdir ~/chatwoot
cd ~/chatwoot
```

---

## 📥 2. Download Required Files

```bash
curl -o .env https://raw.githubusercontent.com/chatwoot/chatwoot/develop/.env.example
curl -o docker-compose.yaml https://raw.githubusercontent.com/chatwoot/chatwoot/develop/docker-compose.production.yaml
```

---

## ⚙️ 3. Update `.env` Configuration

Edit `.env`:

```env
POSTGRES_PASSWORD=supersecretpassword123
REDIS_URL=redis://redis:6379
ENABLE_ACCOUNT_SIGNUP=false
RAILS_ENV=production
```

You can use `nano .env` or any editor.

---

## ⚙️ 4. Update `docker-compose.yaml`

Remove port bindings (internal-only services), and update `postgres` and `redis` sections like this:

```yaml
postgres:
  image: pgvector/pgvector:pg16
  restart: always
  volumes:
    - postgres_data:/var/lib/postgresql/data
  environment:
    - POSTGRES_DB=chatwoot
    - POSTGRES_USER=postgres
    - POSTGRES_PASSWORD=supersecretpassword123

redis:
  image: redis:alpine
  restart: always
  command: ["sh", "-c", "redis-server --requirepass \"$REDIS_PASSWORD\""]
  env_file: .env
  volumes:
    - redis_data:/data
```

Remove the `ports:` section for both to avoid host port conflicts.

---

## 🧹 5. Clean Up (if needed)

```bash
docker compose down -v
```

---

## 🧱 6. Start Dependencies

```bash
docker compose up -d postgres redis
```

Wait until:

- Postgres shows: `database system is ready to accept connections`
- Redis shows: `Ready to accept connections`

---

## 🗄️ 7. Prepare the Database

```bash
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
```

---

## 🚀 8. Start Chatwoot

```bash
docker compose up -d
```

---

## ✅ 9. Verify

```bash
curl -I http://localhost:3000/api
```

Should return:

```
HTTP/1.1 200 OK
```

Then visit in browser:

```
http://localhost:3000
```

---

## 🎉 You're Done!

You now have a fully working local Chatwoot instance running in Docker.

---

## 🔁 To Stop / Restart Later

```bash
docker compose down
docker compose up -d
```

