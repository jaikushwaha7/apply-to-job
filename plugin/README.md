# Apply to Job

Prepares a complete, honest, tailored job application up to the submit button.

Version 1.0.1 · MIT · https://github.com/jaikushwaha7/apply-to-job

## What it does

An end-to-end application assistant. Given a job posting URL or text, it captures the full posting, scores the fit with your own weights and hard gates, checks every claim against your skills record, builds an ATS-friendly CV and cover letter, drafts the screening answers, assembles a copy-paste fill-sheet, logs the application in your Obsidian job vault and sets the follow-up. All personal facts live in a private Candidate Profile in your vault, so the skill itself contains no personal data. It deliberately stops at the submit button.

## Benefits

- **Saves the slow part of every application**: Posting capture, scoring, CV, letter, screening answers and fill-sheet are prepared in one pass, so the form takes minutes instead of an hour.
- **Targets what actually gets replies**: The CV title line mirrors the posted title exactly, the heaviest ATS signal.
- **Stops bad-fit effort early**: Your hard gates (language, clearance, licensed domains) are flagged with a score before anything is built.
- **Protects credibility**: Your standing claim corrections are checked every time, so inflated claims never ship.
- **Every application is learnable**: Each one is logged with full posting text, match score and a follow-up date, so rejections can be analysed.
- **Keeps you in control**: It never submits, creates accounts, solves CAPTCHAs or types personal data into forms. You review and click.
- **Your data stays private**: All personal facts live in a Candidate Profile in your own vault, not in the plugin.
- **Pushes the biggest lever**: It asks about a referral before every submission.

## How to use it

- Here's a job posting: <URL>
- I'm applying for this role
- Prepare my application for <company>

## Requirements

- A job vault folder (e.g. Obsidian Jobs/) connected to the session, with a filled-in Jobs/Candidate Profile.md (template included; the skill offers to interview you for it)
- Your skills record, e.g. Jobs/Skills Register.md
- Web fetch or a browser for capturing postings
- Optional: the job-tracker plugin, to regenerate the dashboard

## Install (Claude Code)

```
/plugin install apply-to-job --marketplace jaikushwaha7/apply-to-job
```
