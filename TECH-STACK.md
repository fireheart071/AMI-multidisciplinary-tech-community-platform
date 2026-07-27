# Technology Stack

## Frontend

| Technology | Purpose | Why |
|---|---|---|
| **Next.js 16** (App Router) | Framework | React server components, file-based routing, API routes, middleware, PWA support |
| **TypeScript** | Language | Type safety across the entire frontend codebase |
| **Tailwind CSS v4** | Styling | Utility-first, dark-first theme, rapid iteration, CSS-first configuration |
| **shadcn/ui** | Component library | Copy-paste components built on Radix UI — fully customizable, no dependency lock-in |
| **Apollo Client v4** | GraphQL client | Declarative queries/mutations, normalized cache, reactive variables |
| **Zustand** | State management | Lightweight, TypeScript-first, no boilerplate, persists store easily |
| **React Hook Form + Zod** | Forms | Performant forms with schema-based validation |
| **Tiptap** | Rich-text editor | ProseMirror-based, extensible, headless, code block highlighting with lowlight |
| **Framer Motion** | Animations | Declarative animations, page transitions, gesture support |
| **Recharts** | Charts | Composable charting for analytics and admin dashboards |
| **Lucide React** | Icons | Consistent icon set, tree-shakeable |
| **TanStack Virtual** | Virtualization | Efficient rendering of large message lists |
| **Sentry** | Error tracking | Real-time error monitoring across frontend and backend |

## Gateway

| Technology | Purpose | Why |
|---|---|---|
| **Go** | Language | Performance, concurrency, single binary deployment |
| **gqlgen** | GraphQL server | Schema-first code generation, strong typing, idiomatic Go |
| **gorilla/websocket** | WebSocket | Mature, well-tested WebSocket library with ping/pong keepalive |

## Backend (Microservices)

| Technology | Purpose | Why |
|---|---|---|
| **Go** | Language | Fast compilation, excellent concurrency (goroutines), small container images (~15MB) |
| **gRPC** | Inter-service communication | Strongly typed contracts (protobuf), bi-directional streaming, performant binary protocol |
| **Protocol Buffers** | Serialization | Compact wire format, language-agnostic schema |
| **GORM** | PostgreSQL ORM | Full-featured ORM with hooks, auto-migrate, and transaction support |
| **mongo-go-driver** | MongoDB driver | Official driver with aggregation pipeline support |

## Databases

| Database | Usage | Justification |
|---|---|---|
| **PostgreSQL 16** | Users, communities, media, follows, events, jobs, reputation, sessions, OAuth accounts | ACID compliance, relational integrity, JSONB for flexible fields |
| **MongoDB 7** | Posts, reactions, replies, messages, notifications, moderation reports, search | Document model fits varied post structures, efficient aggregation pipeline for feed/trending |
| **Redis 7** | Feed cache | In-memory, sub-millisecond reads for personalized feed assembly |

## Infrastructure

| Technology | Purpose | Why |
|---|---|---|
| **NATS** | Event bus | Lightweight (~20MB), high throughput, at-least-once delivery, simple pub/sub |
| **AWS S3** | Media storage | Scalable, durable, PublicRead with server-side upload |
| **Docker Compose** | Local development | Single `docker compose up` boots all 20 containers with health checks |
| **Kubernetes** | Production deployment | Scalable, self-healing, rolling updates — manifests in `/k8s` |

## Observability

| Technology | Purpose |
|---|---|
| **Prometheus** | Metrics collection and alerting |
| **Jaeger** | Distributed tracing across microservices |
| **Grafana** | Metrics and log visualization dashboards |
| **Loki + Promtail** | Log aggregation and querying |

## Cryptography

| Technology | Purpose |
|---|---|
| **ECDH P-256** (Web Crypto API) | Key exchange for E2EE messaging |
| **AES-256-GCM** | Symmetric message encryption |
| **HKDF-SHA256** | Key derivation with conversation ID as salt |
| **Web Crypto API** | Client-side crypto in the browser — server never sees keys |

## Development

| Tool | Purpose |
|---|---|
| **Docker** | Container runtime for all services |
| **Docker Compose** | Orchestration for local development |
| **Makefile** | Common commands (build, test, proto, deploy) |
| **gRPCurl** | Debugging gRPC endpoints |
| **Node.js 20+** | Frontend development and build |
| **Go 1.22+** | Backend development |
