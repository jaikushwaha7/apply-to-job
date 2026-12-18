# Test report: Apply to Job

**Date:** 2026-12-18 · **Version:** 1.0.1 · **Claude Code:** 2.1.352

**Verdict:** Ready for the plugin directory · 25 passed · 0 to review · 0 failed

All checks run automatically against this repository. The install test adds this repository as a Claude Code marketplace and installs from it, in an isolated configuration; the package tests unzip `dist/` and load exactly what you download.

| Area | Check | Result | Detail |
|---|---|---|---|
| Validator | Plugin passes `claude plugin validate --profile directory` (plugin directory submission rules) | ✅ Pass | no errors, no blocking findings |
| Validator | Plugin passes `--strict` (warnings count as errors) | ✅ Pass | passed |
| Validator | Repository marketplace.json passes `--strict` | ✅ Pass | passed |
| Validator | README has the one-step Claude Code install line | ✅ Pass | present |
| Directory | Plugin folder holds only instructions, text and images (no scripts, programs or other restricted files) | ✅ Pass | 8 files: .md, .json, LICENSE, .png |
| Directory | No hooks, MCP/LSP servers, monitors, settings or inline shell (Verified-only features) | ✅ Pass | none |
| Manifest | plugin.json: name, version, description, author, license, homepage, repository | ✅ Pass | apply-to-job 1.0.1 · MIT |
| Manifest | marketplace.json lists the plugin with the same version | ✅ Pass | source ./plugin |
| Skills | `apply-to-job`: skill-creator validator (frontmatter, name, description) | ✅ Pass | Skill is valid! |
| Skills | `apply-to-job`: every bundled file it names exists | ✅ Pass | references/candidate-profile-template.md, references/document-format.md, references/scoring.md |
| Install | Claude Code: `marketplace add` this repo, then `plugin install` succeeds and every skill loads | ✅ Pass | 1 skill(s), always-on cost ~105 tok |
| Install | No hooks or servers loaded (instructions only) | ✅ Pass | Hooks (0), MCP servers (0) |
| Package | `dist/apply-to-job.plugin` opens, every CRC checks | ✅ Pass | 8 files, 33 KB |
| Package | Package matches the repository's plugin files byte for byte | ✅ Pass | identical (SHA-256) |
| Package | The downloaded package loads in Claude Code | ✅ Pass | 1 skill(s) |
| Package | The downloaded package passes the directory profile | ✅ Pass | passed |
| Package | `dist/apply-to-job-skill.zip` has `apply-to-job/SKILL.md` at the top (skill upload format) | ✅ Pass | 4 files |
| Privacy | No personal data in any published file (salary, contact details, personal stats, private paths, employer history) | ✅ Pass | clean |
| Privacy | No personal data inside `apply-to-job.plugin` | ✅ Pass | clean |
| Privacy | No personal data inside `apply-to-job-skill.zip` | ✅ Pass | clean |
| Assets | assets/icon.png is a 512×512 PNG (icon.svg alongside) | ✅ Pass | 512×512 |
| Docs | Every relative link and image in README.md resolves | ✅ Pass | 2 links |
| Docs | Every download link in README.md points to a file in this repo | ✅ Pass | 2 download links |
| Docs | docs/documentation.html is complete (benefits, install, requirements, privacy) and its icon resolves | ✅ Pass | 8 benefits |
| Docs | README.md and LICENSE present in the plugin root (directory requirement) | ✅ Pass |  |

## Not covered here

- A live end-to-end run needs your own accounts and folders (Gmail, an Obsidian vault, job sites). Try one real request after installing.
- The plugin directory runs its own safety scan and policy review when you submit.
