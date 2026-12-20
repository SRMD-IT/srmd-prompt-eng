# The Seva Detective · Session 2

Participant page for **SRMD USA AI Training · Session 2 · Prompt & Context Engineering**.
A case file with a top tab per lab and a sticky step list on the left. Prompts and instructions are copied from the page, and the lab files are attached in claude.ai.

Live page: https://srmd-seva-detective-case-file.pages.dev/

| Tab | What participants do | Lab files |
|---|---|---|
| **Start** | Set up Claude | — |
| **Lab 0 · Warm-Up** (5 min) | Ask "How are you doing?" twice and see what context changes | `Lab0_warmup/` |
| **Lab 1 · SOP Report** (11 min) | Turn WhatsApp updates into a portal-ready SRLC report | `Lab1_sop_report/` |
| **Lab 2 · AskBot Helper** (12 min) | Build a helper that answers visitor questions only from the event brief | `Lab2_askbot/` |
| **Lab 3 · QC Skill** (19 min) | Teach Claude the QC rules once, then let it check any message or flyer | `Lab3_qc_skill/` |
| **Bonus Lab 4 · Event Plan** (at home) | Plan a 2,000-person hall from real venue files, with a floor plan you can drag | `Bonus_Lab4_event_plan/` |

Everything runs in the browser. There's no server and no tracking.

## Lab files

Simple rule: **files → attach in claude.ai**, **prompts & instructions → copy from the Case File page**.

- Download everything: [`public/Session2_Lab_Files.zip`](public/Session2_Lab_Files.zip) (also served at `/Session2_Lab_Files.zip` on the deployed site)
- Browse them: [`lab-files/Session2_Lab_Files/`](lab-files/Session2_Lab_Files/), with a step-by-step map in [`README_Step_Map.txt`](lab-files/Session2_Lab_Files/README_Step_Map.txt)
- Lab 3 includes a ready-made fallback skill, `Fallback_qc-checker.zip`, to upload in Claude → Customize → Skills

## Files

- `public/index.html`: the page (a single self-contained file)
- `public/Session2_Lab_Files.zip`: all lab files in one download
- `lab-files/Session2_Lab_Files/`: the same lab files, unzipped
- `public/`: what Cloudflare Pages serves

## Deploy

```bash
npx wrangler pages deploy public --project-name srmd-seva-detective-case-file
```

Or connect the repo in Cloudflare Pages with no build command and **Output directory:** `public`.

---
SRMD USA · AI Training · by SRMD Tech Team
