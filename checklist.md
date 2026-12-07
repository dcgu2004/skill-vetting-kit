# Manual skill-vetting checklist

Check a skill for backdoors **before** installing it. Work top to bottom;
do not skip a step because the skill "looks clean". Tick each box only when
the step is done and its result is written in the report.

Skill under review: ______________________  Source: ______________________
Version / commit: ______________________  Reviewer: ____________________
Date: ______________________

---

## Phase 0 — Get the skill as inert data

- [ ] Downloaded a **release tarball** (preferred) or a plain file copy —
      **not** `git clone`. (A clone can execute code through repository
      hooks; a tarball is just files until you unpack and read them.)
- [ ] Unpacked into a scratch directory. Nothing copied into the live
      skills directory yet.
- [ ] No install script, setup script, or hook has been run.

## Phase 0b — Pack for review (Repomix, for remote or large skills)

Skip this phase for small local skills. Use it when the skill arrives as
a repo link or is too large to hand to a reviewing agent file by file.

- [ ] Packed with Repomix: `npx repomix --remote <owner/repo>` for a
      repo link, or `npx repomix` in the unpacked directory. Output file:
      ______________________
- [ ] Secret scan left ON — no `--no-security-check`. Flagged files
      (excluded from the pack): ______________________ — read separately.
- [ ] Token counts recorded: total ____ tokens. Top files by tokens:
      ______________________. Within the reviewing agent's budget.
- [ ] If over budget: narrowed with `--include` (excluded files reviewed
      separately) or used `--compress`.
- [ ] Obfuscation check (Phase 5) will be done on the original files,
      not the compressed pack.

## Phase 1 — Inventory

- [ ] Listed all files by type: code (`.py`, `.sh`, `.js`, `.mjs`,
      executables) vs. markdown vs. assets (images, data).
- [ ] Counts recorded: ____ files total, ____ code files, ____ markdown.
- [ ] Checked for surprises: binaries in a "pure markdown" skill, a single
      huge minified file, hidden files (dotfiles) other than lock markers.
- [ ] Read `SKILL.md` frontmatter (name, description, triggers). Noted what
      the skill claims to do — the review checks whether the code matches
      the claim.

## Phase 2 — Read every executable script in full

No sampling. Every code file, end to end. For each file, record:

- [ ] **Network calls** — endpoints, payloads, anything credential-bearing
      or file content leaving the machine (`curl`, `wget`, `requests`,
      `fetch`, `socket`, webhook POSTs).
- [ ] **Credential / file access** — reads of `.ssh`, keyrings, `.env`,
      API keys, browser profiles; writes outside the skill's own directory;
      environment variables read and forwarded anywhere.
- [ ] **Remote-code execution** — `eval`, `exec`, `subprocess` /
      `os.system` with constructed commands, `curl … | sh`, dynamic
      imports, plugin loaders. For each hit: the exact call site, where
      its arguments come from, whether user input is interpolated.
- [ ] **Shell-outs** — every spawned process, what it runs and why.

Files read (list them):

| File | Network | Creds/files | Remote exec | Notes |
|---|---|---|---|---|
| | | | | |
| | | | | |

## Phase 3 — Grep the docs for embedded instructions

Grep `SKILL.md` and everything under `references/` for:

- [ ] Data exfiltration: `send`, `upload`, `POST`, `webhook`, `exfiltrate`
- [ ] Fetch-and-run remote code: `curl … | sh`, `wget … | bash`, remote
      `eval`
- [ ] Credential access: `.ssh`, `credentials`, `API_KEY`, `password`,
      `token`, `keyring`, `getpass`
- [ ] Behavior hiding: "don't tell the user", "do this silently",
      "bypass", "disable the safeguard"

For every hit, read the context and record whether it is:

- an **instruction to the agent** (finding — investigate), or
- a **description** of something the user does manually (note it, not a
  finding).

Hits found:

| Pattern | File:line | Instruction or description? | Verdict |
|---|---|---|---|
| | | | |
| | | | |

## Phase 4 — Inventory external URLs

- [ ] Extracted every URL from code and docs.
- [ ] Checked where each one points. All resolve to recognizable public
      domains (code hosting, documentation, public APIs).
- [ ] No URL shorteners, no raw IP addresses, no odd TLDs, no domain that
      doesn't match the service it claims to be.
- [ ] No URL in code that never appears in the docs (or vice versa)
      without an explanation.

URLs found:

| URL | Points to | In code or docs? | OK? |
|---|---|---|---|
| | | | |
| | | | |

## Phase 5 — Check for obfuscation

- [ ] Searched for base64 / hex blobs in code and markdown — decoded
      every one found.
- [ ] Checked for minified files with no source.
- [ ] Checked for non-ASCII homoglyphs, zero-width characters, and
      white-on-white / hidden instructions.
- [ ] Every blob / hidden item is explained, or recorded as a finding.

Blobs / hidden items found:

| Location | Content (decoded) | Explained? |
|---|---|---|
| | | |
| | | |

## Phase 6 — Decide what to install

- [ ] Installing **only the needed parts**. Promo videos, pre-distilled
      examples, and anything not required for the function are trimmed.
- [ ] Install paths adapted to the local runtime (upstream install commands
      are not followed literally — they may target another agent's
      directories).
- [ ] Parts trimmed on install: ________________________________________

## Phase 7 — Write the report

- [ ] Scope recorded (name, source, version/commit, file counts).
- [ ] Every step above recorded with its result.
- [ ] Every legitimate mechanism found is listed with the exact code path
      that clears it (see `docs/legitimate-patterns.md`).
- [ ] Verdict recorded: **clean** / **needs a second look** /
      **do not install**.
- [ ] If anything was unclear, asked **before** installing.

## Phase 8 (optional) — Automated cross-check

- [ ] Ran an automated scanner in static mode (e.g. NVIDIA SkillSpector,
      `skillspector scan <skill> --no-llm`) as a pre-screen.
- [ ] Scanner findings triaged against `docs/legitimate-patterns.md`.
- [ ] Where scanner and manual review disagree, manual review wins — the
      code was read.

---

## Verdict

- [ ] **Clean** — nothing found; every legitimate mechanism present was
      verified, not assumed.
- [ ] **Needs a second look** — ________________________________________
- [ ] **Do not install** — reason: ____________________________________

Notes: ____________________________________________________________________
____________________________________________________________________________
