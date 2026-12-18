<p align="center"><img src="assets/icon.png" width="128" alt="Apply to Job icon"></p>

<h1 align="center">Apply to Job</h1>

<p align="center"><b>Prepares a complete, honest, tailored job application up to the submit button.</b></p>

<p align="center">A plugin for Claude and Claude Code · v1.0.1 · MIT · <a href="TEST_REPORT.md">tested 2026-12-18</a></p>

## What it does

An end-to-end application assistant. Given a job posting URL or text, it captures the full posting, scores the fit with your own weights and hard gates, checks every claim against your skills record, builds an ATS-friendly CV and cover letter, drafts the screening answers, assembles a copy-paste fill-sheet, logs the application in your Obsidian job vault and sets the follow-up. All personal facts live in a private Candidate Profile in your vault, so the skill itself contains no personal data. It deliberately stops at the submit button.

## Benefits

| Benefit | Why it matters |
|---|---|
| **Saves the slow part of every application** | Posting capture, scoring, CV, letter, screening answers and fill-sheet are prepared in one pass, so the form takes minutes instead of an hour. |
| **Targets what actually gets replies** | The CV title line mirrors the posted title exactly, the heaviest ATS signal. |
| **Stops bad-fit effort early** | Your hard gates (language, clearance, licensed domains) are flagged with a score before anything is built. |
| **Protects credibility** | Your standing claim corrections are checked every time, so inflated claims never ship. |
| **Every application is learnable** | Each one is logged with full posting text, match score and a follow-up date, so rejections can be analysed. |
| **Keeps you in control** | It never submits, creates accounts, solves CAPTCHAs or types personal data into forms. You review and click. |
| **Your data stays private** | All personal facts live in a Candidate Profile in your own vault, not in the plugin. |
| **Pushes the biggest lever** | It asks about a referral before every submission. |

## How it works

1. Capture the full posting (web fetch, ATS JSON APIs for Greenhouse/Ashby/Lever/Personio, browser, or paste)
2. Score it with positive/negative weights and hard gates; report the score before building
3. Check claims against Jobs/Skills Register.md and the standing corrections
4. Build CV and cover letter (Word-compatible .doc, A4, Aptos 9.5pt, exact-title headline, 'Where I am short' section)
5. Draft the screening answers (notice, work authorisation, salary bands, languages)
6. Assemble the copy-paste fill-sheet and open the application page; stop there
7. Log Jobs/Applications/<Company> - <Role>.md with frontmatter and rebuild the tracker
8. Set follow-up to applied + 10 days, offer a reminder, ask about referrals

## How to use it

Ask in plain language, for example:

- "Here's a job posting: <URL>"
- "I'm applying for this role"
- "Prepare my application for <company>"

## Requirements

- A job vault folder (e.g. Obsidian Jobs/) connected to the session, with a filled-in Jobs/Candidate Profile.md (template included; the skill offers to interview you for it)
- Your skills record, e.g. Jobs/Skills Register.md
- Web fetch or a browser for capturing postings
- Optional: the job-tracker plugin, to regenerate the dashboard

## Install

### Claude (claude.ai and desktop app)
1. Download [`apply-to-job.plugin`](https://github.com/jaikushwaha7/apply-to-job/raw/main/dist/apply-to-job.plugin) or the skill alone, [`apply-to-job-skill.zip`](https://github.com/jaikushwaha7/apply-to-job/raw/main/dist/apply-to-job-skill.zip).
2. Open **claude.ai/plugins**, select **Add › Upload plugin**, and choose the file.
3. Turn it on. Use it from **+ › Plugins**, the `/` menu, or just ask in plain language.

On Team and Enterprise plans, uploading depends on your organization's settings; an owner can make it available to everyone under **Organization settings › Library**.

### Claude Code
```
/plugin install apply-to-job --marketplace jaikushwaha7/apply-to-job
```
On older versions: `/plugin marketplace add jaikushwaha7/apply-to-job`, then `/plugin install apply-to-job@apply-to-job`.


## Your private Candidate Profile

The skill reads `Jobs/Candidate Profile.md` in your own vault for everything personal: contact details, target themes and weights, hard gates, claim corrections, standard answers and salary bands. Start from [`references/candidate-profile-template.md`](plugin/skills/apply-to-job/references/candidate-profile-template.md), or let the skill interview you on first use. **Never commit your filled-in profile to a public repository.**

## What's in this repository

| Path | Purpose |
|---|---|
| `plugin/` | The plugin: `.claude-plugin/plugin.json`, `skills/apply-to-job/` (`SKILL.md` and its references), README, license, icon. This is the folder submitted to the Claude directory |
| `.claude-plugin/marketplace.json` | Lets Claude Code install it straight from this repo |

| `assets/icon.*` | Icon |
| `docs/documentation.html` | Documentation page |
| `dist/` | Ready-to-upload packages |
| `TEST_REPORT.md` | Validation and test results |

## License

MIT © Jai Kushwaha
