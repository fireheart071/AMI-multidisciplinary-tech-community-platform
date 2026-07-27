# Features

DevSocial is a **multidisciplinary technology community platform** covering content creation, social interaction, professional networking, real-time communication, reputation systems, and administration — all under one architecture.

---

## 1. Authentication & Accounts

| Feature | Details |
|---|---|
| Email/password registration | Secure hashing, validation, session creation |
| OAuth login | GitHub, GitLab, Bitbucket — scoped permissions |
| JWT + Refresh Token rotation | 15-minute access tokens, 7-day opaque refresh tokens, hashed storage |
| Session management | View and revoke active sessions per user |
| Profile customization | Username, display name, bio, avatar, banner, location, website, visibility toggle |

---

## 2. Content & Posts

| Feature | Details |
|---|---|
| Rich-text editor | Tiptap-based — headings, bold/italic, links, images, code blocks, task lists |
| Code block execution | Run JavaScript/TypeScript (sandboxed vm), Python/Go/Rust/etc. (proxied), HTML/CSS (iframe preview) — results shown inline |
| Post types | Standard posts, questions (Q&A), project showcases |
| Tags | Free-form tagging, trending tags aggregation |
| Bookmarking | Save posts for later, personal bookmarks list |
| Post editing history | Full version history tracked — who changed what and when |
| Reactions | Emoji reactions (multiple types per post), toggle on/off |
| Replies | Nested comments on posts, threaded discussions |
| Media attachments | Image upload to S3, video support, file management |

---

## 3. Q&A System

| Feature | Details |
|---|---|
| Question posts | Flag a post as a question |
| Accepted answers | Original poster can mark a reply as the accepted answer |
| Trending algorithm | Recency-weighted score: `(likes + replies×2) / (1 + hoursAgo/24)` |
| Tag-based discovery | Browse questions by tag, trending tag cloud |

---

## 4. Communities

| Feature | Details |
|---|---|
| User-created groups | Name, description, category, public/private visibility |
| Membership system | Join, leave, member count tracking |
| Community posts | Posts scoped to a community, listed separately |
| Member management | Owner controls, member listing |
| Events & Jobs | Communities can host events and post jobs |

---

## 5. Events

| Feature | Details |
|---|---|
| Event creation | Title, description, type, date/time, location, capacity, cover image |
| Registration flow | Register, cancel registration, capacity tracking |
| Event listing | Browse upcoming events with filters |

---

## 6. Jobs Board

| Feature | Details |
|---|---|
| Job posting | Title, company, description, location (remote/hybrid/onsite), salary range, currency |
| Application system | Submit cover letter + resume URL, track application status |
| Job filtering | Type, location, salary range |

---

## 7. E2EE Messaging

| Feature | Details |
|---|---|
| 1:1 encrypted conversations | ECDH P-256 key exchange, AES-256-GCM encryption |
| Key management | Automatic key generation on first use, public key registration, stale-key retry |
| File sharing | Encrypted file attachments within conversations |
| Emoji reactions | React to individual messages with any emoji |
| Typing indicators | Real-time visibility of when the other user is typing |
| Search within conversations | Full-text search across message history |
| Code snippet modal | Dedicated composer for code snippets with language selection |
| Unread badges | Per-conversation unread count, gradient-styled badges |
| Decrypted message cache | LocalStorage cache for decrypted texts — avoids re-decrypting on conversation switch |

---

## 8. Reputation & Gamification

| Feature | Details |
|---|---|
| XP system | Earn XP through posts, replies, accepted answers, and other contributions |
| Levels | Progressive leveling with titles |
| Badges | Achievements for milestones and contributions |
| Leaderboard | Ranked by XP, global visibility |

---

## 9. GitHub Integration

| Feature | Details |
|---|---|
| OAuth sync | Link GitHub account, auto-sync repositories |
| Project showcase | Display selected repositories with stars count, description, language |
| Activity feed | Recent GitHub events displayed on profile (pushes, PRs, issues) |
| Triggered sync | Manual sync button to refresh GitHub data |

---

## 10. Real-time Notifications

| Feature | Details |
|---|---|
| WebSocket push | Persistent connection via gorilla/websocket, per-user fan-out |
| Event types | Like, reply, follow, mention, community invite, job alert, event reminder, message |
| Notification preferences | Per-type opt-in/out, email digest control, daily email cap |
| Unread count badge | Global unread counter in navigation |
| Mark as read | Single or bulk mark-read |

---

## 11. Feeds & Discovery

| Feature | Details |
|---|---|
| Personalized feed | Content from followed users and communities |
| Trending feed | Algorithmically ranked popular content |
| Explore page | Browse all content, search users and posts |
| Full-text search | Search across posts and users |

---

## 12. Social Features

| Feature | Details |
|---|---|
| Follow/unfollow | Follow users to populate your feed |
| User blocking | Block users — prevents interaction and hides content |
| User muting | Mute users without them knowing |
| Followers & Following lists | Dedicated pages with pagination |

---

## 13. Moderation & Admin

| Feature | Details |
|---|---|
| Hidden admin portal | Accessible via configurable secret path + middleware rewrite |
| User management | List users, ban/unban, change roles, delete users |
| Community management | List communities, delete with admin bypass |
| Report system | Users can report posts; admins review, moderate, add notes |
| Rate limiting | Per-IP/user sliding window, separate query/mutation limits (200/100 per minute) |

---

## 14. PWA & Offline

| Feature | Details |
|---|---|
| Service worker | Caches static assets, enables offline access |
| Web manifest | Installable as a standalone app |
| Offline page | Graceful offline indicator |

---

## 15. Security

| Feature | Details |
|---|---|
| JWT authentication | Signed tokens with short expiry |
| Refresh token rotation | Old refresh tokens invalidated on each refresh |
| Session revocation | Revoke all sessions for a user |
| Rate limiting | Configurable per-IP and per-user limits |
| gRPC auth forwarding | JWT forwarded as gRPC metadata to all services |
| E2EE | Zero-knowledge messaging — server never sees plaintext |

---

## 16. Observability

| Feature | Details |
|---|---|
| Metrics | Prometheus scraping all services |
| Distributed tracing | Jaeger — trace requests across microservices |
| Log aggregation | Loki + Promtail — centralized log collection |
| Dashboards | Grafana — pre-configured datasources and dashboards |
| Health checks | HTTP health endpoint per service with Docker healthcheck integration |

---

## 17. Mobile Experience

| Feature | Details |
|---|---|
| Responsive layout | Desktop: Top Nav + Main Content (75%) + Right Panel (25%). Mobile: Bottom Nav + Header + Main Content + Slide-up Drawers |
| Touch-optimized | FAB buttons, bottom sheets, gesture-friendly interactions |
| PWA installable | Full mobile app experience without app store |
