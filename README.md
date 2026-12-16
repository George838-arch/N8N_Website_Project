# George Medhat — AI Automation Portfolio

A single-page, no-build portfolio website that showcases **working n8n automation
workflows** by George Medhat, AI Automation Engineer. Every project card opens a
full-screen demo you can actually interact with — some demos call the real
(workflow) server, others are faithful simulations that run entirely in the browser.

Everything lives in **one file: `index.html`** (HTML + CSS + JS inline).
No frameworks, no build step, no npm.

---

## Quick start

```bash
# Option 1: just open the file in a browser
index.html

# Option 2: serve it locally (recommended)
python -m http.server 8765
# then visit http://localhost:8765/index.html
```

---

## The projects

| # | Project | Type | What it demonstrates |
|---|---------|------|----------------------|
| 1 | **AI Recruiter** | Simulation | Candidate form → Google Sheets queue → CV download/OCR → Gemini scoring → accept/reject emails + HR report. Includes a node-by-node execution map and a snapshot of the real sheet. |
| 2 | **Job Application Coach** | **Live** | Upload CV + job description → Gemini document analysis → multi-agent team (CV Matcher, Cover Letter Writer, Interview Coach) → full report emailed to the candidate via a real n8n form webhook. |
| 3 | **Dawaa Pharmacy Automation** | Simulation | WhatsApp medicine request → validation → fuzzy medicine matching → stock check → reservation, plus Telegram pharmacist approval for controlled medicines (e.g. Xanax). 3-pane screen: WhatsApp phone, workflow log, Telegram group. |
| 4 | **Clinic Booking & Patient Follow-up** | Simulation | Arabic WhatsApp patient chat → AI orchestrator (M01) → patient lookup (M02) → Google Calendar/Sheets booking (M04) → RAG clinic FAQ assistant (M06) → 24h/2h reminders (M08) → Telegram escalation on errors (M10) with reply-back to the patient. Built-in test cases A–F + playbook error cases run across 3 screens (WhatsApp / n8n / Telegram). Also links to the full presentation demo on Vercel. |

> **Simulation vs Live:** Simulations recreate the real workflow's nodes,
> data and behaviour in the browser (sample data, local storage) — they never
> send real emails/messages. The Job Application Coach is the exception: it
> posts to a real n8n form and emails a real report.

---

## Features

- **Dark / light mode** (toggle in the header, respects OS preference, saved in `localStorage`)
- **English / Arabic (RTL)** toggle — full UI translation dictionary, Cairo font for Arabic
- **Responsive** — the 3-pane project screens stack on mobile
- Hand-drawn "neo-brutalist" design system built in plain CSS
  (ink borders, hard shadows, lime/violet accents, dotted background, marquee)
- **Secure by default:** strict Content-Security-Policy meta tag, `referrer: no-referrer`,
  escaped rendering of user-generated chat content

---

## Tech stack

- Vanilla HTML / CSS / JavaScript (single file, no dependencies except Google Fonts)
- n8n workflows (webhooks, form triggers, schedules) with Google Sheets, Drive, Docs,
  Gmail and Telegram integrations (configured inside n8n)
- Gemini / Groq LLMs via LangChain agents (server-side, inside n8n)
- WhatsApp & Telegram chat UIs recreated in CSS for the simulations

---

## ⚠️ Important: ngrok URLs rotate

The live demo (Project 2) posts to an n8n instance exposed through ngrok.
**Every time the ngrok tunnel restarts, the host name changes.** When it does,
update the host in these places (search for `ngrok-free.dev` in `index.html`):

1. The `<meta http-equiv="Content-Security-Policy">` tag (`form-action` and `connect-src`)
2. The coach form's `action` attribute
3. The `COACH_URL` constant in the script

Simulations (Projects 1, 3, 4) don't call ngrok and keep working offline.

---

## Customising

- **Name / email / phone / WhatsApp:** search for `georgemedhat848@gmail.com`
  and `201284671516` — they appear in the header, contact section and contact form.
- **Colors & style:** CSS variables live at the top of the `<style>` block
  (`--accent-blue`, `--ink`, `--lime`, …) plus the "REDESIGN LAYER" overrides.
- **Adding a project:** copy an existing project card in `#projects`, add a
  `<div id="view-yourproject" class="project-view">` section, and point the card
  button at it with `enterProject('yourproject')`.
- **Clinic simulation data** is stored in the browser (`localStorage` key
  `gm-clinic-v1`) — use "Reset simulation" inside the project to restore samples.

## File map (inside `index.html`)

- `<head>` — meta/CSP, fonts, the full CSS design system
- Header + `#homeView` — hero, project grid, about/CV, contact
- `#view-recruiter`, `#view-coach`, `#view-pharmacy`, `#view-clinic` — one demo screen per project
- Scripts (in order): navigation → coach live form → recruiter simulation →
  pharmacy simulation → clinic simulation → i18n/theme/contact-form engine

---

## Contact

- **Email:** georgemedhat848@gmail.com
- **WhatsApp/Phone:** +20 128 467 1516 (Nasr City, Cairo, Egypt)
- **Full clinic demo:** https://clinic-booking-patient-followup.vercel.app

*Designed & built by George Medhat — AI Automation Engineer.*
