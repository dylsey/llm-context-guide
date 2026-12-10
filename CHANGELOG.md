# Changelog

All notable changes to this guide, newest first. Each entry is a one-line pointer: what changed, which file. The reasons live in the git commit message (`git log`, `git show <hash>`).

**Format:** `YYYY-MM-DD HH:MM UTC - [Tag] file(s) - what changed`

**Tags** (from [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)): `[Added]`, `[Changed]`, `[Deprecated]`, `[Removed]`, `[Fixed]`, `[Security]`.

**Reconstructed entries:** every entry that ends in a commit hash was derived from git history on 2026-12-10, not written at the time of the change. Its time is the commit's author time. File names are as they were at that commit.

---

- 2026-12-10 21:16 UTC - [Added] **CHANGELOG.md** - Changelog, backfilled from git history.
- 2026-11-08 18:47 UTC - [Added] **.gitattributes** - LF line endings, CRLF for PowerShell. (`e9fcb64`)
- 2026-10-29 22:08 UTC - [Changed] **00-TEMPLATE-README.md** - Guardrail skill example points only at `context-maintenance`, which the guide ships. (`157bea3`)
- 2026-10-29 21:40 UTC - [Changed] **README.md**, **00-TEMPLATE-README.md** - Guide rewritten for context that Claude Code loads by itself; pasting files into a chat stays as the fallback. The earlier version is tag `v1-paste-workflow`. (`12c449b`)
- 2026-10-29 21:40 UTC - [Changed] **01-TEMPLATE-quick-reference.md**, **10-TEMPLATE-domain-context.md**, **20-TEMPLATE-miscellaneous-context.md** - Trimmed to current state; placeholders written as `<NAME>`. (`12c449b`)
- 2026-10-29 21:40 UTC - [Added] **00-TEMPLATE-core-rules.md**, **global-CLAUDE.TEMPLATE.md**, **onboard-machine-playbook.TEMPLATE.md** - Templates for the core rules, global `CLAUDE.md`, and machine onboarding. (`12c449b`)
- 2026-10-29 21:40 UTC - [Added] **skills-template/README.md**, **skills-template/context-maintenance/SKILL.md**, **skills-template/example-lens/SKILL.md** - Skill conventions, a guardrail skill, and an example lens skill. (`12c449b`)
- 2026-10-29 21:40 UTC - [Added] **session-start-bearings.ps1**, **session-end-reminder.ps1**, **lint-authored-text.ps1**, **test-lint-authored-text.ps1** - Session start, session end, and Markdown lint hooks, with lint tests. (`12c449b`)
- 2026-10-29 21:40 UTC - [Removed] **02-TEMPLATE-llm-instructions.md** - Replaced by `00-TEMPLATE-core-rules.md`. (`12c449b`)
- 2026-10-24 16:15 UTC - [Changed] **00-TEMPLATE-README.md**, **01-TEMPLATE-quick-reference.md** - Status tag `ON_HOLD` renamed to `PAUSED`. (`3376fce`)
- 2026-02-01 18:24 UTC - [Fixed] **README.md** - Line break at the end of the intro. (`f41b720`)
- 2026-02-01 18:23 UTC - [Changed] **README.md** - Trailing spaces and one word removed. (`71ea0c5`)
- 2026-02-01 18:22 UTC - [Changed] **README.md** - Grammar, punctuation, and formatting. (`8208a40`)
- 2026-02-01 18:17 UTC - [Changed] **README.md** - Introduction written. (`c97274e`)
- 2026-02-01 17:42 UTC - [Added] **00-TEMPLATE-README.md**, **01-TEMPLATE-quick-reference.md**, **02-TEMPLATE-llm-instructions.md**, **10-TEMPLATE-domain-context.md**, **20-TEMPLATE-miscellaneous-context.md** - Public version of the context templates. (`4a9966f`)
- 2026-02-01 17:39 UTC - [Added] **README.md** - First README. (`64cd920`)
- 2026-02-01 17:29 UTC - [Added] **bug_report.md**, **feature_request.md** - GitHub issue templates. (`1233bf3`)
- 2026-02-01 17:25 UTC - [Removed] **template-context/** - Templates taken out during a folder restructure. (`33b51a0`)
- 2026-02-01 17:22 UTC - [Added] **template-context/** - First set of context templates. (`0e579ad`)
- 2026-01-31 20:30 UTC - [Added] **LICENSE** - Restored. (`7cb6b78`)
- 2026-01-31 20:12 UTC - [Removed] **LICENSE** - License file deleted. (`2a07125`)
- 2026-01-28 21:57 UTC - [Added] **LICENSE** - Initial commit. (`9a9d1e1`)
