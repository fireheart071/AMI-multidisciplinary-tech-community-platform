# DevSocial

**A multidisciplinary technology community platform** — blogs, Q&A, real-time chat, events, jobs, project showcases, reputation, and more.

This is the public documentation repository for the DevSocial platform. No source code is included — only architecture, features, and design documentation.

---

## Docs

| Document | What it covers |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | System architecture, service topology, data flow, Mermaid diagrams |
| [FEATURES.md](FEATURES.md) | Comprehensive feature breakdown across all domains |
| [TECH-STACK.md](TECH-STACK.md) | Technology choices and rationale |
| [API.md](API.md) | GraphQL schema overview — types, queries, mutations |
| [SETUP.md](SETUP.md) | Local development setup guide |

---

## Quick Glance

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, TypeScript, Tailwind CSS v4, shadcn/ui, Apollo Client v4, Zustand |
| Gateway | GraphQL (gqlgen) — single entry point, JWT auth, rate limiting, WebSocket push |
| Backend | 16 Go microservices communicating via gRPC |
| Databases | PostgreSQL (relational) + MongoDB (documents) |
| Event Bus | NATS — async, at-least-once delivery |
| Media | AWS S3 with server-side upload |
| Observability | Prometheus, Jaeger, Grafana, Loki, Promtail |
| Messaging | End-to-end encrypted (ECDH P-256 + AES-256-GCM + HKDF-SHA256) |
| Real-time | WebSocket (gorilla/websocket) — notifications, message delivery, typing indicators |
| Containers | Docker Compose (16 services + 4 infra), Kubernetes manifests |
