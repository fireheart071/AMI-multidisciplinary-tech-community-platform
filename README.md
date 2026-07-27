# AMI

**A multidisciplinary technology community platform** — blogs, Q&A, real-time chat, events, jobs, project showcases, reputation, E2EE messaging, and more.

> Built with 16 Go microservices + Next.js 16 frontend. End-to-end encrypted messaging. Full observability stack.

---

## At a Glance

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16, TypeScript, Tailwind CSS v4, shadcn/ui, Apollo Client v4, Zustand |
| **Gateway** | GraphQL (gqlgen) — single entry point, JWT auth, rate limiting, WebSocket push |
| **Backend** | 16 Go microservices communicating via gRPC |
| **Databases** | PostgreSQL (relational) + MongoDB (documents) |
| **Event Bus** | NATS — async, at-least-once delivery |
| **Media** | AWS S3 with server-side upload |
| **Observability** | Prometheus, Jaeger, Grafana, Loki, Promtail |
| **Messaging** | End-to-end encrypted (ECDH P-256 + AES-256-GCM + HKDF-SHA256) |
| **Real-time** | WebSocket (gorilla/websocket) — notifications, message delivery, typing indicators |
| **Containers** | Docker Compose (16 services + 4 infra), Kubernetes manifests |
| **Security** | JWT rotation, refresh tokens, session management, rate limiting, user blocking |

---

## Table of Contents

- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [API](#api)
- [Setup](#setup)

---

## Architecture

<details>
<summary>Expand architecture</summary>

### System Topology

```mermaid
graph TB
    Client[Web Browser / PWA]
    Gateway[gateway_service :8080<br/>GraphQL + WebSocket]

    subgraph Backend[16 Go Microservices]
        User[user_service :60001<br/>Users, Auth, OAuth, Sessions]
        Post[post_service :60002<br/>Posts, Q&A, Tags, Edit History]
        Media[media_service :60003<br/>S3 Upload]
        Feed[feed_service :60004<br/>Personalized & Trending Feeds]
        Social[social_service :60005<br/>Reactions, Replies]
        Moderation[moderation_service :60007<br/>Reports, Content Moderation]
        Search[search_service :60008<br/>Full-Text Search]
        Follow[follow_service :60009<br/>Follow / Unfollow]
        Notification[notification_service :60010<br/>Notifications, Preferences]
        Community[community_service :60011<br/>Communities, Members]
        Messaging[messaging_service :60012<br/>E2EE Encrypted Messaging]
        Sync[sync_service :60013<br/>GitHub Sync]
        Reputation[reputation_service :60014<br/>XP, Levels, Badges, Leaderboard]
        Event[event_service :60015<br/>Events, Registrations]
        Job[job_service :60016<br/>Jobs, Applications]
    end

    subgraph Storage[Databases]
        PG[(PostgreSQL<br/>Users, Communities,<br/>Media, Follows,<br/>Events, Jobs,<br/>Reputation, Sessions)]
        Mongo[(MongoDB<br/>Posts, Reactions,<br/>Replies, Messages,<br/>Notifications,<br/>Moderation)]
        Redis[(Redis<br/>Feed Cache)]
    end

    subgraph Infra[Infrastructure]
        NATS[NATS Event Bus]
        S3[AWS S3<br/>Media Storage]
        Prom[Prometheus]
        Graf[Grafana]
        Jaeger[Jaeger Tracing]
        Loki[Loki + Promtail<br/>Log Aggregation]
    end

    Client --> Gateway
    Gateway --> gRPC{gRPC}
    gRPC --> User
    gRPC --> Post
    gRPC --> Media
    gRPC --> Feed
    gRPC --> Social
    gRPC --> Moderation
    gRPC --> Search
    gRPC --> Follow
    gRPC --> Notification
    gRPC --> Community
    gRPC --> Messaging
    gRPC --> Sync
    gRPC --> Reputation
    gRPC --> Event
    gRPC --> Job

    User --> PG
    Post --> Mongo
    Social --> Mongo
    Moderation --> Mongo
    Search --> Mongo
    Messaging --> Mongo
    Notification --> Mongo
    Community --> PG
    Media --> PG
    Follow --> PG
    Event --> PG
    Job --> PG
    Sync --> PG
    Reputation --> PG
    Feed --> Redis

    Post -.->|NATS| Notification
    Social -.->|NATS| Notification
    Community -.->|NATS| Notification
    Messaging -.->|NATS| Notification
    Follow -.->|NATS| Feed
    Post -.->|NATS| Feed

    Gateway -.->|WebSocket| Client
    Notification -.->|NATS| Gateway
    Messaging -.->|NATS| Gateway
```

### Request Flow

```mermaid
sequenceDiagram
    participant C as Browser
    participant G as Gateway (:8080)
    participant S as Microservice
    participant DB as Database

    C->>G: HTTP POST /graphql (JWT in Authorization header)
    G->>G: Validate JWT, rate limit check
    G->>S: gRPC call (JWT forwarded as metadata)
    S->>S: Validate token via user_service
    S->>DB: Query / Write
    DB-->>S: Result
    S-->>G: gRPC response
    G-->>C: GraphQL JSON response
```

### Event Bus Flow

```mermaid
sequenceDiagram
    participant S1 as Service A
    participant N as NATS
    participant S2 as Service B
    participant WS as Gateway WebSocket

    S1->>N: Publish event (e.g. post.created)
    N-->>S2: Deliver to subscriber
    S2->>S2: Process event
    N-->>WS: Deliver to gateway subscriber
    WS->>WS: Fan-out to connected clients
```

### E2EE Messaging Flow

```mermaid
sequenceDiagram
    participant A as User A (sender)
    participant G as Gateway
    participant M as messaging_service
    participant N as NATS
    participant B as User B (recipient)

    Note over A: Generate ECDH P-256 key pair, register public key
    A->>G: RegisterPublicKey(publicKeyJWK)
    G->>M: Store public key
    Note over A: Derive shared secret: ECDH(privateA, publicB) → HKDF(salt=conv_id) → AES-256-GCM key
    Note over A: Encrypt message with AES-GCM (random 12-byte IV each message)
    A->>G: SendMessage(conversationId, ciphertext, iv)
    G->>M: Store encrypted message
    M-->>N: Publish message.sent
    N-->>G: Deliver to gateway
    G-->>B: WebSocket: new encrypted message
    Note over B: Decrypt: AES-GCM decrypt(ciphertext, iv, derived key)
    B->>B: Display plaintext
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant U as user_service

    C->>G: SignIn / Register mutation
    G->>U: gRPC authenticate
    U-->>G: JWT (15min) + Refresh Token (7 days)
    G-->>C: AuthPayload { token, refreshToken }
    Note over C: Token stored in localStorage
    C->>G: Authenticated request (Authorization: Bearer JWT)
    G->>G: Verify JWT signature + expiry
    G->>U: Forward token via gRPC metadata
    alt Token expired
        C->>G: refreshToken mutation
        G->>U: Validate refresh token hash
        U-->>G: New JWT + New Refresh Token
        G-->>C: AuthPayload { token, refreshToken }
    end
```

### Deployment Topology

```mermaid
graph LR
    subgraph Docker[Single Host / Kubernetes]
        DB[(PostgreSQL)]
        MO[(MongoDB)]
        RD[(Redis)]
        NS[NATS]
        S1[user_service]
        S2[post_service]
        S3[16 services total]
        GTW[gateway_service]
        OBS[Prometheus + Grafana + Loki + Jaeger]
    end

    CDN[Cloud CDN]
    S3S[AWS S3]
    WWW[Browser]

    WWW --> CDN
    CDN --> GTW
    GTW --> S1
    GTW --> S2
    GTW --> S3
    S1 --> DB
    S2 --> MO
    S3 --> DB
    MediaService --> S3S
    OBS -.->|Scrape| S1
    OBS -.->|Scrape| GTW
    OBS -.->|Scrape| S3
```

### Key Design Decisions

- **Gateway as sole entry point** — all clients connect to port 8080. No service is directly exposed. The gateway handles auth, rate limiting, and WebSocket multiplexing.
- **gRPC for inter-service** — typed contracts, streaming, performant binary protocol. All 16 services use protobuf definitions.
- **NATS for async** — lightweight, fast, at-least-once delivery. Services publish events that other services subscribe to.
- **Dual database** — PostgreSQL for relational data (users, communities, events, jobs) with strict schemas. MongoDB for document data (posts, messages, notifications) with flexible schemas.
- **E2EE by design** — the server never sees plaintext. All crypto happens client-side via the Web Crypto API.
- **Hand-written gRPC stubs** — protoc-generated code is not re-run; all service stubs are hand-written following a consistent pattern.

</details>

---

## Features

<details>
<summary>Expand features — 17 categories, 70+ capabilities</summary>

### 1. Authentication & Accounts
| Feature | Details |
|---|---|
| Email/password registration | Secure hashing, validation, session creation |
| OAuth login | GitHub, GitLab, Bitbucket |
| JWT + Refresh Token rotation | 15-minute access tokens, 7-day opaque refresh tokens |
| Session management | View and revoke active sessions |
| Profile customization | Username, display name, bio, avatar, banner, location, website, visibility toggle |

### 2. Content & Posts
| Feature | Details |
|---|---|
| Rich-text editor | Tiptap-based — headings, bold/italic, links, images, code blocks, task lists |
| Code block execution | Run JS/TS (sandboxed), Python/Go/Rust/etc. (proxied), HTML/CSS (iframe) — inline output |
| Post types | Standard posts, questions (Q&A), project showcases |
| Tags | Free-form tagging, trending tags aggregation |
| Bookmarking | Save posts for later |
| Post editing history | Full version history — who changed what and when |
| Reactions | Emoji reactions (multiple types per post), toggle on/off |
| Replies | Nested comments, threaded discussions |
| Media attachments | Image upload to S3, video support |

### 3. Q&A System
| Feature | Details |
|---|---|
| Question posts | Flag a post as a question |
| Accepted answers | Poster marks a reply as the accepted answer |
| Trending algorithm | Recency-weighted score `(likes + replies×2) / (1 + hoursAgo/24)` |
| Tag-based discovery | Browse questions by tag |

### 4. Communities
| Feature | Details |
|---|---|
| User-created groups | Name, description, category, public/private |
| Membership system | Join, leave, member count tracking |
| Community posts | Posts scoped to a community |
| Member management | Owner controls, member listing |

### 5. Events
| Feature | Details |
|---|---|
| Event creation | Title, description, type, date/time, location, capacity, cover image |
| Registration flow | Register, cancel, capacity tracking |
| Event listing | Browse upcoming events with filters |

### 6. Jobs Board
| Feature | Details |
|---|---|
| Job posting | Title, company, description, location (remote/hybrid/onsite), salary range |
| Application system | Submit cover letter + resume URL |
| Job filtering | Type, location, salary range |

### 7. E2EE Messaging
| Feature | Details |
|---|---|
| 1:1 encrypted conversations | ECDH P-256 + AES-256-GCM |
| Key management | Auto key generation, public key registration, stale-key retry |
| File sharing | Encrypted file attachments |
| Emoji reactions | React to messages with any emoji |
| Typing indicators | Real-time visibility |
| Search within conversations | Full-text search across message history |
| Code snippet modal | Dedicated composer with language selection |
| Unread badges | Per-conversation gradient-styled badges |
| Decrypted message cache | LocalStorage cache — no re-decrypt on conversation switch |

### 8. Reputation & Gamification
| Feature | Details |
|---|---|
| XP system | Earn XP through contributions |
| Levels | Progressive leveling with titles |
| Badges | Achievement badges |
| Leaderboard | Global ranking by XP |

### 9. GitHub Integration
| Feature | Details |
|---|---|
| OAuth sync | Link GitHub account, auto-sync repositories |
| Project showcase | Display repos with stars, description, language |
| Activity feed | Recent GitHub events on profile |
| Manual sync | Trigger refresh button |

### 10. Real-time Notifications
| Feature | Details |
|---|---|
| WebSocket push | Persistent connection, per-user fan-out |
| Event types | Like, reply, follow, mention, community invite, job alert, event reminder |
| Notification preferences | Per-type opt-in/out, email digest, daily cap |
| Unread count badge | Global counter in navigation |
| Mark as read | Single or bulk |

### 11. Feeds & Discovery
| Feature | Details |
|---|---|
| Personalized feed | Content from followed users and communities |
| Trending feed | Algorithmically ranked popular content |
| Explore page | Browse all content |
| Full-text search | Across posts and users |

### 12. Social Features
| Feature | Details |
|---|---|
| Follow/unfollow | Populate your feed |
| User blocking | Prevent interaction and hide content |
| User muting | Mute silently |
| Followers & Following | Dedicated pages with pagination |

### 13. Moderation & Admin
| Feature | Details |
|---|---|
| Hidden admin portal | Configurable secret path + middleware rewrite |
| User management | List, ban/unban, change roles, delete users |
| Community management | List, delete with admin bypass |
| Report system | Users report posts; admins review and moderate |
| Rate limiting | Per-IP/user sliding window, 200 queries/min, 100 mutations/min |

### 14. PWA & Offline
| Feature | Details |
|---|---|
| Service worker | Cache static assets, offline access |
| Web manifest | Installable standalone app |
| Offline page | Graceful offline indicator |

### 15. Security
| Feature | Details |
|---|---|
| JWT authentication | Signed tokens, short expiry |
| Refresh token rotation | Old tokens invalidated on refresh |
| Session revocation | Revoke all sessions |
| Rate limiting | Configurable per-IP and per-user |
| gRPC auth forwarding | JWT forwarded to all services |
| E2EE | Zero-knowledge messaging |

### 16. Observability
| Feature | Details |
|---|---|
| Metrics | Prometheus scraping all services |
| Distributed tracing | Jaeger — trace across microservices |
| Log aggregation | Loki + Promtail |
| Dashboards | Grafana with pre-configured datasources |
| Health checks | HTTP health endpoint per service |

### 17. Mobile Experience
| Feature | Details |
|---|---|
| Responsive layout | Desktop: Top Nav + Content (75%) + Right Panel (25%). Mobile: Bottom Nav + Header + Content + Drawers |
| Touch-optimized | FAB buttons, bottom sheets, gesture-friendly |
| PWA installable | Full app experience without app store |

</details>

---

## Tech Stack

<details>
<summary>Expand tech stack — frontend, backend, databases, infra, observability, crypto</summary>

### Frontend

| Technology | Purpose | Why |
|---|---|---|
| **Next.js 16** (App Router) | Framework | Server components, file-based routing, API routes, middleware, PWA support |
| **TypeScript** | Language | Type safety across the entire frontend |
| **Tailwind CSS v4** | Styling | Utility-first, dark-first theme, CSS-first configuration |
| **shadcn/ui** | Components | Radix UI-based, fully customizable, no dependency lock-in |
| **Apollo Client v4** | GraphQL client | Declarative queries/mutations, normalized cache, reactive variables |
| **Zustand** | State management | Lightweight, TypeScript-first, no boilerplate |
| **React Hook Form + Zod** | Forms | Schema-based validation |
| **Tiptap** | Rich-text editor | ProseMirror-based, extensible, headless |
| **Framer Motion** | Animations | Declarative animations, gestures |
| **Recharts** | Charts | Composable charting for admin dashboards |
| **Lucide React** | Icons | Consistent, tree-shakeable |
| **TanStack Virtual** | Virtualization | Efficient large-list rendering |
| **Sentry** | Error tracking | Real-time error monitoring |

### Gateway

| Technology | Purpose | Why |
|---|---|---|
| **Go** | Language | Performance, concurrency, single binary |
| **gqlgen** | GraphQL server | Schema-first code generation, strong typing |
| **gorilla/websocket** | WebSocket | Mature, ping/pong keepalive |

### Backend (Microservices)

| Technology | Purpose | Why |
|---|---|---|
| **Go** | Language | Fast compilation, goroutines, ~15MB container images |
| **gRPC** | Inter-service | Strongly typed protobuf contracts, streaming, performant |
| **Protocol Buffers** | Serialization | Compact wire format, language-agnostic |
| **GORM** | PostgreSQL ORM | Hooks, auto-migrate, transactions |
| **mongo-go-driver** | MongoDB driver | Official, aggregation pipeline support |

### Databases

| Database | Usage | Why |
|---|---|---|
| **PostgreSQL 16** | Users, communities, media, follows, events, jobs, reputation, sessions, OAuth | ACID, relational integrity, JSONB |
| **MongoDB 7** | Posts, reactions, replies, messages, notifications, moderation, search | Document model, aggregation pipeline |
| **Redis 7** | Feed cache | In-memory, sub-millisecond reads |

### Infrastructure

| Technology | Purpose | Why |
|---|---|---|
| **NATS** | Event bus | ~20MB, high throughput, at-least-once delivery |
| **AWS S3** | Media storage | Scalable, durable, PublicRead |
| **Docker Compose** | Local dev | Single `docker compose up` boots all 20 containers |
| **Kubernetes** | Production | Scalable, self-healing, rolling updates |

### Observability

| Technology | Purpose |
|---|---|
| **Prometheus** | Metrics collection and alerting |
| **Jaeger** | Distributed tracing |
| **Grafana** | Metrics and log visualization |
| **Loki + Promtail** | Log aggregation |

### Cryptography

| Technology | Purpose |
|---|---|
| **ECDH P-256** (Web Crypto API) | Key exchange for E2EE |
| **AES-256-GCM** | Message encryption |
| **HKDF-SHA256** | Key derivation (conversation ID as salt) |

</details>

---

## API

<details>
<summary>Expand API docs — 40+ queries, 35+ mutations, 30+ types</summary>

The gateway exposes a single GraphQL endpoint at `POST /graphql`. All operations are authenticated (JWT in `Authorization` header) unless noted.

### Queries

| Query | Returns | Auth |
|---|---|---|
| `me` | Current user | Required |
| `userByUsername(username)` | Public profile + reputation | Optional |
| `userById(id)` | Public profile | Optional |
| `followers(userId, cursor, limit)` | Paginated followers | Optional |
| `following(userId, cursor, limit)` | Paginated following | Optional |
| `showcaseProjects(userId)` | GitHub showcase projects | Optional |
| `githubActivity(username)` | Recent GitHub events | Optional |
| `post(id)` | Single post with author, reactions, tags | Optional |
| `posts(cursor, limit)` | Paginated posts | Optional |
| `replies(postId, cursor, limit)` | Paginated replies | Optional |
| `postsByTag(tag, cursor, limit)` | Posts by tag | Optional |
| `trendingTags` | Top tags | No |
| `editHistory(postId)` | Post edit history | Required |
| `searchPosts(query, cursor, limit)` | Full-text search | Optional |
| `feed(cursor, limit)` | Personalized feed | Required |
| `trending(cursor, limit)` | Trending posts | Optional |
| `communities(cursor, limit)` | Community list | Optional |
| `community(slug)` | Community detail | Optional |
| `communityPosts(slug, cursor, limit)` | Community posts | Optional |
| `communityMembers(slug, cursor, limit)` | Community members | Optional |
| `events(cursor, limit)` | Events list | Optional |
| `event(id)` | Event detail | Optional |
| `jobs(cursor, limit)` | Job listings | Optional |
| `job(id)` | Job detail | Optional |
| `myConversations` | All conversations | Required |
| `conversation(id)` | Conversation with participants | Required |
| `messages(conversationId, cursor, limit)` | Encrypted messages | Required |
| `publicKey(userId)` | ECDH public key | Required |
| `notifications(cursor, limit)` | Notification list | Required |
| `unreadNotificationCount` | Unread count | Required |
| `userReputation(userId)` | XP, level, badges | Optional |
| `leaderboard(cursor, limit)` | Global leaderboard | Optional |
| `myBookmarks` | Bookmarked posts | Required |
| `isBookmarked(postId)` | Bookmark status | Required |
| `adminStats` | Users, posts, pending reports | Admin |
| `adminListUsers(cursor, limit)` | User list with roles | Admin |
| `reports(status, cursor, limit)` | Moderation reports | Admin |
| `file(fileId)` | File metadata | Required |

### Mutations

| Category | Mutations |
|---|---|
| **Auth** | `signIn`, `register`, `refreshToken`, `revokeSessions` |
| **Profile** | `updateUser`, `uploadFile`, `addShowcaseProject`, `removeShowcaseProject`, `reorderShowcaseProjects`, `triggerGithubSync` |
| **Content** | `createPost`, `updatePost`, `deletePost`, `addReaction`, `removeReaction`, `addReply`, `deleteReply`, `markAcceptedReply`, `addBookmark`, `removeBookmark` |
| **Social** | `followUser`, `unfollowUser`, `blockUser`, `unblockUser` |
| **Communities** | `createCommunity`, `joinCommunity`, `leaveCommunity`, `deleteCommunity` |
| **Events** | `createEvent`, `updateEvent`, `registerForEvent`, `cancelRegistration` |
| **Jobs** | `createJob`, `updateJob`, `applyForJob` |
| **Messaging** | `createConversation`, `sendMessage`, `registerPublicKey`, `toggleMessageReaction` |
| **Notifications** | `markNotificationRead`, `markAllNotificationsRead` |
| **Moderation** | `createReport`, `moderatePost` |
| **Admin** | `adminToggleUserActive`, `adminUpdateUserRole`, `adminDeleteUser` |

### Core Types

| Type | Key fields |
|---|---|
| **User** | id, username, email, bio, avatar/banner, counts (followers, following, posts), role |
| **Post** | id, title, text, images, reactions, tags, is_question, accepted_reply_id |
| **Community** | id, name, slug, description, category, member/post counts, privacy |
| **Conversation** | id, type, participants (with username + avatar), last message |
| **Message** | id, conversation_id, sender_id, encrypted_text, iv, reactions |
| **Event** | id, title, description, type, dates, location, capacity, status |
| **Job** | id, title, company, description, location, type, salary range |
| **Notification** | id, type, actor (User), reference_id, message, read status |
| **Reply** | id, post_id, parent_id, user_id, text, timestamp |
| **UserReputation** | total_xp, level, level_title, badges |
| **LeaderboardEntry** | user_id, total_xp, level, rank |
| **ShowcaseProject** | repo_url, name, description, language, stars_count |
| **TagCount** | tag name, count |
| **AdminStats** | total_users, active_users, total_posts, total_reports_pending |
| **Report** | id, post_id, reporter_id, reason, description, status |
| **AuthPayload** | token (JWT), refresh_token |
| **PageInfo** | hasNextPage, hasPreviousPage, startCursor, endCursor |

</details>

---

## Setup

<details>
<summary>Expand setup guide — prerequisites, configuration, docker compose, troubleshooting</summary>

> Access to the source code is restricted. This guide is for authorized contributors.

### Prerequisites

| Tool | Version |
|---|---|
| Go | 1.22+ |
| Node.js | 20+ |
| Docker | 24+ |
| Docker Compose | 2.24+ |
| Make | any |

### Quick Start

```bash
# Clone (private repo access required)
git clone <private-repo-url>
cd DevSocialCommunityApp

# Configure environment
# Create .env in project root with AWS credentials for media uploads
# Create client/.env.local with API URL and admin secret path

# Start all backend services (20 containers)
docker compose up -d

# Start frontend
cd client
npm install
npm run dev
```

Frontend: `http://localhost:3000` · Gateway: `http://localhost:8080`

### Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `AWS_REGION`, `AWS_S3_BUCKET`, `AWS_ACCESS_KEY`, `AWS_SECRET_KEY` | Yes | Media uploads |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | No | GitHub OAuth |
| `GITLAB_CLIENT_ID`, `GITLAB_CLIENT_SECRET` | No | GitLab OAuth |
| `BITBUCKET_CLIENT_ID`, `BITBUCKET_CLIENT_SECRET` | No | Bitbucket OAuth |
| `GITHUB_TOKEN` | No | GitHub sync service |

### Service Ports

| Container | Port | Purpose |
|---|---|---|
| gateway_service | 8080 | GraphQL + WebSocket |
| user_service | 60001 | Users, auth, OAuth |
| post_service | 60002 | Posts, Q&A, tags |
| media_service | 60003 | S3 upload |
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
| postgres | 5432 | Relational DB |
| mongodb | 27017 | Document DB |
| redis | 6379 | Feed cache |
| nats | 4222 | Event bus |
| prometheus | 9090 | Metrics |
| grafana | 3000 | Dashboards |
| jaeger | 16686 | Tracing |
| loki | 3100 | Logs |

### Common Commands

```bash
# View logs
docker compose logs -f gateway_service

# Rebuild a service
docker compose build user_service
docker compose up -d user_service

# Run frontend tests
cd client && npm test

# Stop everything
docker compose down

# Fresh start (remove volumes)
docker compose down -v
```

### Troubleshooting

| Symptom | Fix |
|---|---|
| Gateway health failing | Restart gateway_service after other services are healthy |
| ECONNREFUSED from frontend | Ensure gateway is healthy (`docker compose ps`) |
| Upload fails | Verify AWS credentials in `.env` |
| OAuth fails | Add OAuth client IDs to `.env`, restart user_service |
| Messaging fails | Register ECDH public key via UI (automatic on first message) |
| Slow Docker builds on Windows | Move repo into WSL2 filesystem |

</details>

---

> **AMI** — built with Go, gRPC, Next.js, and a lot of caffeine.
