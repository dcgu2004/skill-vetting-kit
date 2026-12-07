# skill-vetting-kit

**A manual method for vetting AI agent skills for backdoors before you install them.**

Agent skills are installed with one command and then trusted implicitly — the
`SKILL.md`, its trigger phrases, and its helper scripts run inside your agent
with your files, your credentials, and your network. This kit is a
human-readable, repeatable review method: a checklist, an installable skill,
a catalog of legitimate-but-scary-looking patterns, and an example report.

English first; 中文段落在后半部分。

---

## Why bother

Skills have become an unaudited software supply chain. In the research
dataset behind a recent open-source skill scanner (a 31,132-skill subset),
**26.1% of skills contained vulnerabilities and 5.2% showed likely
malicious intent**. Independent studies have put the bad-skill rate even
higher. Most skills are fine — but "most" is not a security policy, and
the cost of checking one skill by hand is about fifteen minutes.

The scanner is not the method. An automated scanner gives you a score; a
score is not a verdict. This kit is the manual review that turns a score —
or no score at all — into a defensible install / don't-install decision.

## What is in this repo

| File | What it is |
|---|---|
| `SKILL.md` | The method as an installable agent skill. Drop it into your skills directory and invoke it whenever a new skill arrives. |
| `checklist.md` | The full manual checklist, step by step, with checkboxes. The core of the kit. |
| `docs/legitimate-patterns.md` | A catalog of patterns that look dangerous but are legitimate — so you don't burn an afternoon re-investigating the same `subprocess` call, and so you know exactly what to check before clearing each one. |
| `docs/example-report.md` | An anonymized example report in the format a completed review should produce. All skill names, counts, and findings in it are fictional. |
| `LICENSE` | MIT. |

## Quick start

1. **Get the skill as inert data, not as a live install.** Prefer a release
   tarball over `git clone`: a clone can execute code through repository
   hooks; a tarball is just files until you unpack and read them.
2. **Work through `checklist.md`.** Inventory the files, read every
   executable script in full, grep the docs for embedded instructions,
   inventory the external URLs, check for obfuscation. For a large skill,
   or one that arrives as a repo link, pack it first with Repomix — see
   `SKILL.md` §1b (secret scan on, token counts, compress if over
   budget).
3. **Install only the parts you need.** Trim promo material and
   pre-distilled examples; they add attack surface and nothing else.
4. **Write the report.** Record what you checked, what you found, and the
   verdict — even when the verdict is "clean". See
   `docs/example-report.md` for the format.
5. **If anything is unclear, ask before installing.** A skill you haven't
   cleared is a skill you haven't installed.

## The review in one paragraph

List every file by type. Read every executable script end to end — network
calls, credential and file access, remote-code execution, shell-outs. Grep
`SKILL.md` and its references for embedded instructions that would make the
agent exfiltrate data, fetch and run remote code, or touch credentials,
`.ssh`, or API keys. Inventory every external URL and check where it points.
Look for obfuscated content: base64 blobs, hidden instructions, homoglyphs.
Then decide: install the needed parts only, and report what you checked and
what you found.

## How to read a verdict

- **Clean** — nothing found; the legitimate mechanisms present are all in
  `docs/legitimate-patterns.md` and each one was verified, not assumed.
- **Needs a second look** — something matches a dangerous pattern but might
  be legitimate. Read the exact code path. If you cannot explain what the
  code does and why, do not install it.
- **Do not install** — any of: data exfiltration, fetch-and-run of remote
  code, credential access with no legitimate purpose, obfuscated payloads,
  instructions that tell the agent to hide its own behavior.

## Optional automation

[NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) (Apache 2.0)
can be used as an automated pre-screen — run it in static mode
(`--no-llm`) before the manual review. The research numbers cited above
come from its published dataset. Treat its score as a triage signal,
not a verdict: it flags conservatively, and only the manual checklist can
clear a skill. The false-positive patterns it produces most often are
documented in `docs/legitimate-patterns.md`.

[Repomix](https://github.com/yamadashy/repomix) (MIT) packs a repo into a
single AI-friendly file, with per-file token counts and a built-in secret
scan. Use it to pack a large or remote skill for review:
`npx repomix --remote <owner/repo>`. Keep the secret scan on, and do the
obfuscation check on the original files, not a compressed pack — see
`SKILL.md` §1b.

---

## 中文

### 这是什么

一套手工审查 AI agent skill 是否有后门的方法：审查清单、可安装的 skill、
合法机制目录、一份示例报告。skill 一条命令就装上了，装完就默认信任它——
它的 `SKILL.md`、触发词和配套脚本在你的 agent 里跑，能碰你的文件、凭证和
网络。装之前花十五分钟查一遍，是最便宜的安全措施。

### 为什么需要

一项开源 skill 扫描器背后的研究数据（31,132 个 skill 的抽查子集）：
**26.1% 的 skill 含有漏洞，5.2% 疑似恶意**。大多数 skill 是干净的，但
"大多数"不是安全策略。扫描器给的是分数，分数不是结论；这套手工方法才
是能让你放心装、或坚决不装的依据。

### 快速上手

1. **先拿到"惰性"的文件，而不是直接安装。** 优先下载 release tarball，
   不要 `git clone`：clone 可能通过仓库 hooks 执行代码，tarball 解压前只
   是文件。
2. **按 `checklist.md` 走一遍。** 清点文件、全文读完每个可执行脚本、
   grep 文档里的嵌入式指令、清点外部 URL、查混淆内容。skill 很大、或是
   以 repo 链接形式来的，先用 Repomix 打包——见 `SKILL.md` §1b（密钥
   扫描开着、看 token 数、超了再压缩）。
3. **只装需要的部分。** 宣传材料和预制示例都去掉，只留功能。
4. **写一份报告。** 查了什么、发现了什么、结论是什么——即使结论是
   "干净"也要留记录。格式见 `docs/example-report.md`。
5. **有不清楚的地方，先问再装。** 没查清的 skill 就是没装的 skill。

### 结论怎么读

- **干净**——什么都没发现；出现的合法机制都在
  `docs/legitimate-patterns.md` 里，且每一条都是核实过、不是想当然。
- **需要再看一眼**——命中了危险模式但可能是合法的。去读具体的代码
  路径；如果你讲不清这段代码是干什么的、为什么要这么写，就别装。
- **不要装**——出现以下任何一条：外泄数据、拉取并执行远程代码、无正当
  目的的凭证访问、混淆过的 payload、教 agent 隐藏自己行为的指令。

### 可选的自动化补充

上文提到的扫描器可以当自动化初筛，静态模式（`--no-llm`）跑一遍。分数只作分流信号、不作结论：
它打分偏保守，真正能放行的只有手工清单。

[Repomix](https://github.com/yamadashy/repomix)（MIT）能把一个 repo 打成单个 AI 友好的文件，
带逐文件 token 数和内置密钥扫描。skill 很大、或是 repo 链接来的，先用它打包再审：
`npx repomix --remote <owner/repo>`。密钥扫描保持开启，混淆检查做在原始文件上、不要做在
压缩过的包上——见 `SKILL.md` §1b。

## License

MIT — see `LICENSE`.
