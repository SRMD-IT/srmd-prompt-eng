# 🔍 The Seva Detective · Session 2 · Prompt & Context Engineering

**SRMD USA AI Training · Session 2 · Prompt & Context Engineering**

Hands-on labs that teach one habit: **give Claude the right context, and it does the right work.**
Participants follow a "case file" web page, copy prompts from it, and attach the lab files in [claude.ai](https://claude.ai).

<p>
  <a href="https://srmd-seva-detective-case-file.pages.dev/"><b>▶ Open the Case File page</b></a>
  &nbsp;·&nbsp;
  <a href="public/Session2_Lab_Files.zip"><b>⬇ Download all lab files (.zip)</b></a>
  &nbsp;·&nbsp;
  <a href="skill/qc-checker.zip"><b>🧩 Get the qc-checker skill</b></a>
</p>

---

## 📋 The labs

| # | Lab | Time | What you do | Attach these files |
|:-:|---|:-:|---|---|
| 0 | **Warm-Up** | 5 min | Ask *"How are you doing?"* twice and see how context changes the answer | `Bapa_Visit_Note.txt` |
| 1 | **SOP Report** | 11 min | Turn WhatsApp updates into a portal-ready SRLC report | `SRLC_Mini_Reporting_SOP.md` |
| 2 | **AskBot Helper** | 12 min | Build a helper that answers visitor questions *only* from the event brief | `Joyous_July_2026_Master_Event_Brief.docx`<br>`SRMD_Names_Card.txt` |
| 3 | **QC Skill** ⭐ | 19 min | Teach Claude your QC rules once, then let it check any message or flyer | See [Lab 3 below](#-lab-3--the-qc-checker-skill) |
| 4 | **Event Plan** *(bonus)* | at home | Plan a 2,000-person hall from real venue files, with a floor plan you can drag | `Event_Hall_Floorplan.jpg`<br>`Venue_Guide_Extract.pdf` |

> **Simple rule:** 📎 files → *attach* in claude.ai  ·  📝 prompts & instructions → *copy* from the Case File page

---

## 🧩 Lab 3 · The `qc-checker` skill

A Claude **Skill** that reviews any SRMD announcement, email, WhatsApp message, slide or flyer **before it is sent**.
Participants build it themselves in Lab 3, and a ready-made copy is here as a fallback.

**What it checks**

| Area | Examples |
|---|---|
| 🙏 **Sacred names & voice** | *Pujya Gurudevshri Rakeshji* on first mention, never "Rakeshji" alone · *Param Krupalu Dev* spelling · capitalized He / His / Him · no "Master" or "Mystic" · warm tone, "Jai Prabhu!" … "In Seva," · US spelling |
| 📅 **Dates, times & venues** | Format `Fri, Jul 3 / 9:00 am - 10:00 am` · day of week matches the date · matches the approved schedule · known venue typos |
| 🖼️ **Flyers, images & links** | Sacred portraits never cropped or overlapped by text, logos or QR codes · no AI-generated sacred images · every link and QR code verified |
| 🔒 **Privacy** | No personal phone numbers or emails in public announcements |

**How it answers:** ❌ flags each issue with the rule in plain English → suggests the fix → gives the fully corrected version. It always ends with *"A sevak approves before this is sent."*

**Install it**
1. Download [`skill/qc-checker.zip`](skill/qc-checker.zip)
2. In Claude, go to **Customize → Skills** and upload the zip
3. Attach a draft or flyer in a new chat and ask Claude to check it

📄 Read the full rules: [`skill/qc-checker/SKILL.md`](skill/qc-checker/SKILL.md)

**Lab 3 files** (in [`lab-files/Lab3_qc_skill`](lab-files/Lab3_qc_skill/))

| Step | Attach | Why |
|:-:|---|---|
| 1 | `Shibir_Info.pdf` · `QC_Handwritten_Note.jpg` · `SRMD_Branding_Notes.docx` | The source rules Claude turns into the skill |
| 3a | `Approved_Event_Schedule.xlsx` | Test in a fresh chat *without* naming the skill, to see it trigger on its own |
| 4 | `Practice_Event_Flyer.jpg` | The flyer check |

> ⚠️ This is a **practice** skill built for training. Always check its output against official SRMD communication guidelines.

---

## 📁 What's in this repo

```
srmd-prompt-eng/
├── public/                         ← what Cloudflare Pages serves
│   ├── index.html                  the Case File page (one self-contained file)
│   ├── Session2_Lab_Files.zip      all lab files in one download
│   └── _headers
├── skill/
│   ├── qc-checker/SKILL.md         the QC skill, readable on GitHub
│   └── qc-checker.zip              the same skill, ready to upload to Claude
└── lab-files/                      the lab files, unzipped
    ├── README_Step_Map.txt         which file goes in which step
    ├── Lab0_warmup/
    ├── Lab1_sop_report/
    ├── Lab2_askbot/
    ├── Lab3_qc_skill/
    └── Bonus_Lab4_event_plan/
```

Everything runs in the browser. There's no server and no tracking.

## 🚀 Deploy

```bash
npx wrangler pages deploy public --project-name srmd-seva-detective-case-file
```

Or connect this repo in Cloudflare Pages with **no build command** and **Output directory:** `public`.

---

<sub>SRMD USA · AI Training · by SRMD Tech Team · Session 3 → <a href="https://github.com/SwapnilDreams100/srmd-research-lab">The Research Lab</a></sub>
