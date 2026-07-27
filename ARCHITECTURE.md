# Architecture

## System Topology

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

## Request Flow

```mermaid
sequenceDiagram
    participant C as Browser
    participant G as Gateway (:8080)
    participant S as Microservice
    participant DB as Database

    C->>G: HTTP POST /graphql<br/>(JWT in Authorization header)
    G->>G: Validate JWT<br/>Rate limit check
    G->>S: gRPC call<br/>(JWT forwarded as metadata)
    S->>S: Validate token via user_service
    S->>DB: Query / Write
    DB-->>S: Result
    S-->>G: gRPC response
    G-->>C: GraphQL JSON response
```

## Event Bus Flow

```mermaid
sequenceDiagram
    participant S1 as Service A
    participant N as NATS
    participant S2 as Service B
    participant WS as Gateway WebSocket

    S1->>N: Publish event<br/>(e.g. post.created)
    N-->>S2: Deliver to subscriber
    S2->>S2: Process event
    N-->>WS: Deliver to gateway subscriber
    WS->>WS: Fan-out to connected clients
```

## E2EE Messaging Flow

```mermaid
sequenceDiagram
    participant A as User A (sender)
    participant G as Gateway
    participant M as messaging_service
    participant N as NATS
    participant B as User B (recipient)

    Note over A: Generate ECDH P-256 key pair<br/>Register public key via mutation
    A->>G: RegisterPublicKey(publicKeyJWK)
    G->>M: Store public key

    Note over A: Derive shared secret:<br/>ECDH(privateA, publicB)<br/>→ HKDF(salt=conv_id)<br/>→ AES-256-GCM key
    Note over A: Encrypt message with AES-GCM<br/>(random 12-byte IV each message)

    A->>G: SendMessage(conversationId, ciphertext, iv)
    G->>M: Store encrypted message
    M-->>N: Publish message.sent
    N-->>G: Deliver to gateway
    G-->>B: WebSocket: new encrypted message

    Note over B: Decrypt: AES-GCM decrypt(ciphertext, iv, derived key)
    B->>B: Display plaintext
```

## Authentication Flow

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

    C->>G: Authenticated request<br/>(Authorization: Bearer <JWT>)
    G->>G: Verify JWT signature + expiry
    G->>U: Forward token via gRPC metadata

    alt Token expired
        C->>G: refreshToken mutation
        G->>U: Validate refresh token hash
        U-->>G: New JWT + New Refresh Token
        G-->>C: AuthPayload { token, refreshToken }
    end
```

## Deployment Topology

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

## Key Design Decisions

- **Gateway as sole entry point** — all clients connect to port 8080. No service is directly exposed. The gateway handles auth, rate limiting, and WebSocket multiplexing.
- **gRPC for inter-service** — typed contracts, streaming, performant binary protocol. All 16 services use protobuf definitions.
- **NATS for async** — lightweight, fast, at-least-once delivery. Services publish events that other services subscribe to (e.g., post creation triggers feed update and notification).
- **Dual database** — PostgreSQL for relational data (users, communities, events, jobs) with strict schemas and joins. MongoDB for document data (posts, messages, notifications) with flexible schemas.
- **E2EE by design** — the server never sees plaintext. All crypto happens client-side via the Web Crypto API. The server stores only encrypted blobs and public keys.
- **Hand-written gRPC stubs** — protoc-generated code is not re-run; all service stubs are hand-written following a consistent pattern to avoid binary descriptor issues.
