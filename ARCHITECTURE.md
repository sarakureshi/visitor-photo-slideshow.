# Architecture

## Stack and why
| Choice | Reason | Rejected alternative |
|---|---|---|
| **Node + Express** | One language front and back; tiny; easy to explain. | Next.js/React: build tooling adds nothing for two simple pages. |
| **Server-Sent Events** for the display | One-way server -> TV push, auto-reconnect built in, works over plain HTTP, no library. | WebSockets: two-way not needed. Polling: slower "as soon as upload completes". |
| **SQLite (`node:sqlite`)** | Zero-setup, transactional, one file; fits one-venue scale. | Postgres: operational overhead. JSON file: races under concurrent writes. |
| **Sharp** | Detects the real format from bytes, resizes, strips EXIF, caps pixels. | Trusting `mimetype`/extension: trivially spoofed. |
| **Multer (memory storage)** | Enforces size/file-count limits while streaming. Files are validated before anything touches disk. | Disk storage: would leave unvalidated files on disk. |
| **Signed cookie + recovery code** | Identification without accounts (see ASSUMPTIONS #1). | Name-only, face recognition, logins. |
| **Vanilla JS front end** | No build step; strict CSP (`script-src 'self'`). | React/Vue. |

## Component diagram
```mermaid
flowchart LR
  Phone["Visitor phone<br/>upload page"] -- "POST /api/upload (multipart)" --> Gate
  subgraph Server["Node / Express server"]
    Gate["Gate: per-IP rate limit +<br/>max concurrent uploads (503)"] --> Multer["Multer: size / count limits"]
    Multer --> Val["Sharp: sniff real type,<br/>pixel cap, re-encode JPEG,<br/>strip EXIF"]
    Val --> Sync["Synchronous section:<br/>identify visitor, cap check,<br/>write file + DB rows"]
    Sync --> DB[("SQLite<br/>visitors, photos")]
    Sync --> Disk[("data/photos/*.jpg")]
    Sync --> Hub["SSE hub"]
  end
  Hub -- "event: visit / remove" --> TV["Display page<br/>(TV / computer)"]
  TV -- "GET /photos/uuid.jpg" --> Disk
  Admin["Staff admin page"] -- "x-admin-token" --> Server
```

## Upload sequence (new vs returning)
```mermaid
sequenceDiagram
  participant P as Phone
  participant S as Server
  participant D as Display
  P->>S: POST /api/upload (name, consent, photos, cookie?)
  S->>S: validate consent, name, files (real bytes)
  alt valid signed cookie, or valid recovery code
    S->>S: load visitor, fetch 10 previous photos
  else no identity
    S->>S: create visitor + recovery code
  end
  S->>S: save JPEGs + DB rows (synchronously)
  S-->>P: 201 {returning, code}  (+ Set-Cookie when new)
  S-->>D: SSE "visit" {newPhotos, previousPhotos, returning}
  D->>D: fresh queue plays first, then replay queue
```

## Display playback policy
```mermaid
flowchart TD
  E["SSE visit event"] --> F["fresh queue (FIFO)"]
  E --> R["replay queue (returning visitor's earlier photos)"]
  N["next slide"] --> Q1{"fresh not empty?"}
  Q1 -- yes --> PF["play fresh"] --> N
  Q1 -- no --> Q2{"replay not empty?"}
  Q2 -- yes --> PR["play replay"] --> N
  Q2 -- no --> Q3{"library not empty?"}
  Q3 -- yes --> PA["play ambient loop"] --> N
  Q3 -- no --> IDLE["'Scan to join' screen"]
```

## Data model
```mermaid
erDiagram
  VISITORS ||--o{ PHOTOS : uploads
  VISITORS {
    text id PK "random UUID, in signed cookie"
    text code UK "8-char recovery code"
    text name "as typed, sanitised, max 40"
    text consent_at "refreshed on every upload"
    text created_at
    text last_seen
  }
  PHOTOS {
    text id PK "random UUID = filename"
    text visitor_id FK
    int bytes
    int width
    int height
    text created_at
  }
```
Photo files live at `data/photos/<id>.jpg`; the DB row and the file are removed together.

## Key design decisions
- **Validate before registering anyone.** All files are decoded/re-encoded first; a bad file never creates a half-registered visitor.
- **Concurrency.** (1) A gate limits how many uploads are processed simultaneously and answers `503 + Retry-After` beyond it; the page retries automatically. (2) Node is single-threaded, so the "identify visitor -> check cap -> write files + rows" block contains **no `await`**; two parallel requests from one visitor cannot both pass the cap check. (3) The gate slot is released on response `close`, so failed/aborted uploads don't leak slots (tested).
- **Security headers.** CSP `default-src 'self'`, `nosniff`, no referrer. Names are rendered with `textContent` only.
- **Cookie.** `HttpOnly; SameSite=Lax; Secure` (when HTTPS), HMAC-signed, timing-safe compare.
- **Limits.** See ASSUMPTIONS #16/#18.
