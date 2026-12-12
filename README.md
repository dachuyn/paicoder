# pAiCoder — your own AI engineering team, on your Mac

> **Free 30-day evaluation** · Hand off whole projects — or code alongside · **Bring your own models**: Claude · Grok · GPT · Meta Muse Spark · Ollama · **any LLM you host yourself**

pAiCoder gives you **autonomous engineers you can hand a project to**, and **a manager, Aria**, who takes
your biggest idea, splits it into components, sends them to the engineers and assembles the result. You
watch and steer all of it from **one page, the Command Center**. Hand it **everything you have** (a written
brief, architecture diagrams, screenshots, several files at once) and it designs from all of it together,
asking you to clarify where needed. You approve every plan before a line is written, and a deterministic
audit checks every deployment before it starts.

The same engine is also a **spec-first coding assistant in your editor**: ghost-text completion,
`design` → `implement`, twelve language stacks, deployment to four clouds, hosting open-source LLMs,
and SystemVerilog.

**Why teams choose it**

- **Your models, your data.** Point any role at an LLM you run yourself (Ollama, vLLM, LM Studio, or one
  pAiCoder deploys for you) and your code never has to leave your network. You can also mix: a frontier
  model to plan and your own model to code.
- **Design from everything you have.** Several files at once (a brief, diagrams, screenshots) become one
  `SPEC.md`. You can clarify or add files at any review, and nothing is built until you accept it.
- **A team, not a chatbot.** Start with Ada, and add engineers whenever you need more hands, from the
  Command Center. Each works in parallel with her own panel, project folder and inbox. Aria keeps them
  busy and tells you when something needs you.
- **Secure by default.** The AI's commands run inside macOS's sandbox. Risky commands always ask you
  first, every project has a spending limit, and one button stops every agent.
- **Cost-effective code generation.** A reviewed spec up front, a compact view of the project and prompt
  caching on Claude keep each build lean. Per-project cost accounting and a budget show exactly what
  you spend.

---

## 🚀 Get started in three steps

### 1 · Install

In VS Code: **Extensions** (`Cmd+Shift+X`) → search **pAiCoder** → **Install**. Then `Cmd+Shift+P` →
**pAiCoder: Download / Update Binary** (if it didn't run by itself; the same command updates it later).

### 2 · Choose your models — start with your own LLM, if you have one

**Have a self-hosted LLM?** (Ollama on your Mac, vLLM or LM Studio on a server, or one you deployed with
`llm-deploy`.) Assign it first:

- **VS Code:** `Cmd+Shift+P` → **pAiCoder: Assign Self-Hosted LLM** (also in the pAiCoder status-bar menu).
- **Terminal UI (TUI):** **Settings** (`s`) → **LLM Roles** → **Self-Hosted LLMs** → **＋ Add**.
- **Any REPL:** `llm-assign`, or in one line, `llm-assign http://localhost:11434/v1 --role CODER`.

Enter the server's address, press **Test**, pick a served model and tick the roles it should play:
**PLANNER** (designs and plans), **CODER** (writes the code), **AUDITOR** (reviews), **AUTO_AUDITOR**
(checks each change). Save, and it is in use. Several roles can share one model, and **Edit** / **Remove**
are on the same page.

**Using cloud models?** `Cmd+Shift+P` → **pAiCoder: Setup — Configure API Keys & Roles** → paste an
Anthropic, xAI, OpenAI or Meta key and choose a provider for each role. Keys stay on your Mac and go only
to the provider you chose.

> **A strong default:** PLANNER on a frontier model (Claude), CODER on your own model or GPT. Planning
> quality matters most; coding is where a private, free model pays off.

### 3 · Open the Command Center

Open the pAiCoder panel (`Cmd+Shift+P` → **pAiCoder: Open Panel (REPL / Chat)**) and type:

```
command-center
```

One page shows **your whole team and all its projects**: Aria, every engineer, what each is building,
and what is waiting for you. On a fresh install it also starts Aria and a first engineer, Ada. Need
more hands? Create and start more engineers right there, and open any engineer's panel in one click.
Then **Upload Design** (a written brief, diagrams, screenshots, as many files as you have) or
describe your idea to Aria. She plans it, you approve, and the team builds it.

That's it. The rest of this page is reference.

---

## 🛰️ The Command Center — one page for the whole team

A token-protected page on `127.0.0.1` that you drive the team from, not just watch:

- **Aria's plan**, rendered live: the portfolio `SPEC.md`, her activity log, and **Proceed / Pause /
  Resume / Cancel**.
- **The team:** recruited and free engineers with live status. **Create** a new engineer whenever you
  need one, switch any engineer **on or off**, **recruit** her into Aria's team or **dismiss** her,
  and **open her panel** in one click. No commands needed.
- **The component interconnect** Aria planned, each component colored by delivery state (pending → queued →
  building → done), with the protocols on its edges. Drag components to untangle it.
- **Needs you**, the assembled **project tree**, and an **activity timeline**.
- **Upload Design** to start a project from one or more files, or **Change Design** to reshape the plan
  while it is in review.
- Copy the **TUI** command for any project.
- **⛔ STOP ALL AGENTS** stops Aria and every engineer after you confirm. Each gets a normal stop
  first, so a deploy in progress can finish its step, and is then force-stopped if still running. The
  page waits until every one has actually stopped and says so. If any is still running after five
  minutes, it names them; `engineer-stop all` and `manager-stop` are the fallback.

---

## 📐 Design from everything you have

Real projects start as a pile of material: a written brief, an architecture diagram, a few screenshots
of a UI. pAiCoder reads **all of it together** (text and images, mixed, in the order you give) and
writes **one** `SPEC.md` from it.

- **Anywhere you start:** Upload Design on the Command Center or a panel; select several files in the
  Explorer (`Cmd`-click) and right-click one → **Load Design from this File**;
  `load-design brief.md arch.png flow.png` in the panel; or attach the files to a `/new-project(<name>)`
  email.
- **Clarify until it is right.** Every SPEC comes to you for review. Approve it, or answer in words and
  attach more files (📎) to clarify, and the SPEC is revised. Nothing is built until you approve.
- **Checked first.** Every file is checked before anything is read. If one can't be used, nothing is
  loaded, and every problem is listed so you can fix them in one go. Up to 10 files: text (`.txt`, `.md`)
  up to 100,000 characters each and 200,000 in all, images (PNG, JPEG, GIF, WebP) up to 5 MB each, and
  PDF where your build enables it.

---

## 🤖 The autonomous team

### Engineers — hand off the build

An engineer takes a project end to end: `design` → your review → `implement` → `audit` → `fix-audit`,
then packages the result. She works in her own folder, on her own port, with her own panel.
**She writes code and never runs it.** Her automated passes read and write files only; the linters you
have installed check her work.

```
engineer-deploy           start the default engineer, Ada (prints her panel URL)
engineer-deploy Ozo       start another, named engineer; `engineer-deploy all` starts every one
engineer-design <name>    her name, project folder, email, schedule
engineer-status           who is running, and their panel URLs
engineer-stop <name>      stop one; `engineer-stop all` stops every one
```

**Two engineers is the sweet spot.** They share your providers' quota, so to let them run at full speed,
give one a different model from her panel: `/engineer-coder meta`, `/engineer-planner openai`. That lasts
until she restarts.

### Aria, the manager — one idea, a whole system

Aria splits a big project into components by tech stack, writes a portfolio `SPEC.md` for your
approval, sends each piece to a free engineer (queuing the rest), collects the artifacts, then
assembles and audits the whole tree. Each engineer's own `SPEC.md` also comes to you for review.

```
manager-deploy            start Aria (prints her panel URL)
manager-recruit all       adopt the engineers that are running
manager-status            what she is doing
manager-design            reconfigure her (not needed to start)
manager-stop              stop her
```

In her panel, `/manager-planner anthropic` changes the model she plans with, until she restarts.
**`/help`** in any panel (Aria's or an engineer's) lists everything it accepts.

**Start big projects with Aria, small ones with an engineer.** An engineer plans one SPEC in a single
pass; Aria splits first, so each engineer gets a piece she can hold in her head.

### Work from your inbox

Ada and Aria can each have their own mailbox. Put the command in the **subject**, as
`/<command>(<argument>)`: for example `/new-project(url-shortener)` with the description in the body
(attach design files if you have them), `/status()` or `/zip-project()`. Project names are lowercase
letters, digits, `-` and `_`, up to 60 characters. They reply with progress and
artifacts, so you can start a project from your phone. Setup is under
[Configure email](#-configure-email).

---

## 🛡️ Security — on by default

pAiCoder assumes that a project's files, a web page or an email could carry instructions meant for the
AI. So the AI's reach is limited by default:

- **The macOS sandbox is on by default.** Every command the AI runs (`run_bash`, `run_python`,
  `run_tests`), and everything those commands start, runs inside Apple's kernel-enforced sandbox:
  - **writes** are allowed only in the project, temporary folders and package caches;
  - **your secrets** (`~/.ssh`, cloud credentials, keychains, pAiCoder's own `.env` files and
    tokens) can be neither read nor written.

  Every refusal is logged to `~/.paicoder/logs/sandbox.log`. `sandbox-test` shows that it works on
  your Mac, and `disable-sandbox` / `enable-sandbox` switch it for the session.
- **Without the sandbox, the built-in protections still apply.** If macOS rejects the sandbox's rules,
  pAiCoder turns it off for that session with a warning. These stay on either way:
  - **risky commands always ask first**, even with auto-approve on: anything touching credentials,
    `curl … | sh`, deleting outside the project, `sudo` and system settings. No is the default;
  - the AI works **inside your project folder only**, and never inside pAiCoder's home (where your keys
    live);
  - **your provider keys are removed** from every command it runs;
  - **web access is off** unless you turn it on (`enable-web`), and then only official documentation
    sites can be fetched;
  - **autonomous engineers never run code**, only read and write files;
  - **email commands are checked** against the sender's mail authentication;
  - **every project has a budget** (`project-budget`, $100 by default) checked before every model call;
  - **⛔ STOP ALL AGENTS** on the Command Center stops the whole team at once.

---

## 🧠 Models

**Built in:** Anthropic Claude · xAI Grok · OpenAI GPT · Meta Muse Spark · Ollama (local). Each role
(PLANNER, CODER, AUDITOR, AUTO_AUDITOR) can use a different one; `llm` shows what each role uses now.
To use another model for one command, name it in parentheses: `audit(claude)`, `implement(xai)`.

**Self-hosted LLMs.** Any OpenAI-compatible server can be added with **Assign Self-Hosted LLM** (VS Code),
**Settings → Self-Hosted LLMs** (TUI) or `llm-assign`. pAiCoder asks the server which models it serves,
asks for a key only if the server needs one, and never sends your other providers' keys to it.
`llm-providers` lists them; `llm-unassign` removes one and puts its roles back to their defaults.

**Local and private.** With Ollama, `muse-glimmer` (Meta's open agentic model; `muse-glimmer:30b-mlx` on
Apple Silicon) also reads images, so even `load-design` from a diagram never leaves your Mac.

**Host your own, in your cloud.** `llm-design` → `llm-build` → `llm-deploy` recommends an open-weight
model, sizes the GPUs from its weights plus the KV-cache room your users need (within 90% of each GPU's
memory, with a 32K context by default, 64K for RAG and coding) and generates the infrastructure. It shows the estimated monthly
cost and asks before creating anything billable. Then `llm-assign` finds it and puts it to work, and
`llm-destroy` takes it down. You can deploy to:

- **a GPU VM** (Terraform): AWS · Azure · Google Cloud · Oracle Cloud · DigitalOcean · Nebius · Vultr ·
  Scaleway · Lambda Cloud · Crusoe · Hyperstack · CoreWeave;
- **managed Kubernetes**: AWS EKS · Google GKE · Azure AKS · Oracle OKE · DigitalOcean DOKS · CoreWeave CKS.

Every deployment exposes an OpenAI-compatible `/v1` endpoint.

---

## 🧰 The coding assistant — when you drive

Open the pAiCoder panel and chat, or type commands. It reads your workspace, edits files and runs
commands, asking first before changing a file or running a command (`Cmd+Shift+P` → **Toggle
Auto-Approve** if you would rather it proceed; risky commands still ask).

| You want to… | Do this |
|---|---|
| ✍️ **Write code faster** | Write a docstring, press **Tab** to accept the ghost-text implementation |
| 🧱 **Build from an idea** | `design a REST API for a todo app with auth` → review **SPEC.md** → `implement` |
| 📄 **Build from files** | Right-click a brief or diagram (or select several) → **pAiCoder: Load Design from this File** |
| ☁️ **Deploy to the cloud** | Load a diagram → review → `aws-deploy` · `azure-deploy` · `google-deploy` · `oracle-deploy` |
| 🔍 **Check quality** | `audit` · `security` · `refactor`, each with a one-step fix (`fix-audit`, `fix-security`) |
| 🔧 **Design hardware** | `verilog-design` → review → `verilog-build` (synthesizable SystemVerilog + testbench) |

**Twelve stacks, chosen for you or by you:** Python · Swift/SwiftUI · TypeScript · React · C#/.NET ·
Java/Spring Boot · Go · Rust · C++ · Kotlin · Scala · F#. Each comes as a production-shaped project:
a feature-based layout, idiomatic tests in that language's framework, and a `DEPLOYMENT.md`.
pAiCoder tells you which stack it chose. Name one and it uses yours.

**Completion.** Ghost text as you type, in any language: **Tab** or **Alt+\\** accepts, and
**Cmd+Enter** implements the docstring at the cursor. It uses your CODER by default; Setup →
**Completion** picks a smaller, faster model for it if you prefer.

**Clouds.** AWS (CloudFormation + GitHub Actions), Azure (Bicep), Google Cloud and Oracle (Terraform).
Each has `…-deploy`, `…-status` and `…-destroy`. The audit blocks a deploy until every secret and
placeholder is filled.

**Big code bases.** The chat keeps a compact index of your project, reads files in pages and trims
stale output, so long fixes stay fast and cheap. `audit`, `security` and `refactor` work through a
large project in parts.

**Undo anything.** `checkpoint <name>` snapshots the project's files and `restore <name>` brings them
back. A restore itself can be undone.

---

## 🧭 Command reference

`help` lists every command in your build; `doctor` checks your setup.

| | |
|---|---|
| **Start** | `command-center` · `llm-assign` · `llm-providers` · `llm-unassign` |
| **Build** | `design <idea>` · `load-design <file> [<file> …]` · `implement` · `add-feature` · `tests` · `run-tests` |
| **Quality** | `audit` · `fix-audit` · `security` · `fix-security` · `refactor` · `eval` |
| **Team** | `engineer-deploy` · `engineer-status` · `engineer-stop` · `manager-deploy` · `manager-recruit all` · `manager-status` · `manager-stop` |
| **Cost & safety** | `cost` · `stats` · `project-budget [+N \| -N \| N]` · `checkpoint` · `restore` · `sandbox-test` · `agent-events` |
| **Web** (off by default) | `enable-web` · `disable-web` |
| **Cloud** | `aws-` · `azure-` · `google-` · `oracle-` + `deploy` / `status` / `destroy` |
| **Your own LLM** | `llm-design` → `llm-build` → `llm-deploy` · `llm-status` · `llm-destroy` |
| **Hardware** | `verilog-design` → `verilog-build` |
| **Housekeeping** | `purge-logs 30 [--dry-run]` · `reset-system soft \| agents \| hard` |

`project-budget` shows spent / allowance / left. `+25 <reason>` raises the allowance, `-25 <reason>`
lowers it, and `150 <reason>` sets it. Only you can change it, and never below what is already spent.

The resets keep your settings and every project file. Each asks you to type `I understand` three times,
and refuses while an agent is running.

---

## 📧 Configure email

Give Ada and Aria each their own mailbox and set these in `~/.paicoder/.env` (`ENGINEER_` for Ada,
`MANAGER_` for Aria):

| Variable | Meaning |
|---|---|
| `ENGINEER_IMAP_HOST` / `MANAGER_IMAP_HOST` | incoming (IMAP) server |
| `ENGINEER_SMTP_HOST` / `MANAGER_SMTP_HOST` | outgoing (SMTP) server |
| `ENGINEER_IMAP_USER` / `MANAGER_IMAP_USER` | mailbox login (usually the full address) |
| `ENGINEER_EMAIL_PASSWORD` / `MANAGER_EMAIL_PASSWORD` | an **app-specific password** (for IMAP and SMTP) |
| `ENGINEER_SMTP_PORT` / `MANAGER_SMTP_PORT` | optional, default `587` (STARTTLS) |

If IMAP and SMTP share a host, set `ENGINEER_EMAIL_HOST` (or `MANAGER_EMAIL_HOST`) once instead.

| Provider | IMAP | SMTP |
|---|---|---|
| **iCloud** | `imap.mail.me.com` | `smtp.mail.me.com` |
| **Gmail** | `imap.gmail.com` | `smtp.gmail.com` |
| **Outlook / Microsoft 365** | `outlook.office365.com` | `smtp.office365.com` |

All three need an app-specific password, created in your account's security settings with two-factor
authentication on. Microsoft is phasing out password logins for IMAP/SMTP, so iCloud and Gmail are the
smoother choices today.

---

## Evaluation license

pAiCoder is free to use for **30 days** from first download. See
[LICENSE](https://github.com/dachuyn/paicoder/blob/main/LICENSE).

[GitHub](https://github.com/dachuyn/paicoder) · [Issues](https://github.com/dachuyn/paicoder/issues) ·
[Website](https://www.paicoder.com) · supports@paicoder.com
