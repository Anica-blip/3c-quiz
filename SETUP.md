<!-- Repo path: SETUP.md (3c-quiz) -->
# 3C Quiz — SETUP

Names only. No secret values are written in this file. Written to the Cooking Lab Standard, section G (v1.4).

---

## 1. What it is

Repo: `Anica-blip/3c-quiz`. The public quiz player of the 3C ecosystem. A visitor opens a link with a quiz name in it, the player fetches that quiz from a Worker, and shows it page by page on top of the background pictures in `static/`: cover, intro, up to 8 questions with 3 or 4 answers, a pre-result page, one of four results (A to D, the most chosen letter wins; a tie goes to the earlier letter), and a thank-you page. The player has no sign-in and no database of its own. Quizzes are made and saved in the separate editor repo `3c-quiz-admin`.

## 2. Addresses

| What | Address |
|---|---|
| Player (live) | `https://anica-blip.github.io/3c-quiz/` with `?quizUrl=<quiz name>`, for example `?quizUrl=quiz.01` |
| Share link (made by the editor) | `https://anica-blip.github.io/3c-quiz-admin/landing.html?quiz=<quiz name>`; its `landing.html` sends the visitor on to the player (read in the code, not clicked) |
| Editor (own repo) | `https://anica-blip.github.io/3c-quiz-admin/` |
| Worker | `https://3c-quiz.3c-innertherapy.workers.dev/quiz/<quiz name>` |

## 3. External services

| Service | Used for |
|---|---|
| GitHub Pages | Hosts the player (this repo) |
| Cloudflare Worker `3c-quiz` | Serves each quiz as JSON to the player (public read) and saves it for the owner (written by the editor) |
| Cloudflare R2 bucket `3c-library-files`, folder `Quizzes/` | Holds one JSON file per quiz, `Quizzes/<quiz name>.json`. The Worker reaches it through the binding `QUIZ_BUCKET` |
| Supabase project Aurion 3C Mascot (`cgxjqsbrditbteqhdyus`) | Not used by the player. The editor and the Worker use it (sections 4 and 6) |
| Fonts | None loaded. `style.css` names Montserrat but nothing loads it, so the browser falls back to Arial (read in the code) |

## 4. Supabase

The player reads no Supabase table. The quiz system uses two tables in the project above. Row Level Security is on for both. Policies below were changed and read back on 23.12.2026 (migrations are in `3c-quiz-admin/supabase/migrations/`).

| Table | Rows | Who can read | Who can write |
|---|---|---|---|
| `quizzes` (index: `quiz_slug`, `quiz_url`, `title`, `r2_key`, dates) | 12 (`quiz.01` to `quiz.12`) | Everyone (policy "Public read access for quizzes") | The owner only, by `quizzes_owner_write` using `is_owner()` |
| `quiz_results` | 0 | The owner only | The owner only (`quiz_results_owner_all`, `is_owner()`). The public insert policy was dropped. Nothing writes to this table |

`is_owner()` is a SQL function with a fixed search path that compares the sign-in email to the owner's. The tables and the Worker all use it.

## 5. Workers

**`3c-quiz`** (the Worker's name in the Cloudflare account). The source is kept as a record copy in `3c-quiz-admin/worker/3c-quiz-worker.js`, with `worker/wrangler.toml` as a record of its settings.

Route table:

| Route | Who | Answer |
|---|---|---|
| `GET /quiz/<name>` | Public (any origin) | The quiz JSON, or 404 |
| `PUT /quiz/<name>` | Owner only | Saves the JSON to R2. 401 no or expired sign-in, 403 signed in but not the owner, 503 the owner check could not be made, 400 body is not valid JSON, 413 body over 256 KB |
| `OPTIONS` | Browser preflight | Same origin rules as the real method |
| Any other method | | 405 |

- Owner check: the Worker sends the caller's own token to `<SUPABASE_URL>/rest/v1/rpc/is_owner`; only `true` passes; fails closed.
- Owner calls are allowed from one origin, `https://anica-blip.github.io`.
- File names are limited to letters, digits, dot, dash and underscore.
- Variables and secrets: **none** (Chef read the Worker's settings in the Dashboard, 23.12.2026). The Supabase URL and public anon key are in the code, public by design.
- Deploy method: **manual, by pasting the code into the Cloudflare Dashboard editor and pressing Deploy. Not Wrangler.** Current version `d2e6773c` (Chef, 23.12.2026). The record copy in `3c-quiz-admin/worker/` is identical to what was pasted.
- Settings read from Chef's screenshots: compatibility date `2026-03-12`, no flags, placement Default, cache Disabled, Observability off (Workers Logs and Traces disabled).
- Size limit: a saved quiz over 256 KB is refused with 413.

## 6. Login

The player has none: visitors do not sign in. The owner signs in on the editor (`3c-quiz-admin`): GitHub sign-in through the Supabase project above. Its sign-in details are written in that repo's SETUP.md.

## 7. Deploy

**Website:** edit the files, commit to `main`; GitHub Pages rebuilds in about 1 to 2 minutes. The Pages source setting (branch and folder) was **not checked** (settings are not visible from here); the live site serves the root of the repo.

**Worker:** open the Worker `3c-quiz` in the Cloudflare Dashboard, open the code editor, paste the file `3c-quiz-admin/worker/3c-quiz-worker.js`, press Deploy. Keep the record copy in the repo the same as what was pasted.

**Live check after a deploy:** open `https://anica-blip.github.io/3c-quiz/?quizUrl=quiz.01` and press Start. An unsigned `PUT` to `/quiz/<name>` on the Worker should answer 401. (The Standard's example uses `DELETE`; this Worker answers 405 to `DELETE`, so use `PUT`.)

## 8. Tests

| Check | Result |
|---|---|
| Public read works | Passed 23.12.2026: `GET /quiz/quiz.01` to `quiz.08` all returned their quiz JSON (opened in a browser) |
| Player opens | Passed 23.12.2026 earlier in the day: the cover page and Start button appear |
| Worker rules (401, 403, 413, 405, origin) | Passed against stand-ins for Supabase and R2 (16 of 16 checks, run on the same code Chef deployed). **Not** tested on the live Worker |
| Unsigned `PUT` returns 401 on the live Worker | Not tested |
| Wrong account returns 403 | Not tested |
| Owner `PUT` succeeds from the editor | Not tested; this is Chef's live save |
| Disallowed origin blocked on the live Worker | Not tested |

A full run of a quiz from Start to the thank-you page was not done in this session.

## 9. Open points

- Chef: delete `Quizzes/quiz.13.json` in R2. The row was removed from the index, but the file is still there (the Worker still serves it).
- Chef: sign in to the editor once (the session name changed) and save one quiz, as the live owner test.
- The 8 old files `quizzes/quiz.01.json` to `quiz.08.json` were removed from this repo on 23.12.2026 on Chef's word. All 8 are live in R2 with their current text; the repo copies were older (two of them still said "New Quiz").
- Montserrat is named in `style.css` and `quiz.app.js` but is not loaded, so visitors see the fallback font (Arial). Left as it is.
- Where Supabase redirect addresses and the Pages source setting are set was not checked from here.

## 10. Change log

| Date | Change | By |
|---|---|---|
| 23.12.2026 | SETUP.md added (section G); README brought to the full template; 8 unused quiz files removed. Checked: the repo, the Worker source, the two Supabase tables, the live player and the live Worker read of quiz.01 to quiz.08 | Champ, on Chef's word (Chief's report 23.12) |
