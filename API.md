# GraphQL API Overview

The gateway exposes a single GraphQL endpoint at `POST /graphql`. All mutations and queries are authenticated (JWT in `Authorization` header) unless noted.

## Queries

### User & Profile

| Query | Returns | Auth |
|---|---|---|
| `me` | Current authenticated user | Required |
| `userByUsername(username)` | Public user profile + reputation | Optional |
| `userById(id)` | Public user profile | Optional |
| `followers(userId, cursor, limit)` | Paginated follower list | Optional |
| `following(userId, cursor, limit)` | Paginated following list | Optional |
| `showcaseProjects(userId)` | GitHub showcase projects | Optional |
| `githubActivity(username)` | Recent GitHub events | Optional |

### Content

| Query | Returns | Auth |
|---|---|---|
| `post(id)` | Single post with author, reactions, tags | Optional |
| `posts(cursor, limit)` | Paginated posts | Optional |
| `replies(postId, cursor, limit)` | Paginated replies | Optional |
| `postsByTag(tag, cursor, limit)` | Posts filtered by tag | Optional |
| `trendingTags` | Top tags by post count | No |
| `editHistory(postId)` | Post edit history | Required |
| `searchPosts(query, cursor, limit)` | Full-text post search | Optional |

### Feeds

| Query | Returns | Auth |
|---|---|---|
| `feed(cursor, limit)` | Personalized feed (followed users + communities) | Required |
| `trending(cursor, limit)` | Trending posts (recency-weighted score) | Optional |

### Communities

| Query | Returns | Auth |
|---|---|---|
| `communities(cursor, limit)` | Paginated community list | Optional |
| `community(slug)` | Single community detail | Optional |
| `communityPosts(slug, cursor, limit)` | Posts within a community | Optional |
| `communityMembers(slug, cursor, limit)` | Community members | Optional |

### Events & Jobs

| Query | Returns | Auth |
|---|---|---|
| `events(cursor, limit)` | Paginated events | Optional |
| `event(id)` | Single event detail | Optional |
| `jobs(cursor, limit)` | Paginated job listings | Optional |
| `job(id)` | Single job detail | Optional |

### Messaging

| Query | Returns | Auth |
|---|---|---|
| `myConversations` | All conversations for current user | Required |
| `conversation(id)` | Single conversation with participants | Required |
| `messages(conversationId, cursor, limit)` | Paginated encrypted messages | Required |
| `publicKey(userId)` | User's ECDH public key | Required |

### Notifications

| Query | Returns | Auth |
|---|---|---|
| `notifications(cursor, limit)` | Paginated notifications | Required |
| `unreadNotificationCount` | Unread count badge | Required |

### Reputation

| Query | Returns | Auth |
|---|---|---|
| `userReputation(userId)` | XP, level, badges for a user | Optional |
| `leaderboard(cursor, limit)` | Ranked leaderboard | Optional |

### Bookmarks

| Query | Returns | Auth |
|---|---|---|
| `myBookmarks` | Bookmarked posts | Required |
| `isBookmarked(postId)` | Bookmark status check | Required |

### Admin

| Query | Returns | Auth |
|---|---|---|
| `adminStats` | Total users, posts, pending reports | Admin |
| `adminListUsers(cursor, limit)` | Paginated user list with roles | Admin |
| `reports(status, cursor, limit)` | Content moderation reports | Admin |

### File

| Query | Returns | Auth |
|---|---|---|
| `file(fileId)` | File metadata | Required |

## Mutations

### Auth

| Mutation | Description |
|---|---|
| `signIn(email, password)` | Authenticate, returns JWT + refresh token |
| `register(email, username, password)` | Create account |
| `refreshToken(token)` | Rotate refresh token, returns new JWT pair |
| `revokeSessions` | Revoke all active sessions |

### Profile

| Mutation | Description |
|---|---|
| `updateUser(input)` | Update profile fields |
| `uploadFile(input)` | Upload image/file to S3 |
| `addShowcaseProject(input)` | Add GitHub project to showcase |
| `removeShowcaseProject(id)` | Remove showcase project |
| `reorderShowcaseProjects(ids)` | Reorder showcase projects |
| `triggerGithubSync` | Trigger manual GitHub sync |

### Content

| Mutation | Description |
|---|---|
| `createPost(input)` | Create a post (or question) |
| `updatePost(input)` | Update post content |
| `deletePost(id)` | Delete own post |
| `addReaction(input)` | React to a post |
| `removeReaction(input)` | Remove reaction |
| `addReply(input)` | Reply to a post |
| `deleteReply(id)` | Delete own reply |
| `markAcceptedReply(postId, replyId)` | Mark reply as accepted answer |
| `addBookmark(postId)` | Bookmark a post |
| `removeBookmark(postId)` | Remove bookmark |

### Social

| Mutation | Description |
|---|---|
| `followUser(userId)` | Follow a user |
| `unfollowUser(userId)` | Unfollow a user |
| `blockUser(userId)` | Block a user |
| `unblockUser(userId)` | Unblock a user |

### Communities

| Mutation | Description |
|---|---|
| `createCommunity(input)` | Create a community |
| `joinCommunity(communityId)` | Join a community |
| `leaveCommunity(communityId)` | Leave a community |
| `deleteCommunity(id)` | Delete owned community |

### Events

| Mutation | Description |
|---|---|
| `createEvent(input)` | Create an event |
| `updateEvent(input)` | Update event details |
| `registerForEvent(eventId)` | Register attendance |
| `cancelRegistration(eventId)` | Cancel registration |

### Jobs

| Mutation | Description |
|---|---|
| `createJob(input)` | Post a job |
| `updateJob(input)` | Update job listing |
| `applyForJob(input)` | Submit application |

### Messaging

| Mutation | Description |
|---|---|
| `createConversation(participantIds)` | Create a new conversation |
| `sendMessage(conversationId, text, iv)` | Send an encrypted message |
| `registerPublicKey(publicKey)` | Register ECDH public key |
| `toggleMessageReaction(messageId, emoji)` | React to a message |

### Notifications

| Mutation | Description |
|---|---|
| `markNotificationRead(id)` | Mark single notification read |
| `markAllNotificationsRead` | Mark all notifications read |

### Moderation

| Mutation | Description |
|---|---|
| `createReport(input)` | Report a post |
| `moderatePost(input)` | Moderate reported content (admin) |

### Admin

| Mutation | Description |
|---|---|
| `adminToggleUserActive(userId)` | Ban/unban user |
| `adminUpdateUserRole(userId, role)` | Change user role |
| `adminDeleteUser(userId)` | Delete a user |

## Types

### Core Entity Types

- `User` — id, username, email, bio, avatar/banner URLs, counts (followers, following, posts), role, join date
- `Post` — id, title, text, images, reactions, tags, is_question, accepted_reply_id, timestamps
- `Community` — id, name, slug, description, category, member/post counts, privacy setting
- `Conversation` — id, type, name, participants (with username + avatar), last message summary
- `Message` — id, conversation_id, sender_id, encrypted_text, iv, timestamp, reactions
- `Event` — id, title, description, type, dates, location, capacity, status, organizer
- `Job` — id, title, company, description, location, type, salary range, requirements, status
- `Notification` — id, type, actor (User), reference_id, message, read status, timestamp
- `Reply` — id, post_id, parent_id, user_id, text, timestamp

### System Types

- `UserReputation` — total_xp, level, level_title, badges collection
- `LeaderboardEntry` — user_id, total_xp, level, rank
- `ShowcaseProject` — repo_url, name, description, language, stars_count
- `TagCount` — tag name, count
- `AdminStats` — total_users, active_users, total_posts, total_reports_pending
- `Report` — id, post_id, reporter_id, reason, description, status, moderator_note
- `DeleteResult` — success boolean
- `AuthPayload` — token (JWT), refresh_token
- `PageInfo` — hasNextPage, hasPreviousPage, startCursor, endCursor

### Input Types

- `UpdateUserInput`, `CreatePostInput`, `UpdatePostInput`
- `AddReactionInput`, `AddReplyInput`
- `CreateCommunityInput`
- `CreateEventInput`, `UpdateEventInput`
- `CreateJobInput`, `UpdateJobInput`
- `ApplyForJobInput`
- `AddShowcaseProjectInput`
- `CreateReportInput`, `ModeratePostInput`
- `UploadFileInput`
- `EncryptedKeyInput`
