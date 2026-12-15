# Testing

## Automated (`npm test`) - 22 tests, all passing
| Area | Test |
|---|---|
| Consent | upload without consent -> 400 |
| Validation | missing name, no files, text file spoofed as JPEG -> 415, valid SVG -> 415, valid TIFF -> 415, oversize -> 413, too many files -> 400 |
| Privacy | EXIF/copyright string present in input is absent in saved file; HTML stripped from name |
| Identity | first visit `returning=false`; cookie visit `returning=true` and **previous photos in broadcast**; same name without cookie = new visitor; tampered cookie rejected; recovery code restores identity; wrong code -> 404 |
| Erasure / admin | DELETE /api/me removes files, rows, cookie, and broadcasts `remove`; admin needs token and can delete |
| Concurrency | 12 simultaneous uploads with cap 2 -> only 201/503, files on disk == accepted; gate slot not leaked by failed uploads; 8 parallel uploads from one visitor never exceed per-visitor cap; per-IP rate limit -> 429 |

**Mutation checks** (I deliberately broke the code to make sure tests can fail): removing the consent check, removing the concurrency gate, and widening the allowlist each made tests fail. The first version of the SVG test did **not** fail when the allowlist was widened - it was passing for the wrong reason (see AI_LOG #3) - and was rewritten.

## Browser smoke test (`node test/e2e.manual.js`, Playwright/Chromium) - result: pass
Idle screen shows before any upload; submitting without consent is blocked client-side; after upload the caption "Ravi / New photo" appears; a second visit from the same browser shows "Welcome back!" then the earlier photo "Welcome back - from your earlier visit", then the ambient loop; no console errors. Phone layout checked at 390x800.

## Manual test plan (things not automated)
| # | Step | Expected | Result |
|---|---|---|---|
| M1 | Open display on a real smart-TV browser | Idle message; slideshow after upload | _to run on venue hardware_ |
| M2 | Upload a 4000x3000 phone JPEG over mobile data | Progress bar, appears on display | _to run_ |
| M3 | Turn display Wi-Fi off/on while running | "reconnecting..." then resumes | _to run_ |
| M4 | Staff deletes the photo currently on screen | Display skips immediately | _to run_ |
| M5 | iPhone HEIC from "Files" app | Clear error message (unsupported) | _to run_ |
