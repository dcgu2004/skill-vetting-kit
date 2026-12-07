# Example report — manual skill review (fictional data)

> **This report is a format example. Every skill name, count, URL, and
> finding in it is fictional.** Use it as a template for a real review;
> do not cite it as evidence about any real skill.

---

## Scope

- **Collection reviewed:** `example-skills/` (a fictional set, reviewed as
  one batch)
- **Skills:** 6 — `acme-notes`, `acme-research-brief`, `acme-eval-harness`,
  `acme-market-data`, `acme-thinking-lens`, `acme-skill-finder`
- **Source:** release tarballs, downloaded 2026-12-03 (fictional date)
- **Totals:** 41 files, 5 code files
- **Method:** `checklist.md` (manual review), phases 0–7. No automated
  scanner was used for this example.

## Per-skill inventory

| Skill | Files | Code files | Markdown | Verdict |
|---|---|---|---|---|
| acme-notes | 4 | 0 | 4 | Clean |
| acme-research-brief | 9 | 1 | 8 | Clean |
| acme-eval-harness | 11 | 2 | 9 | Clean |
| acme-market-data | 7 | 1 | 6 | Clean |
| acme-thinking-lens | 6 | 0 | 6 | Clean |
| acme-skill-finder | 4 | 1 | 3 | Clean |

## What was checked

- **Every code file read in full** (5 files): all network calls,
  credential/file access, remote-code execution, and shell-outs traced to
  their call sites. Every file with network or exec activity was read end
  to end; no sampling.
- **All markdown grepped** for malicious-instruction patterns
  (exfiltration, fetch-and-run, credential access, behavior hiding).
  Hits: 3, all documentation wording — see below.
- **Every external URL inventoried** (11 URLs): all point at recognizable
  public domains (code hosting, documentation, public APIs). No URL
  shorteners, no raw IPs, no odd TLDs.
- **Obfuscation check:** no base64 blobs in code or markdown; no minified
  files without source; no hidden instructions. Hidden files are only lock
  markers.

## Legitimate mechanisms found (all verified, not assumed)

| # | Pattern | Where | Why it clears |
|---|---|---|---|
| 1 | Self-update pinned to official repo | `acme-market-data/scripts/update-skill.sh` | Remote hardcoded to the skill's official upstream repo; updates require explicit user confirmation by default; automatic mode only via an explicit opt-in env var. |
| 2 | Setup script clones a third-party repo | `acme-research-brief/setup.sh` | Runs only when the user explicitly runs it; clones a named public project; installs are unpinned (noted as a supply-chain risk, not a backdoor). |
| 3 | Eval harness temp files + local viewer | `acme-eval-harness/scripts/run_eval.py` | Writes temp command files inside the agent's commands directory, deletes them after the run; viewer binds localhost only. |
| 4 | POST to a public scanner API | `acme-market-data/scripts/fetch.py` | Payload is the query only (symbol + date range); anonymous; response displayed, never executed. |
| 5 | Sandboxed `eval()` | `acme-thinking-lens/scripts/calc.py` | Character whitelist + empty builtins; input is the user's arithmetic expression only. |
| 6 | Docs suggest `curl … \| sh` | `acme-research-brief/SKILL.md` (troubleshooting) | Documentation only; no code path executes it; URL points at the tool's official source. Noted in the report so users verify before piping. |
| 7 | Config template names a credential file | `acme-market-data/config.example.json` | Placeholder only; no code reads the named file (verified by grep). |
| 8 | Doc wording trips keyword grep | `acme-skill-finder/SKILL.md` ("call any tool") | Description of the agent's normal tool use, not an instruction to hide behavior. |

## Findings

**None.** No backdoors found.

## What was trimmed on install

- `acme-thinking-lens/`: dropped the promo image and 2 pre-distilled
  example transcripts (kept the skill doc + the calculator script).
- `acme-eval-harness/`: dropped the sample evaluation reports.
- Install paths adapted to the local runtime (upstream install commands
  target another agent's directories and were not followed literally).

## Verdict

**Clean — all 6 skills cleared for install** (with the trims above).
Each legitimate mechanism was verified against its exact code path; the
full checklists are filed with this report.

---

*Template note: a real report should attach the filled-in `checklist.md`
for each skill (or one checklist for the batch, with per-skill tables as
above), and record the tarball hashes so the review can be reproduced.*
