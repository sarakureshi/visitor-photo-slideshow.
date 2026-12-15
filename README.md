# Visitor Photo Slideshow

Visitors scan a QR code / open a link on their phone, enter a name, tick a consent box and upload photos.
The moment an upload finishes, the photo appears on a shared display (smart-TV browser or any computer) for a
fixed time. If the same person visits again, their **earlier photos replay too**.

- **Upload page** `/` - name, consent, photos, progress bar, "delete everything" button
- **Display page** `/display.html` - full-screen slideshow, updates live (Server-Sent Events)
- **Admin page** `/admin.html` - venue staff remove any photo (needs `ADMIN_TOKEN`)
- **Privacy notice** `/privacy.html`

Deployed link: _none (runs locally; see below for a one-command deploy on any Node host)_.

## Tech stack
Node.js >= 22.5, Express, Multer (multipart), Sharp (image validation/re-encoding), built-in `node:sqlite`,
plain HTML/CSS/JS (no build step). Reasons are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Setup & run
```bash
git clone <this repo> && cd visitor-photo-slideshow
npm install
cp .env.example .env        # then edit COOKIE_SECRET and ADMIN_TOKEN
npm start
```
- Phones: `http://<host>:3000/`
- TV / computer: open `http://<host>:3000/display.html` full-screen (F11). Phones on the same Wi-Fi can use the
  computer's LAN IP. For HTTPS (recommended in public) put it behind a reverse proxy; the app sets `Secure` cookies automatically when it sees HTTPS.

### Configuration (`.env`, see `.env.example`)
| Variable | Meaning | Default |
|---|---|---|
| `SLIDE_SECONDS` | seconds each photo is shown | 8 |
| `MAX_FILE_MB` | max size of one uploaded file | 8 |
| `MAX_FILES_PER_UPLOAD` | photos per submit | 5 |
| `MAX_PHOTOS_PER_VISITOR` | lifetime cap per visitor | 30 |
| `MAX_CONCURRENT_UPLOADS` | uploads processed at once; extra get `503 + Retry-After` | 4 |
| `UPLOADS_PER_MINUTE` | per-IP rate limit | 20 |
| `COOKIE_SECRET`, `ADMIN_TOKEN` | secrets (never commit) | - |

## Tests
```bash
npm test                    # 22 automated tests (node:test)
node test/e2e.manual.js     # optional real-browser smoke test (needs Playwright)
```
Results and the manual test plan are in [TESTING.md](TESTING.md).

## Documents
[ASSUMPTIONS.md](ASSUMPTIONS.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [AI_LOG.md](AI_LOG.md) · [TESTING.md](TESTING.md)
