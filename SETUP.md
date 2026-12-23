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

The player reads no Supabase table. The quiz system uses two tables in the project above. Row Level Security is on for both (checked 23.12.2026).

| Table | Rows | Who can read | Who can write |
|---|---|---|---|
| `quizzes` (index: `quiz_slug`, `quiz_url`, `title`, `r2_key`, dates) | 13 | Everyone (three overlapping read policies) | The owner, by a policy that compares the sign-in email, not by `is_owner()` |
| `quiz_results` (`quiz_id`, `user_id`, `answers`, `score`, dates) | 0 | **Everyone** (policy "Allow all read access") | Anyone may insert; the owner has all rights by the same email comparison. Nothing in `3c-quiz` or `3c-quiz-admin` writes to this table |

Function used: `is_owner()` is called by the Worker (section 5). The two table policies do not use it (see open points).

## 5. Workers

**`3c-quiz`** (the Worker's name in the Cloudflare account). Source read through the Cloudflare connection on 23.12.2026; the source is **not** in `3c-quiz` or in `3c-quiz-admin`.

Route table:

| Route | Who | Answer |
|---|---|---|
| `GET /quiz/<name>` | Public (any origin) | The quiz JSON, or 404 |
| `PUT /quiz/<name>` | Owner only | Saves the JSON to R2. 401 no sign-in, 403 signed in but not the owner, 503 the owner check could not be made, 400 body is not valid JSON |
| `OPTIONS` | Browser preflight | Same origin rules as the real method |
| Any other method | | 405 |

- Owner check: the Worker sends the caller's own token to `<SUPABASE_URL>/rest/v1/rpc/is_owner`; only `true` passes; fails closed.
- Owner calls are allowed from one origin, `https://anica-blip.github.io`.
- File names are limited to letters, digits, dot, dash and underscore.
- Variables: the Supabase URL and the public anon key are in the code (public by design). Secrets: none named in the code. `wrangler secret list` was **not run** (not checked).
- Deploy method: **not known.** There is no `wrangler.toml` in either repo, so it is not recorded whether this Worker is deployed with Wrangler or by Dashboard paste.
- Observability: **not checked** (the Dashboard switch cannot be seen from here).
- No size limit on the body of a `PUT` (Standard A7).

## 6. Login

The player has none: visitors do not sign in. The owner signs in on the editor (`3c-quiz-admin`): GitHub sign-in through the Supabase project above. Its sign-in details are written in that repo's SETUP.md.

## 7. Deploy

**Website:** edit the files, commit to `main`; GitHub Pages rebuilds in about 1 to 2 minutes. The Pages source setting (branch and folder) was **not checked** (settings are not visible from here); the live site serves the root of the repo.

**Worker:** the deploy method is not recorded (section 5), so the exact steps cannot be written until Chef says how it was deployed.

**Live check after a deploy:** open `https://anica-blip.github.io/3c-quiz/?quizUrl=quiz.01` and press Start. An unsigned `PUT` to `/quiz/<name>` on the Worker should answer 401. (The Standard's example uses `DELETE`; this Worker answers 405 to `DELETE`, so use `PUT`.)

## 8. Tests

The five checks from the Standard (A10) and Chef's live save:

| Check | Result |
|---|---|
| Public read works | Passed 23.12.2026: `GET /quiz/quiz.01` returned the quiz JSON (opened in a browser) |
| Player opens | Passed 23.12.2026: the cover page and Start button appear |
| Unsigned `PUT` returns 401 | Not tested |
| Wrong account returns 403 | Not tested |
| Owner `PUT` succeeds | Not tested (Chef's live save also not done) |
| Disallowed origin blocked | Not tested |

A full run of a quiz from Start to the thank-you page was not done in this session.

## 9. Open points

- The `README.md` named `quiz-config.js`, which is not in the repo (fixed in the README, same push).
- `landing.html` in `3c-quiz-admin` points its share picture to `3c-quiz/static/8.png` and its address to `3c-quiz/landing.html`. Neither exists in this repo (`static/8.png` answers 404). Waiting for Chef: add the picture, or change the link.
- `quizzes/quiz.01.json` to `quiz.08.json` (8 files) are not read by the player. The index table holds 13 quizzes. The 8 files were not compared with the copies in R2.
- The Worker source is in no repo, and its deploy method, secrets and Observability setting are not recorded.
- The Worker has no size limit on a saved quiz.
- Supabase: `quiz_results` can be read by everyone (it is empty today); write policies on `quizzes` and `quiz_results` compare an email instead of using `is_owner()`; `quizzes` has three read policies that say the same thing. Standard B decides the target; waiting for Chef.
- The editor's page guard only checks that someone is signed in, not that they are the owner; the Worker and the table policies still stop other accounts from saving. Recorded in the editor's SETUP.md.
- Montserrat is named in `style.css` but is not loaded.
- Pushing to this repo is refused from Champ's session (the Claude GitHub App is not installed on it), so Chef copies README.md and SETUP.md into the repo by hand.

## 10. Change log

| Date | Change | By |
|---|---|---|
| 23.12.2026 | SETUP.md added (section G). Checked: the repo, the Worker source, the two Supabase tables, the live player and the live Worker read | Champ, on Chef's word (Chief's report 23.12) |
