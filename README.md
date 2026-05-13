# VCS — A Git-Inspired Version Control System

A lightweight, Git-like version control system built from scratch in Node.js. Supports branching, merging, staging, commit history, and a remote server for push/pull/clone — all stored locally in a `.vcs` directory using SHA-256 hashing and zlib compression, with a SQLite-backed server for remote hosting.

---

## Table of Contents

- [Installation](#installation)
- [Local Commands](#local-commands)
- [Remote Workflow](#remote-workflow)
- [Running the Server](#running-the-server)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Testing](#testing)

---

## Installation

```bash
git clone https://github.com/shivanshsingh05102000/vcs.git
cd vcs
npm install
npm link
```

After `npm link`, the `vcs` command is available globally in your terminal.

---

## Local Commands

### `vcs init`
Initialize a new repository in the current directory.
```bash
vcs init
```
Creates a `.vcs/` directory with the object store, refs, and HEAD.

---

### `vcs add <file|.>`
Stage a file or all files for the next commit.
```bash
vcs add app.js
vcs add .
vcs add app.js cli.js
```

---

### `vcs commit -m "<message>"`
Commit staged changes with a message.
```bash
vcs commit -m "initial commit"
```
Builds a tree object from the index and creates a commit object pointing to it.

---

### `vcs status`
Show staged, unstaged, and untracked files — color coded.
```bash
vcs status
```

---

### `vcs log`
Print the commit history for the current branch.
```bash
vcs log
```

---

### `vcs diff`
Show unstaged changes compared to the staging area — red for removed, green for added.
```bash
vcs diff
```

---

### `vcs branch <name>`
Create a new branch pointing to the current commit.
```bash
vcs branch feature
```

---

### `vcs checkout <branch|hash>`
Switch to a branch or a specific commit.
```bash
vcs checkout feature
vcs checkout a3f2d1e
```
Restores the working directory to match the target commit. Supports detached HEAD.

---

### `vcs merge <branch>`
Merge another branch into the current branch.
```bash
vcs merge feature
```
Performs a fast-forward merge if possible. Falls back to a 3-way merge using the Lowest Common Ancestor (LCA). Conflict markers are written inline:
```
<<<<<<< HEAD
your changes
=======
incoming changes
>>>>>>> incoming
```
Fix conflicts manually, then run `vcs commit -m "merge commit"`.

---

### `vcs rm <file>`
Remove a file from disk and the index.
```bash
vcs rm app.js
```
Use `--cached` to unstage only, keeping the file on disk:
```bash
vcs rm --cached app.js
```

---

## Remote Workflow

VCS supports pushing and pulling from a remote server. The server exposes a REST API over HTTP/HTTPS; the CLI handles object negotiation, transfer, and ref updates.

### Step 1 — Register a user on the server

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"username": "shivansh"}'
```

Response:
```json
{ "id": 1, "username": "shivansh", "token": "<your-token>" }
```

Save the token — it authenticates every push.

---

### Step 2 — Save credentials locally

Add your token to `.vcs/config` in your repo:

```json
{
  "user": {
    "token": "<your-token>"
  },
  "remotes": {}
}
```

---

### Step 3 — Create a remote repo

```bash
curl -X POST http://localhost:3000/repos \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "my-project"}'
```

---

### `vcs remote add <name> <url>`
Register a remote URL.
```bash
vcs remote add origin http://localhost:3000/repos/my-project
```

List configured remotes:
```bash
vcs remote list
# or just
vcs remote
```

Remove a remote:
```bash
vcs remote remove origin
```

---

### `vcs push [remote] [branch]`
Push the current branch to the remote. Defaults to `origin` and the current branch.
```bash
vcs push
vcs push origin main
```
Performs object negotiation — only sends objects the server doesn't already have. Rejects non-fast-forward pushes; run `vcs pull` first if the remote has moved ahead.

---

### `vcs fetch [remote]`
Download all objects and remote-tracking refs without touching the working directory.
```bash
vcs fetch
vcs fetch origin
```
Stores refs under `.vcs/refs/remotes/origin/<branch>`.

---

### `vcs pull [remote] [branch]`
Fetch and fast-forward the current branch.
```bash
vcs pull
vcs pull origin main
```
If the branches have diverged, pull will stop and tell you to merge manually:
```bash
vcs merge origin/main
```

---

### `vcs clone <url> <dir>`
Clone a remote repository into a new directory.
```bash
vcs clone http://localhost:3000/repos/my-project my-project
```
Creates `my-project/`, initializes a repo, fetches all objects, sets `origin` to the given URL, and checks out `main`.

---

## Running the Server

The server stores all objects, refs, and user accounts in a SQLite database.

### Environment variables

| Variable        | Default              | Description                          |
|-----------------|----------------------|--------------------------------------|
| `PORT`          | `3000`               | Port the server listens on           |
| `DATABASE_PATH` | `data/vcs.db`        | Path to the SQLite database file     |

Copy `.env.example` and edit as needed:
```bash
cp .env.example .env
```

### Start

```bash
# production
npm start

# development (auto-restart on file changes)
npm run server:dev
```

### Health check

```bash
curl http://localhost:3000/health
# { "status": "ok", "ts": "..." }
```

### API reference

| Method | Endpoint                        | Auth     | Description                        |
|--------|---------------------------------|----------|------------------------------------|
| GET    | `/health`                       | —        | Server health check                |
| POST   | `/users`                        | —        | Register a new user, returns token |
| POST   | `/repos`                        | Bearer   | Create a new repository            |
| POST   | `/repos/:name/objects`          | Bearer   | Upload an object (blob/tree/commit)|
| GET    | `/repos/:name/objects/:hash`    | —        | Download an object by hash         |
| GET    | `/repos/:name/refs`             | —        | List all branch refs               |
| POST   | `/repos/:name/refs`             | Bearer   | Update a ref (compare-and-swap)    |

Ref updates use compare-and-swap — if the remote has moved since your last fetch, the update is rejected with `409`.

---

## How It Works

| Concept           | Implementation                                                           |
|-------------------|--------------------------------------------------------------------------|
| Object store      | Files stored in `.vcs/objects/<2-char-prefix>/<rest-of-hash>`            |
| Hashing           | SHA-256 via Node's `crypto` module                                       |
| Compression       | zlib deflate/inflate                                                     |
| Blob              | Raw file content                                                         |
| Tree              | Maps filenames → blob hashes                                             |
| Commit            | Points to a tree + optional parent + metadata                            |
| Refs              | Branch pointers stored as plain text in `.vcs/refs/heads/`               |
| Remote refs       | Stored under `.vcs/refs/remotes/<name>/<branch>`                         |
| HEAD              | Stores current branch ref or commit hash (detached)                      |
| Config            | `.vcs/config` — JSON file storing remotes and user token                 |
| Diff              | Myers algorithm — finds shortest edit script between two files           |
| Merge             | 3-way merge with BFS-based Lowest Common Ancestor                        |
| Object negotiation| Push walks reachable objects and skips any the server already has        |
| Remote server     | Express REST API backed by SQLite (better-sqlite3), WAL mode enabled     |
| Ref updates       | Compare-and-swap on the server — prevents lost updates under concurrency |

---

## Tech Stack

- **Runtime:** Node.js
- **Server:** Express
- **Database:** SQLite via `better-sqlite3`
- **Hashing:** Node `crypto` (SHA-256)
- **Compression:** Node `zlib`
- **Colors:** `chalk` v4
- **No heavy frameworks — minimal dependencies**

---

## Project Structure

```
vcs/
├── cli.js                    # Entry point, command router
├── app.js                    # Module export alias
├── commands/
│   ├── init.js               # vcs init
│   ├── add.js                # Multi-file staging, supports vcs add .
│   ├── commit.js             # vcs commit
│   ├── status.js             # Color-coded status output
│   ├── log.js                # Color-coded commit history
│   ├── diff.js               # Unstaged changes with context lines
│   ├── branch.js             # vcs branch
│   ├── checkout.js           # Branch name or commit hash, detached HEAD
│   ├── merge.js              # Fast-forward + 3-way merge
│   ├── rm.js                 # Remove or unstage files
│   ├── remote.js             # vcs remote add/remove/list + config r/w
│   ├── push.js               # Object negotiation + ref CAS update
│   ├── fetch.js              # Recursive object download + remote-tracking refs
│   ├── pull.js               # fetch + fast-forward checkout
│   └── clone.js              # init + fetch + checkout into new dir
├── lib/
│   ├── objects.js            # Blob/tree/commit read & write (zlib + SHA-256)
│   ├── refs.js               # HEAD and branch ref management
│   ├── index.js              # Staging area (JSON)
│   ├── diff.js               # Myers diff algorithm
│   ├── merge.js              # BFS LCA finder + 3-way merge logic
│   ├── walk.js               # Reachable object traversal for push negotiation
│   └── api.js                # HTTP client (get/post), reads token from config
├── server/
│   ├── index.js              # Express app — objects, refs, users, repos routes
│   ├── db.js                 # SQLite schema, init, query helpers, casRef
│   └── auth.js               # Bearer token middleware
└── test/
    ├── Vcs.test.js           # 13 assertions — diff, merge, objects
    ├── server.test.js        # DB schema + CAS + remote config tests
    ├── p2.test.js            # Integration tests — push/fetch/pull end-to-end
    ├── diff.test.js          # Manual diff output script
    └── merge.test.js         # Manual merge + LCA output script
```

---

## Testing

```bash
# Run all tests
npm test

# Integration tests only (push/fetch/pull)
npm run test:p2
```

Tests spin up an in-process Express server on a random port — no external setup needed.

---

## References

- [Pro Git Book](https://git-scm.com/book/en/v2) — Git's internal object model
- [Myers Diff Algorithm](http://www.xmailserver.org/diff2.pdf) — original paper

---

## Author

Shivansh Singh — [GitHub](https://github.com/shivanshsingh05102000)
