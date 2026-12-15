# AI Log

Tool used: Claude (agentic coding session). I set the requirements and decisions; the AI wrote code that I reviewed, ran and challenged.
Entries marked **AI WRONG** are mistakes the AI made and how they were caught.

## 1. Choosing how to identify a returning visitor
**Prompt:** "Design how a returning visitor is identified. Compare name-only, cookie, login and face recognition for a walk-up event; the display is public."
**Result / decision:** Name-only rejected (collisions + anyone can trigger another person's history); face recognition rejected (biometric/privacy). Chose a **signed HttpOnly cookie** with an **optional recovery code** for a new device. Recorded as ASSUMPTIONS #1 and tested (`same name WITHOUT cookie is a NEW visitor`, `tampered cookie is rejected`).

## 2. Upload pipeline: validation, limits, privacy
**Prompt:** "Never trust the client's mimetype or extension. Validate by real file content, cap size/count/pixels, and make sure location data in phone photos is not published."
**Result:** Sharp sniffs the real format, allowlist of 4 formats, pixel cap, re-encode to JPEG (drops EXIF/GPS), Multer limits. Validation happens *before* a visitor record is created. Verified with a test that plants a string in the EXIF Copyright field and checks it is gone from the saved file.

## 3. AI WRONG - SVG test passed for the wrong reason
**What happened:** The AI wrote a test "rejects SVG (script-capable)" and all 21 tests passed first time. That was suspiciously easy, so I asked for **mutation checks**: temporarily break each protection and confirm a test fails. Removing the consent check and the concurrency gate each failed a test, but **widening the format allowlist to include `svg` left every test green.**
**Diagnosis:** The test SVG had no `width`/`height`, so Sharp could not parse it and it was rejected as "unreadable" - not because of the allowlist. The test proved nothing about the allowlist.
**Fix:** Rewrote the test to use a valid SVG and first assert that the decoder *would* accept it, plus a valid TIFF. Re-ran the mutation: now 2 tests fail as they should. (22 tests total.)

## 4. AI WRONG - consent stayed ticked, and the privacy copy over-claimed
**What happened:** Reviewing the real browser run (screenshot) I noticed the consent checkbox **was still ticked after a successful upload**, so a second upload by a returning visitor needed no fresh consent. Reading the copy against the code I also found two untrue statements the AI had written: the form said "your **first name**" will be shown (the server shows whatever name was typed, up to 40 characters), and the privacy notice said "we do not store your IP address" while the rate limiter keeps IPs in memory.
**Fix:** The checkbox now resets after every upload; the copy says "the name I entered"; the notice says the IP is "used only in memory for rate limiting and never saved". ASSUMPTIONS #8, #12, #13 updated to match. Lesson: privacy text is a *claim about the code* and must be checked like code.

## 5. AI WRONG - test runner command
**What happened:** The AI set `"test": "node --test test/"`. On Node 22 this failed with `Cannot find module '/.../test'` (it treats the directory as a script).
**How noticed:** the first `npm test` run crashed before running any test.
**Fix:** use an explicit glob `test/*.test.js`.

## 6. Concurrency: what happens when several people upload at once
**Prompt:** "Several visitors upload at the same time. What can go wrong and how do we prove it's handled?"
**Result:** Identified three risks: memory blow-up (-> concurrency gate with `503 + Retry-After` and client auto-retry), a leaked gate slot when an upload fails (-> release on response `close`; test uploads 5 bad files then a good one with limit 1), and two parallel requests from one visitor both passing the photo-cap check (-> check and write happen in one section with no `await`; test fires 8 parallel uploads and asserts count <= cap and files on disk == rows).

## 7. Display behaviour decision
**Prompt:** "As soon as an upload completes the photo must play, but returning visitors' old photos also play. What order, and what if two people upload at once?"
**Result:** Two queues: *fresh* (FIFO, always first) and *replay* (earlier photos, right behind), then an ambient loop. A slide already on screen is never cut short (an upload waits at most one slide, 8 s). Checked in a real browser: captions seen in order "New photo" -> "Welcome back!" -> "Welcome back - from your earlier visit" -> ambient.

## Reflection
Things I verified myself rather than trusting: the tests can fail (mutation checks), the pages really work in a browser, and the user-facing privacy statements match the code. Known limits are listed honestly in ASSUMPTIONS.md (no auto-moderation, no HEIC, no auto-expiry, single server).
