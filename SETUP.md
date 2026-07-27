# Setup Guide

This guide covers local development setup for the DevSocial platform.

> [!CAUTION]
> Access to the source code is restricted. This guide is for authorized contributors only.

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Go | 1.22+ | Build microservices |
| Node.js | 20+ | Frontend development |
| Docker | 24+ | Container runtime |
| Docker Compose | 2.24+ | Multi-container orchestration |
| Make | any | Build automation |

---

## Step 1: Clone the Repository

```bash
git clone <private-repo-url>
cd DevSocialCommunityApp
```

## Step 2: Configure Environment

Create `.env` in the project root:

```bash
# Required: AWS credentials for media uploads
AWS_REGION=eu-north-1
AWS_S3_BUCKET=devsocial-media
AWS_ACCESS_KEY=your-access-key
AWS_SECRET_KEY=your-secret-key

# Optional: OAuth provider credentials
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITLAB_CLIENT_ID=
GITLAB_CLIENT_SECRET=
BITBUCKET_CLIENT_ID=
BITBUCKET_CLIENT_SECRET=

# Optional: GitHub token for sync service
GITHUB_TOKEN=
```

Create `client/.env.local`:

```bash
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_WS_URL=ws://localhost:8080/ws
ADMIN_SECRET_PATH=admin-a8xK3m9pQw2Rz5vY  # change this
```

## Step 3: Start Backend Services

```bash
docker compose up -d
```

This starts all 20 containers:

| Container | Port | Purpose |
|---|---|---|
| gateway_service | 8080 | GraphQL + WebSocket |
| user_service | 60001 | Users, auth, OAuth |
| post_service | 60002 | Posts, Q&A, tags |
| media_service | 60003 | S3 media upload |
| feed_service | 60004 | Feed algorithms |
| social_service | 60005 | Reactions, replies |
| moderation_service | 60007 | Reports, moderation |
| search_service | 60008 | Full-text search |
| follow_service | 60009 | Follow/unfollow |
| notification_service | 60010 | Notifications |
| community_service | 60011 | Communities |
| messaging_service | 60012 | E2EE messaging |
| sync_service | 60013 | GitHub sync |
| reputation_service | 60014 | XP, levels, badges |
| event_service | 60015 | Events |
| job_service | 60016 | Jobs |
| postgres | 5432 | Relational database |
| mongodb | 27017 | Document database |
| redis | 6379 | Feed cache |
| nats | 4222 | Event bus |

Observability stacks (Prometheus :9090, Grafana :3000, Jaeger :16686, Loki :3100) are also started.

Check status:

```bash
docker compose ps
```

Wait for all services to show `healthy`. This can take 30–60 seconds on first run.

## Step 4: Start Frontend

```bash
cd client
npm install
npm run dev
```

The frontend is now available at `http://localhost:3000`. It proxies GraphQL requests to the gateway at `localhost:8080`.

## Step 5: Verify

1. Open `http://localhost:3000` — you should see the landing page
2. Register a new account via the sign-up flow
3. Create a post, browse communities, send a message
4. Check the GraphQL playground at `http://localhost:8080/playground`

## Common Commands

```bash
# View service logs
docker compose logs -f gateway_service
docker compose logs -f messaging_service

# Rebuild a single service
docker compose build user_service
docker compose up -d user_service

# Run frontend tests
cd client && npm test

# Run all service health checks
docker compose ps --filter "status=running"

# Stop everything
docker compose down

# Stop and remove volumes (fresh start)
docker compose down -v
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Gateway health failing | PostgreSQL not ready | `docker compose restart gateway_service` after other services are healthy |
| `ECONNREFUSED` from frontend | Gateway not started | Check `docker compose ps`, ensure gateway is healthy |
| Upload fails | Missing AWS credentials | Verify `.env` has valid AWS keys |
| OAuth redirect fails | Missing OAuth client ID | Add credentials to `.env` and restart user_service |
| Messaging fails | No ECDH key registered | Register a public key via the UI (automatic on first message) |
| Docker builds slow on Windows | WSL2 file system overhead | Move repo into WSL2 filesystem (`\\wsl.localhost\...`) |
