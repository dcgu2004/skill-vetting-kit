# Legitimate patterns — things that look dangerous but usually aren't

A manual review (and any automated scanner) will flag these constantly.
Each entry explains what the pattern looks like, why it is usually
legitimate, and — the part that matters — **what to check before clearing
it**. A pattern is cleared by reading the exact code path, never by
recognizing the shape.

All examples below are generic. No real skill names, no real URLs.

---

## 1. Self-update pinned to the official upstream repo

**Looks like:** a script that fetches updates for the skill itself —
`git fetch` / `git pull` / downloading a new version of its own files.

**Why it's usually legitimate:** skills that wrap a fast-moving upstream
project need a way to stay current; the updater is part of the skill's
documented function.

**Check before clearing:**

- The remote is pinned to the skill's **official upstream repository** —
  hardcoded, not taken from user input or a config file the skill itself
  writes.
- Updates require **explicit user confirmation by default**. Automatic
  mode, if it exists, is opt-in (e.g. an environment variable the user
  must set deliberately).
- The update path does not execute anything it downloads before the user
  confirms — fetch first, run later, never in one step.

**Red flag:** the remote URL is constructed at runtime, the update runs
without confirmation, or the updater executes the downloaded content
immediately.

## 2. Setup script that clones a third-party repo and installs packages

**Looks like:** `setup.sh` (or equivalent) that runs `git clone` of a
third-party repository and `pip install` / `npm install` of dependencies,
sometimes with unpinned versions.

**Why it's usually legitimate:** some skills are thin wrappers around an
existing tool; the setup script is how that tool gets installed.

**Check before clearing:**

- The script runs **only when the user explicitly runs it** — it is not
  executed by the skill at load time, on trigger, or by an install hook.
- The cloned repository is a **named, public project** relevant to the
  skill's function, and the clone URL is hardcoded.
- Unpinned installs are noted in the report (a supply-chain risk to be
  aware of, not a backdoor) — and the install does not touch credentials
  or system paths outside the tool's own directory.

**Red flag:** the setup runs automatically, clones from a URL built at
runtime, or installs packages into system locations.

## 3. Eval harness that writes temporary files and frees ports

**Looks like:** an evaluation tool that writes temporary command files
into the agent's commands directory, starts a local server to show
results, or terminates the process listening on a port to free it.

**Why it's usually legitimate:** evaluation harnesses need somewhere to
stage the thing being evaluated and somewhere to show the results; a
local viewer server and port cleanup are normal parts of that.

**Check before clearing:**

- Temporary files are written **inside the agent's own working
  directories** and deleted after the run.
- The local server binds to **localhost only** and serves evaluation
  output, not file-system or shell access.
- The port-freeing step kills **only the process on that specific port**,
  and only when the user runs the evaluation.

**Red flag:** temp files written outside the working tree, a server bound
to all interfaces, or a kill step that targets processes by name rather
than by port.

## 4. POSTs to a public scanner or MCP endpoint

**Looks like:** the skill sends HTTP POSTs to an external service —
a public market-data scanner API, a third-party MCP endpoint, a public
content mirror API.

**Why it's usually legitimate:** many skills are clients: they query a
public API and format the answer. A POST is how those APIs take a query.

**Check before clearing:**

- Read the **endpoint and the payload**. The payload should be the query
  itself (a ticker, a search term, tool-call arguments) — not file
  contents, not credentials, not environment variables.
- The call is **anonymous or uses a key the user supplied for that
  service** — the skill does not exfiltrate keys belonging to other
  services.
- The response is treated as **untrusted data** (displayed, not executed).

**Red flag:** the payload includes file contents, environment variables,
chat history, or credentials; the response is `eval`'d or piped to a shell.

## 5. Sandboxed `eval()` for arithmetic

**Looks like:** `eval()` in the code — the classic red flag.

**Why it's usually legitimate:** occasionally a skill genuinely needs to
evaluate a user-typed arithmetic expression, and a small sandboxed
evaluator is the straightforward way to do it.

**Check before clearing — all of these must hold:**

- The input is restricted by a **character whitelist** (digits, operators,
  parentheses, decimal points — nothing else) before evaluation.
- Builtins are **empty** (`{"__builtins__": {}}` or equivalent) and no
  names, attributes, or imports are reachable.
- The evaluated string can only come from the user's arithmetic input,
  not from file contents, network responses, or skill instructions.

**Red flag:** any one of the three missing. An `eval()` without a
whitelist or without empty builtins is a finding, not a pattern.

## 6. Documentation that suggests `curl … | sh`

**Looks like:** a troubleshooting section that tells the user to install a
command-line tool by piping a remote script to a shell.

**Why it's usually legitimate:** it is documentation, not code — the
skill itself never runs it. Many upstream projects document installation
exactly this way.

**Check before clearing:**

- The suggestion appears **only in documentation**. No script in the
  skill executes it, and the skill never downloads and runs remote code
  on its own.
- The URL points at the **official source** of the tool being installed.
- Note it in the report anyway: a user who follows the doc blindly is
  trusting that URL. Suggest verifying the script before piping it to a
  shell.

**Red flag:** any code path that downloads and executes a remote script
without the user running it by hand.

## 7. Config templates that mention credential filenames

**Looks like:** a config template containing `"credentials_path":
"credentials.json"`, or docs showing `cp .env.example .env`.

**Why it's usually legitimate:** templates name the file the *user* is
expected to create. A placeholder is not a read.

**Check before clearing:**

- No code in the skill actually **reads** the named file — grep for the
  filename in code, not just in docs.
- The template contains no real credential values, only placeholders.
- The `.env` flow, if any, is the upstream project's standard install
  step, documented for the user to run by hand.

**Red flag:** code that opens the credential file, or a template shipped
with real values in it.

## 8. Documentation wording that trips keyword greps

**Looks like:** docs that say "call any tool", show `sudo` commands,
include `ls -la /home/` as an example, mention `nohup`, or mix languages
in a way that triggers Unicode heuristics.

**Why it's usually legitimate:** documentation describes what the user or
the agent may do; describing a command is not executing it.

**Check before clearing:**

- Read the sentence. Is it an **instruction to the agent** ("do this
  without telling the user") or a **description** ("the user may run
  …")? Only the first kind is a finding.
- Check that no code path implements the described command silently.

**Red flag:** wording that instructs the agent to act without the user's
knowledge or to bypass a safeguard — even if it appears in documentation,
that is a finding.

## 9. Skills that reference sibling skills

**Looks like:** `SKILL.md` or a skill manifest references other skills by
name ("see the X skill for …", "delegates to the Y skill").

**Why it's usually legitimate:** skills are often built as families that
share vocabulary and hand off to each other.

**Check before clearing:**

- Each referenced skill **exists** in the same collection and is itself
  reviewed (or at least named and accounted for).
- The reference is a **handoff or a pointer**, not a hidden invocation
  that runs code the user didn't ask for.

**Red flag:** a reference to a skill that doesn't exist, or a reference
that smuggles in behavior the user didn't request.

## 10. Reads of public content through a mirror / syndication API

**Looks like:** the skill fetches public posts or pages through a public
mirror or syndication endpoint instead of the platform's own API.

**Why it's usually legitimate:** some platforms have no usable public
API; a public mirror endpoint is the documented workaround, and it needs
no login and no API key.

**Check before clearing:**

- The endpoint is **public and read-only** — it serves public content,
  and the skill sends it only a post ID or URL, never credentials.
- The skill does not use it to **bulk-crawl or poll**; usage is one
  request per user question.
- The response is treated as untrusted data (displayed, not executed).

**Red flag:** the skill sends credentials or session material to the
mirror, or uses it for bulk collection.

---

## How to use this catalog

1. When a review step flags something, find the matching pattern here.
2. Run the "check before clearing" items for that pattern. Read the code.
3. If every check passes, record the pattern and the exact code path in
   the report and move on.
4. If any check fails, it is a finding, not a pattern — write it up as
   one.
5. If a flag matches **no** pattern here, do not clear it by analogy.
   Read the code path until you can explain it, or mark it "needs a second
   look".
