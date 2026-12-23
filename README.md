# ❓ 3C Quiz

> ⚖️ This repository is protected under a binding [Legal Disclaimer](./LEGAL_DISCLAIMER.md) that governs all use, cloning, and forking from the date of inception. Please read before use.

> The public player for the 3C quizzes. Live at https://anica-blip.github.io/3c-quiz/ — quizzes are made in [3c-quiz-admin](https://github.com/Anica-blip/3c-quiz-admin).

---

**⚠️ Intellectual Property Notice**
This repository is open source under the MIT License — the code skeleton is free to clone and adapt.
The 3C Thread To Success™ brand, including its name, structure, characters (Caelum, Aurion, Jan, Casey, Anica), persona system (Falcon, Panther, Wolf, Lion), philosophy, and overall ecosystem identity remains the intellectual property of the creator and is **not** included in this license.
Commercial use of the brand or replication of the ecosystem identity is not permitted without permission.

---

## 🎭 The 3C Ecosystem

This project is part of a larger system built around five core identities:

**Aurion** → Engagement & Experience — 3C Mascot, community voice, diamond-energy guide
**Caelum** → Structure & Direction — Chief Advisor, PR Manager, Brand Integrity Officer
**Jan** → Clarity & Support — Writing Director, Lifeline Mentor & Anchor
**Casey** → Story & Play — Creative Director, Lifeline Playmaker & Ace Maven
**Anica (Founder)** → Authority & Vision — Systems Strategist, Project Architect, the Chef

Together, they create a balanced environment for growth, learning, and progression.

---

## ❓ What Is 3C Quiz?

The public quiz player. A visitor opens a link with a quiz name in it, the player fetches that quiz from the 3C Quiz Worker and shows it page by page on top of the background pictures: cover, intro, up to 8 questions with 3 or 4 answers, a pre-result page, one of four results (A to D) and a thank-you page. Visitors do not sign in, and nothing about them is stored. The quizzes themselves are made and saved in the owner-only editor [3c-quiz-admin](https://github.com/Anica-blip/3c-quiz-admin).

Open a quiz: `https://anica-blip.github.io/3c-quiz/?quizUrl=quiz.01`

## 🗂️ File Structure

- `index.html` – Main HTML entry.
- `quiz.app.js` – Fetches the quiz from the Worker and handles rendering and navigation.
- `style.css` – Styles for containers, overlays and buttons.
- `static/` – Background images (`1.png` to `6.png`, with `3a`–`3h` and `5a`–`5d`).
- `LICENSE`, `LEGAL_DISCLAIMER.md` – Licence and legal terms.

Quiz text and layout are not stored here. Each quiz is one JSON file in Cloudflare R2, served by the Worker.

## 🖼️ Background Images

- `1.png` – Cover
- `2.png` – Intro/title/description
- `3a.png` to `3h.png` – Question pages (max 8)
- `4.png` – Pre-results
- `5a.png` to `5d.png` – Results A/B/C/D
- `6.png` – Thank you/exit

## ⚙️ How It Is Built

| Part | What |
|---|---|
| Front end | Plain HTML, CSS and JavaScript, no build step |
| Quiz files | Cloudflare R2 bucket `3c-library-files`, folder `Quizzes/` (one JSON file per quiz) |
| Worker | `3c-quiz` — public read of a quiz, owner-only save. Its record copy is in `3c-quiz-admin/worker/` |
| Editor | [3c-quiz-admin](https://github.com/Anica-blip/3c-quiz-admin) (owner only) |
| Hosting | GitHub Pages |
| Sign-in | None in the player |

Names only here. Every address and step is in [SETUP.md](SETUP.md).

## 🔐 Security and Privacy

- **Who can play:** anyone with a quiz link. No sign-in, and no answers or personal data are collected or stored.
- **Who can change a quiz:** only the owner, through the editor. The Worker checks the owner before it saves anything.
- **No secrets** are kept in this repository.

## 📖 Documentation

- [SETUP.md](SETUP.md) — every connection and step to run, change or move this app
- [LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md)

---

## 🎨 Credits

*Designed and Built with ❤️ by Claude (Anthropic) × Chef Anica · 3C Thread To Success™ Cooking Lab* 🧪👨‍🍳

*"Think Smarter, Not Harder — Zero Shortcuts"*

---

## 👤 Creator

**Anica-blip ("Chef")**
Founder of 3C Thread To Success™ ("Cooking Lab")
Independent Creator | Community Builder

---

## 🧠 Philosophy

*"Think it. Do it. Own it."*

This project was built from vision, persistence, and a commitment to creating meaningful and structured experiences — even with minimal resources. The Quiz exists so that a short set of questions can lead to a result worth thinking about.
