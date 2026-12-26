# TAMYR — Mini Social Network (Advanced Databases NoSQL Project)

**Team (Group SE-2521):**
- Askar Aziz
- Nursayat Bashan

**Topic 13:** Mini Social Network (`users`, `posts`, `comments`, `likes`, `follows`)

## Overview
**TAMYR** is a read-dominant (~90% reads / ~10% writes) mini social network built for university students and regional tech communities, designed using the workload-driven MongoDB schema methodology (*Designing Document Databases*). We use the **"A bit of both" (Balanced Hybrid)** approach:
- **Embedded:** `users.settings` (1:1), `posts.author` & `comments.author` (**Extended Reference**), `posts.recentComments` capped at 5 (**Subset Pattern**), and `users.stats` / `posts.stats` (**Computed Pattern**).
- **Referenced:** `posts`, `comments`, `likes`, and `follows` stored as separate collections to avoid unbounded arrays and protect the 16 MB BSON limit.

## Diagrams
### Conceptual ERD
![Conceptual ERD](docs/a3/erd.png)

### MongoDB Collection Relationship Diagram (CRD)
![MongoDB CRD](docs/a3/crd.png)

## Collections & Planned Indexes
| Collection | Role | Planned Indexes | Sample Document |
|---|---|---|---|
| `users` | Profiles, embedded settings & follower/post counters | `{ username: 1 }` (unique), `{ email: 1 }` (unique) | [`data/samples/users.json`](data/samples/users.json) |
| `posts` | User posts, author snapshot, stats & latest 5 comments | `{ "author._id": 1, createdAt: -1 }`, `{ createdAt: -1 }`, `{ tags: 1, createdAt: -1 }` | [`data/samples/posts.json`](data/samples/posts.json) |
| `comments` | Full unbounded comment history | `{ postId: 1, createdAt: -1 }`, `{ "author._id": 1 }` | [`data/samples/comments.json`](data/samples/comments.json) |
| `likes` | Unique like edges (`postId` + `userId`) | `{ postId: 1, userId: 1 }` (unique) | [`data/samples/likes.json`](data/samples/likes.json) |
| `follows` | Directed M:N follow graph (`followerId` -> `followeeId`) | `{ followerId: 1, followeeId: 1 }` (unique), `{ followeeId: 1, createdAt: -1 }` | [`data/samples/follows.json`](data/samples/follows.json) |

## Repository Structure
- `docs/a3/erd.png` — Conceptual Entity-Relationship Diagram (ERD)
- `docs/a3/crd.png` — MongoDB Collection Relationship Diagram (CRD)
- `data/samples/` — Valid Extended JSON sample documents for all 5 collections
- `README.md` — Project overview and schema documentation
