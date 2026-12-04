# ❓ 3C Quiz

> ⚖️ This repository is protected under a binding [Legal Disclaimer](./LEGAL_DISCLAIMER.md) that governs all use, cloning, and forking from the date of inception. Please read before use.

> A customizable quiz application with dynamic backgrounds and navigation, structured for easy integration with an admin/editor app for quiz text management.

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

## File Structure

- `index.html` – Main HTML entry.
- `quiz-config.js` – Quiz configuration (to be dynamically updated in the future).
- `quiz.app.js` – Main JavaScript logic for quiz rendering and navigation.
- `style.css` – Styles for containers, overlays, and buttons.
- `static/` – All static assets (background images, navigation buttons, etc.)

## Background Images

- `1.png`  – Cover background image
- `2.png`  – Quiz intro/title/description background
- `3a.png` to `3h.png` – Question backgrounds (max 8)
- `4.png`  – Pre-results description background
- `5a.png` to `5d.png` – Results backgrounds (A/B/C/D)
- `6.png`  – Thank you/exit background

## Navigating Buttons

All navigation buttons are stored in `/static`.

## Quiz Flow

1. **Cover Page**: 1.png
2. **Intro/Description**: 2.png
3. **Questions**: 3a.png, 3b.png, ..., 3h.png (up to 8)
   - Each page supports 3 or 4 answers.
4. **Pre-Result Description**: 4.png
5. **Results**:
   - 5a.png – Result A
   - 5b.png – Result B
   - 5c.png – Result C
   - 5d.png – Result D
6. **Thank You**: 6.png

## Next Steps

- Refactor `quiz.app.js` to remove legacy Q&A buttons and ensure all navigation is via bottom buttons.
- Prepare for admin/editor app (to manage quiz text).

---

*This project is the template/operational version of the quiz app. All quiz content will eventually be managed via a separate admin/editor app for easy editing and updating.*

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
