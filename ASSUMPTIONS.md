# Assumptions (every gap I filled, and why)

| # | Gap in the brief | Decision | Why / alternative rejected |
|---|---|---|---|
| 1 | **How is a returning visitor identified?** | A random visitor ID in a **signed, HttpOnly cookie** (1 year). Plus an optional **8-character recovery code** shown after the first upload, which restores identity on a new device. | **Name alone is not identity**: two "Maya"s would merge, and anyone could type a name to see/trigger someone else's earlier photos. Accounts/passwords/phone-OTP are too heavy for a walk-up event. Face recognition rejected (biometric data, privacy). |
| 2 | Same person, new phone, lost code | Treated as a new visitor. | Safe default; no one can claim another person's history. |
| 3 | What does "previous photos" mean? | The visitor's **10 most recent earlier photos** (configurable), replayed right after their new photo(s). | Replaying 100 photos would hog the screen. |
| 4 | "Specific duration" | `SLIDE_SECONDS` = 8 per photo, global config. | Simple, predictable; per-visitor durations add no value. |
| 5 | What plays when nobody is uploading? | An **ambient loop** of the 50 most recent photos; a "scan to join" message if there are none. | A blank TV looks broken. |
| 6 | Two people upload at once | New photos queue **FIFO**, always ahead of replays/ambient. The slide on screen is never cut short; a new upload waits at most one slide. | Fair and never drops a photo. |
| 7 | Display authentication | `/display.html` is public and read-only. | The TV can't type a password; photos are meant to be public. Photo URLs are random UUIDs. |
| 8 | Consent | Required unticked checkbox **on every upload** (it resets after each upload); consent time is stored. Clear text says photos+name are shown publicly. | Photos of people are displayed publicly. See privacy notice. |
| 9 | Photos of other people / minors | Visitor confirms they have the right to share and that identifiable people are OK; notice asks not to upload children's photos unless guardian. The app **cannot verify** this. | Honest limit; mitigated by moderation (#10) and deletion (#11). |
| 10 | Moderation | Venue staff `/admin.html` (token) can delete any photo; it vanishes from the screen instantly. No automatic NSFW filter. | Auto-moderation needs a third-party ML API/cost; out of scope, listed as future work. |
| 11 | Right to erasure | "Delete all my photos & data" button removes DB rows + files and removes them from the display live. | Consent must be withdrawable. |
| 12 | What identity data is stored | Name as typed (max 40 chars, control chars/`<>` stripped), random ID, recovery code, timestamps. No email, phone, IP. IP is used only in memory for rate limiting. | Data minimisation. |
| 13 | Name shown on screen | The name exactly as entered (visitors may type just a first name). | Visitors choose how identifiable they are. |
| 14 | Retention | Operator deletes `data/` after the event; visitors can delete earlier. No automatic expiry implemented. | Documented as future work. |
| 15 | Allowed files | JPEG, PNG, WebP, GIF (first frame). Detected from **real bytes**, not extension/mimetype. HEIC (iPhone native) not supported server-side; iOS Safari usually converts to JPEG on upload from the picker. | HEIC decoding needs extra libs/licensing. |
| 16 | Size limits | 8 MB per file, 5 files per submit, 30 per visitor, max 50 megapixels decoded, saved copy resized to max 1920 px. | Protects disk, memory and decompression bombs; 1920 px is plenty for a TV. |
| 17 | EXIF / location | All metadata stripped by re-encoding to JPEG (orientation applied first). | Phone photos contain GPS coordinates; publishing them would be a privacy leak. |
| 18 | Many simultaneous uploads | Max 4 processed at once (config); others receive **503 + Retry-After** and the page **auto-retries**. Per-IP limit 20/min. Per-visitor cap checked in a synchronous section so parallel requests can't exceed it. | Bounds memory (4 x 5 x 8 MB worst case ~160 MB) while losing nothing. |
| 19 | Scale | One server process, one event / venue, tens of concurrent phones, a few display screens. SQLite + local disk. | Matches the brief. Horizontal scaling would need shared storage and a pub/sub (future work). |
| 20 | Rate-limit behind NAT | Everyone on venue Wi-Fi may share one public IP, so the 20/min per-IP limit is generous. | Avoid blocking legitimate visitors. |
| 21 | Browsers | Modern evergreen browsers; smart-TV browser must support EventSource (SSE). | If not, open display on a laptop/HDMI stick. |
| 22 | Cookies blocked / private mode | Upload still works but visitor is treated as new; recovery code is the fallback. | Graceful degradation. |
| 23 | Language/accessibility | English only; labelled form fields, keyboard usable. | Time-boxed. |
