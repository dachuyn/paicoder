# pAiCoder — Your Autonomous Engineering Team (+ Software Design and Coding Agent), on macOS

> **Free 30-day evaluation** · Hand off the build — or write code yourself · Bring your own models — Claude · Grok · GPT · Meta Muse Spark · local Ollama · **or an open-source LLM you host yourself**

pAiCoder gives you **one or more autonomous engineers you can hand a project to** — and a **manager** who takes
your biggest idea, breaks it down, dispatches the pieces to those engineers, and keeps orchestrating until the
whole thing is assembled and audited. You direct them by chat or **from
your inbox**; you approve every plan before a line is written; and a deterministic audit gates every deployment.

It is **spec-first** — nothing is built until you have seen and approved `SPEC.md`. It is **model-agnostic** —
assign Claude, Grok, GPT, MuseSpark, a local Ollama model, or your own self-hosted LLM to different roles, so
speed, quality and cost are levers *you* control.

**And when you want to work alongside the autonomous engineers**, the same engine is a spec-first coding assistant in your editor:
ghost-text completion, `design` → `implement`, multi-cloud deployment, LLM hosting, even RTL. That is all
[further down](#paicoder--software-design--coding-agent-on-macos).

---

## 🚀 Two minutes to your first hand-off

```
manager-deploy            # 1. start Aria, the manager
engineer-deploy Ava       # 2. start your engineers — TWO is the sweet spot
engineer-deploy Ozo
manager-recruit all       # 3. Aria adopts them — AFTER they are running
engineer-status           # 4. who is up, and their private panel URLs
```

Each command prints a `127.0.0.1` URL protected by a one-time token. Open Aria's, describe what you
want, and she plans it, splits it into components, and dispatches them. Open an engineer's and you
are talking to her directly. **`/help` in either panel** lists everything they accept.

**No setup needed.** The first `manager-deploy` designs a default manager (Aria) — and a default autonomous engineer (Ada). `engineer-deploy` starts the default engineer, Ada.

`engineer-deploy <name>` starts a custom (named) engineer (with default settings if not previously customized using `engineer-design <name>`), and `engineer-deploy all` starts every engineer already on this machine.
`manager-recruit all` adopts the engineers it can *find*, so it goes last. 

> **Customise the defaults.** Run `manager-design` (for Aria) or `engineer-design` (for the default
> engineer Ada) or `engineer-design <name>` (for the other named
> engineers) to customize project root directory and email. 

**Autonomous engineers share a common LLM quota**, meaning they compete for the same available capacity. To support higher concurrency, temporarily assign a different LLM provider to individual engineers through their respective web panels:

```
/engineer-coder <anthropic|meta|openai|xai>
/engineer-planner <anthropic|meta|openai|xai>
```

This keeps the engineers from competing on the same provider's quota. 

---

## 🤖 Autonomous Engineer — hand off the build, stay in control

An engineer takes a project end to end: `design` → review → `implement` → `audit` → `fix-audit`,
then packages the result. She works in her own directory, on her own port, with her own panel.

**She writes code and never runs it.** Automated passes may read and write files — no shell, no package installs, no test runs. Linters you already have installed check her output. What she produces is yours to run.

**Talk to her however suits you:**

- **her panel** — chat, watch the task list, answer questions, enter secrets safely, and **📎 Upload Design**
  to start a project from one or more design files;
- **email** — put the command in the SUBJECT as `/<command>(<argument>)`, for example
  `/new-project(url-shortener)` (with project description in the email body, and/or design files attached), `/status()` or `/zip-project()`. Project names are lowercase
letters, digits, `-` and `_`, up to 60 characters. She replies with progress and artifacts, so you can start work from a phone and read
the result later.

**Several at once, each on her own panel.** Open as many as you like in one browser — each holds her
own session.

---

## 🧑‍💼 Autonomous Manager — one idea, a whole system

Aria takes the description of your bigger project, asks a planner to split it into components, writes a portfolio `SPEC.md`,
and sends it to you for review. On approval she dispatches each component to a free engineer,
collects the artifacts, assembles them into one tree and audits the result.

Pieces with no free engineer are **queued** and go out as soon as one finishes. She reaches local
engineers directly, and remote ones by email.

**You stay in the loop.** You approve Aria's portfolio plan, and each engineer's `SPEC.md` for her component comes to you for
review too — Aria tells you when one is waiting. Pause, resume or cancel a project from her panel, the Command Center or by
email. If an engineer cannot take a piece, it goes back on the queue and Aria tells you why.

**Start a BIG project with the manager, Aria, not an engineer.** An engineer plans one SPEC in a single
pass — directory tree, file names and phases all at once — and that gets thin when the project is
large or spans several tech stacks. Aria splits it first, so each engineer plans a component she can hold
in her head. A small or medium project is fine handed straight to an engineer.

Type **`/help`** in her panel — or an engineer's — for everything they accept.

`manager-status` · `manager-roster` · `manager-inbox` — what Aria is doing, who she manages, what arrived.
`manager-design` reconfigures her; it is not needed to start.

> **Both ship DORMANT.** Nothing runs until you deploy it, and everything stays on `127.0.0.1`.

---

## 🛰️ The Command Center — one screen for the whole team

```
command-center            # open the live board for Aria + every engineer
```

**Your first step should be to launch `command-center`**. It provides a centralized workspace to deploy and manage the autonomous manager, engineers, and projects—all in one place — on a fresh install it even
starts Aria and the default engineer, Ada, for you. It
opens a single `127.0.0.1` page (token-protected, like the panels) that pulls everything onto one screen
— and it is a true command center, not just a dashboard: you drive the whole team from it.

**See the whole portfolio at a glance**
- **Aria's section** — her big `SPEC.md` rendered live, her activity **LOGS**, and her plan-review controls.
- **The team** — your **recruited** roster and the **free** engines on this machine, each with live state.
- **The component interconnect** — the architecture diagram Aria planned, each component **colored by
  delivery state** (pending → queued → building → done), with the protocols on the edges. Drag any
  component to untangle the layout; the arrows follow.
- **Needs-you**, the assembled **portfolio tree**, and a running **activity timeline**.

**Act on it, without opening a single panel**
- **Recruit / dismiss** engineers, or spin up a **new** one, straight from the team pools.
- **Prototype a design in place** — **Upload Design** (pick one or more images or text files — say a
  written brief plus a diagram — and Aria plans a fresh project from all of them) or **Change Design** (reshape the plan while it is in review).
- **Proceed** dispatches the approved plan to your engineers; **Pause** and **Resume** hold and restart it; **Cancel** stops the project cold.
- **Open** any engineer's panel in a click, or copy the **TUI** command to drop into that project.

It is read-through-to-live: the board reflects exactly what Aria and the engineers are doing, and every
action it offers is the same one you would otherwise type into a panel — just gathered in one place.

---

## 📋 Common workflows

Eight things people actually do, start to finish. Commands are typed in the pAiCoder panel
(`Cmd+Shift+P` → **pAiCoder: Open Panel (REPL / Chat)**) unless a step says otherwise.

### 1 · Install the extension

1. In VS Code, open the **Extensions** view — `Cmd+Shift+X`.
2. Search for **pAiCoder** and click **Install**.
3. Reload VS Code if prompted, then run `Cmd+Shift+P` → **pAiCoder: Download / Update Binary** — the
   extension downloads the pAiCoder engine for you (if it didn't happen automatically; the same command updates it later).

That's it — `Cmd+Shift+P` → type `pAiCoder` to see the available commands for VS Code.

### 2 · Add your API keys and pick your models

`Cmd+Shift+P` → **pAiCoder: Setup — Configure API Keys & Roles**.

One screen for all your keys and for which model plays which role (PLANNER, CODER, AUDITOR, AUTO_AUDITOR). Add an
Anthropic, xAI, OpenAI, or Meta key — or point a role at a local Ollama model — and you're ready. Your
keys stay on your machine and are never sent anywhere except the provider you chose.

### 3 · Your first project, from a design

**From the Explorer:** right-click an architecture diagram, a screenshot or a written brief →
**pAiCoder: Load Design from this File**. To use **several files together** — a written brief plus a
diagram or two — select them all (`Cmd`-click) and right-click any one of them.

**Or in the panel:**

```
load-design ./docs/architecture.txt
load-design ./docs/brief.md ./docs/architecture.png ./docs/flow.png   # several files → ONE design
load-design(claude) ./docs/architecture.png    # Temporarily design the SPEC with Anthropic
```

You can also attach the files first — **Add File to Chat** in the Explorer, or the 📎 button in the
panel — and then send `load-design` on its own: the attached files are its input.

pAiCoder reads the design, classifies the stack, writes `SPEC.md`, and shows it for review before
anything is built. Modify or approve, and it implements against that spec.

**Several design files** are read together, in the order given, into one `SPEC.md`. Text (`.txt`, `.md`)
and images (`.png`, `.jpg`, `.gif`, `.webp`) can be mixed; PDF is accepted when PDF support is
enabled in your build. Every file is checked first, and **if any one can't be used, nothing is loaded** —
pAiCoder lists every problem so you can fix them and try again. Default limits: up to **10 files**,
**100,000 characters** per text file and **200,000** for all the text together, and **5 MB** per image
(set in `agent/config.py`, under `load_design`).

The same goes for **📎 Upload Design** on Ada's and Aria's web panels and in the Command Center, and for
email: a `/new-project(<name>)` mail can carry design files as attachments, with the mail body as the
description (small inline images such as a signature logo are skipped).

### 4 · Drive it yourself — the coding assistant

Open the Chat panel and talk to it. It reads your workspace, edits files and runs commands — and
asks you first before it changes a file (once per file per message), runs a shell or Python command,
installs a package or initializes a git repo. It works inside your project folder only, cannot read pAiCoder's own home
(where your API keys live), and your provider keys are removed from every command it runs. Prefer it to just proceed? `Cmd+Shift+P` → **pAiCoder: Toggle Auto-Approve**.
By default the agent has no web access; type `enable-web` if you want it to look up current docs.

**Big code bases, long fixes.** The chat keeps a compact index of your project, reads files in pages, trims stale tool
output as it goes, and — with Claude — caches the conversation, so a long fix does not re-pay for everything at every step.
`audit`, `security` and `refactor` work through a large project in parts.

```
adopt <github-url>         clone a GitHub repo and start working on it
implement                  build what SPEC.md describes
audit                      what is wrong with this codebase
fix-audit                  fix what the audit found
security                   security review — secrets, injection, vulnerable deps (Python + Node)
fix-security               auto-fix the mechanical security issues it finds
checkpoint <name>          save a snapshot of the project's files (restore <name> brings it back — undoable)
cost / project-budget      what it has spent, and a spending limit for the project
doctor                     health check — providers, tools, linters, config
```

### 5 · Hand a whole project to Ada — the default autonomous engineer

```
engineer-design       one wizard: her name, channels, email, work schedule, etc
engineer-deploy       starts her and prints her web panel URL
engineer-status       running? her URL, mode, budgets
engineer-stop         kill switch
```

Open her URL. Give her a project in her panel and she plans, builds, audits and fixes it on her own,
reporting as she goes. `/help` in her panel lists what she understands.

```
engineer-design <name>      customizes additional autonomous engineer
engineer-deploy <name>      starts (named) autonomous engineer
engineer-stop <name>        stops (named) autonomous engineer
engineer-delete <name>      remove a named engineer completely (asks first; Ada is protected)
```

### 6 · A bigger system — Aria (the manager) and a team of engineers

```
manager-design        configure Aria (identity, channels, email, work schedule, etc)
manager-deploy        starts her and prints her panel URL
manager-recruit all   enrol the engineers on this machine
manager-status        running? her URL and current project
```

Give Aria one idea in her panel. She splits it into tech-stack sub-projects, sends each to an
engineer, collects the artifacts and assembles them. `/status` shows every component and who holds
it; `/audit-code` and `/fix-code` work on the assembled tree.

**One engineer, one transport.** An engineer configured with email is not recruited locally — that
is to allow the engineer to take request from her user or manager remotely (via email) without conflicts.

### 7 · Serve your own model

```
llm-design      describe users, budget and latency → a serving SPEC
llm-build       generate the GPU-VM IaC and startup script
llm-deploy      provision it (audit-gated; this one bills)
llm-status      endpoint URL and IP
llm-destroy     tear it down
llm-assign      point a ROLE at the deployed model
```

`llm-design` asks VM or Kubernetes, how many users and what for (chat, RAG, coding, batch), then plans the deployment. It sizes the
GPUs from the model's weights **plus** the KV-cache room your users need (kept within 90% of each GPU's memory), on one node of 1, 2, 4 or 8 GPUs,
and defaults the context to 32K tokens (64K for RAG and coding) — never above the model's own maximum. The serve command carries the flags
each model's vLLM recipe requires (tool-call parser, and so on). `llm-deploy` runs the audit, shows the estimated monthly cost and asks
before it creates anything billable; it waits up to an hour for the deploy to finish (`llm-destroy` up to 30 minutes). Prices are
estimates — check your provider's current rates.

### 8 · Hardware — SystemVerilog

```
verilog-design    an HDL SPEC from a description
verilog-build     generate the RTL
```

---

### 9 · Configure email so Ada and Aria can work remotely

Ada (the engineer) and Aria (the manager) can each run from their own mailbox: you email a command in
the **subject** (e.g. `/new-project(url-shortener)` with the description in the body), and they reply
with progress and artifacts. Aria and her remote engineers coordinate by email too. Give each its own
email account and set these environment variables — the `ENGINEER_` prefix configures Ada, the
`MANAGER_` prefix configures Aria:

| Variable (Ada / Aria) | Meaning |
|---|---|
| `ENGINEER_IMAP_HOST` / `MANAGER_IMAP_HOST` | incoming (IMAP) server |
| `ENGINEER_SMTP_HOST` / `MANAGER_SMTP_HOST` | outgoing (SMTP) server |
| `ENGINEER_IMAP_USER` / `MANAGER_IMAP_USER` | mailbox login (usually the full address) |
| `ENGINEER_EMAIL_PASSWORD` / `MANAGER_EMAIL_PASSWORD` | the **app-specific password** — used for both IMAP and SMTP |
| `ENGINEER_SMTP_PORT` / `MANAGER_SMTP_PORT` | optional — defaults to `587` (STARTTLS) |

Shortcut: if IMAP and SMTP share one host, set `ENGINEER_EMAIL_HOST` (or `MANAGER_EMAIL_HOST`) once
instead of the two `*_HOST` vars.

**iCloud** — `imap.mail.me.com` / `smtp.mail.me.com` (a working example):

```
ENGINEER_EMAIL_PASSWORD=<ada_app_password>
ENGINEER_IMAP_HOST=imap.mail.me.com
ENGINEER_IMAP_USER=<ada_user_name>
ENGINEER_SMTP_HOST=smtp.mail.me.com
```

**Gmail** — `imap.gmail.com` / `smtp.gmail.com`:

```
ENGINEER_EMAIL_PASSWORD=<ada_app_password>
ENGINEER_IMAP_HOST=imap.gmail.com
ENGINEER_IMAP_USER=ada@gmail.com
ENGINEER_SMTP_HOST=smtp.gmail.com
```

**Outlook / Microsoft 365** — `outlook.office365.com` / `smtp.office365.com`:

```
ENGINEER_EMAIL_PASSWORD=<ada_app_password>
ENGINEER_IMAP_HOST=outlook.office365.com
ENGINEER_IMAP_USER=ada@outlook.com
ENGINEER_SMTP_HOST=smtp.office365.com
```

All three need an **app-specific password** (generated in your account's security settings with
2-factor enabled) — a normal login password won't authenticate over IMAP/SMTP. Provider auth policies
change, so if a login is rejected, check your provider's current "IMAP/SMTP access" and "app password"
docs. Note on Outlook/Microsoft 365: Microsoft has been phasing out basic-auth IMAP/SMTP — if your
account rejects the app-password login it likely requires OAuth, and iCloud or Gmail are the smoother
choices today.

---

## 🧹 Housekeeping

```
purge-logs 30            delete logs older than 30 days (projects untouched)
purge-logs 30 --dry-run  show what would go, delete nothing
reset-system soft        the agents forget their work — configs, .env, projects all stay
reset-system agents      the agents are REMOVED; pAiCoder is the coding agent it started as
reset-system hard        agents, and the project registry too
```

**Your settings and every project FILE survive all three resets.** Each asks you to type `I understand`
three times, and refuses while an agent is running.

## 🧠 Models — including local ones

Choose your models in **pAiCoder: Setup — Configure API Keys & Roles**. Roles are assigned
separately, so a fast local model can code while a stronger one reviews. The built-in options:

- **Anthropic** — claude-opus-5-5
- **xAI** — grok-4.6
- **OpenAI** — gpt-5.6-luna
- **Meta** — muse-spark-1.3
- **Ollama** (local) — muse-glimmer:30b-mlx

**Local models via Ollama.** Install Ollama, pull a model, name it above — chat, streaming and tool
calling work with no further setup:

```bash
ollama pull muse-glimmer               # Meta's open-source agentic model, ~18 GB quantized
```

Use **`muse-glimmer:30b-mlx`** on Apple Silicon — the same model on Ollama's MLX engine.
`llama3.1:latest` is the smaller default. Ollama is expected at `http://localhost:11434`.

**Local vision.** `muse-glimmer` reads images, so **`load-design` works entirely on your machine** —
drop in an architecture diagram and it never leaves the network. That matters when privacy outranks
raw capability, which for many teams it does. JPEG, PNG and WebP; convert a GIF first.

Models without vision (`llama3.1`, most coder models) still handle text and tools — a diagram is
simply skipped, with a note. `load-design` images also work with Anthropic, OpenAI, xAI, Meta, and
any `llm-assign` endpoint.

**Changing a model.** Models are chosen in **pAiCoder: Setup — Configure API Keys & Roles** (in the terminal UI, its Settings screen); `llm`
in the REPL shows every role's current provider and model. To use another model for one command, name it in parentheses —
`audit(claude)`, `refactor(claude)`, `implement(xai)`, `load-design(claude)`.

A running engineer or manager is a **separate process**, and gets the default roles/providers/models. 

Temporarily change hers from her own panel instead:

```
/engineer-coder meta        # in an engineer's panel — her CODER, right now
/engineer-planner openai    # her PLANNER (writes SPEC.md and the phases)
/manager-planner anthropic  # in Aria's panel — the planner that splits a portfolio
```

Each affects **only that engineer or manager**, takes effect on her next call, and lasts **until she
restarts** — nothing is saved permanently. Ideal for trying a model on one engineer without disturbing
the others. To make a change permanent, use **pAiCoder: Setup — Configure API Keys & Roles**.

**A short command palette.** `Shift+Cmd+P` → "pAiCoder" lists the commands you reach for from the
editor — the toggles, `Open Panel`, `Setup`, `Checkpoint`, `Load Design from this File`, and
`Download / Update Binary`. The rest are panel commands you type inside the CHAT panel.

**A short REPL `help`.** shows all REPL commands user can run from the VS Code or TUI Chat panel.

**Any other model — `llm-assign`.** Register a self-hosted or external OpenAI-compatible endpoint

`llm-assign` → choose the role — or in one line, `llm-assign http://your-server:8000/v1` (add `--role PLANNER` for another role): pAiCoder asks the server which model it serves and asks for a key only if the server needs one. `llm-providers` lists what is registered; `llm-unassign` undoes it.

**Want to host one yourself?** `llm-design` → `llm-build` → `llm-deploy` sizes, generates and launches
a serving endpoint — twelve clouds as a GPU VM, six as managed Kubernetes — then `llm-assign` points
pAiCoder at it.

---
# pAiCoder — Software Design & Coding Agent, on macOS

## 🧰 The powerful spec-first coding assistant 

> **Free 30-day evaluation** · Design from anything · Bring your own models — Claude · Grok · GPT · Meta Muse Spark · local Ollama · **or an open-source LLM you host yourself**

### Quick Start — two minutes to your first win (solo mode)

1. **Install** the extension.
2. **Add an API key** — `Cmd+Shift+P` → **`pAiCoder: Setup`** → paste an Anthropic, xAI, OpenAI, or Meta key. (You can add more later and assign them by role.)
3. **Open that CHAT panel** — `Cmd+Shift+P` → **`pAiCoder: Open Panel (REPL / CHAT)`**. This is your command center: type a command, or just chat with the agent.
4. **Pick a first win:**

| You want to… | Do this |
|---|---|
| ✍️ **Write code faster** | Open a Python file, write a docstring, press **Tab** to accept the ghost-text implementation. |
| 🧱 **Build from an idea** | In that CHAT panel: `design a REST API for a todo app with auth` → review **SPEC.md** → `implement`. |
| 📄 **Start a project from files** | In the VS Code Explorer, right-click a project description file (`.txt`, `.md`, `.jpg`, `.png`) — or select several and right-click one — and choose **`pAiCoder: Load Design from this File`**. |
| ☁️ **Deploy infrastructure** | right-click your diagram in the Explorer → **`pAiCoder: Load Design from this File`** → review → `aws-deploy` (or `azure-deploy`, `google-deploy`, `oracle-deploy`). |
| 🤖 **Serve an open-source LLM** | In that CHAT panel: `llm-design` → pick **VM or Kubernetes** → answer a couple of questions → `llm-build` → `llm-deploy`. |
| 🔗 **Code with your own model** | After deploying (or if you already run one): `llm-assign` → point pAiCoder's **CODER** role at your endpoint. |
| 🔧 **Design hardware (RTL)** | In that CHAT panel: `verilog-design` → answer a few questions → review the hardware **SPEC.md** → `verilog-build` writes modern SystemVerilog + a testbench for your own sim/synth flow. |

> 💡 Type **`help`** in that CHAT panel to see every command available in your build, and **`doctor`** to verify your setup and see which features are enabled.

---

## Why you'll like pAiCoder

- **You approve the plan first.** Every build starts from a `SPEC.md` you can read, edit, and accept — no black-box code dumps.
- **Your models, your cost.** Mix providers by role — a fast model for completion, a strong one for design, an independent one for audits — and see exactly what it costs: real per-project cost accounting (`cost`, `stats`), a spending limit per project (`project-budget`), and prompt caching on Claude so long sessions stay cheap.
- **Idea to running system, in one tool.** The same assistant designs the app, writes the code, provisions the cloud, and can even stand up an open-source LLM — each step gated by a deterministic audit.
- **Close the loop on your own models.** Deploy an open-weight LLM to your own cloud, then assign it to a pAiCoder role and build with a model that's fully private and fully yours.
- **It reads your diagrams.** Hand it an architecture image and it produces the spec *and* the infrastructure.
- **Nothing runs behind your back.** Every step is one you can see and approve, and a check runs before any deployment touches the cloud.

---

## ✨ Features

### Spec-first workflow

```
description / doc / diagram  →  SPEC.md  →  code  →  deployment
```

Describe it, sketch it, or drop in a diagram — pAiCoder writes a reviewable spec, you approve it, then it implements. Add features later with `add-feature`, build with `implement`, and keep quality high with `audit` and `security` (each offers one-shot fixes). The agent's `lint` tool checks every stack with the tools you have installed — a missing linter is reported, never counted as a pass — and `doctor` lists which ones you have. `checkpoint` snapshots your files before any risky step; `restore` brings them back, and can itself be undone.

### One idea, twelve stacks 🌐

Describe what you want — pAiCoder picks the language that fits, or you just name it (*"an iPhone game in Swift,"* *"a Go CLI,"* *"a Spring Boot API"*). It recognizes the stack from your description and **tells you what it chose**, then scaffolds a **modern, production-shaped project** — a package-by-feature layout, an adapter layer for external systems, idiomatic tests in that language's own framework, and an explicit **`DEPLOYMENT.md`**. Not a toy scaffold you outgrow in a week — a structure built to scale to a real project.

| Language | Great for | Tests | Ship it |
|---|---|---|---|
| 🐍 **Python** | data & ETL pipelines, ML/AI, backends, automation, glue | pytest | wheel / container |
| 🍎 **Swift / SwiftUI** | native iOS · iPhone · iPad · macOS apps & games | swift-testing | App Store · TestFlight · binary |
| 🟦 **TypeScript** | Node.js services, CLIs, tooling | vitest | process manager / container |
| 💜 **C# / .NET** | Windows & cross-platform services, Web APIs | xUnit | `dotnet publish` |
| ☕ **Java / Spring Boot** | JVM services & REST APIs | JUnit 5 | bootJar / container |
| 🐹 **Go** | services, CLIs, single static binaries | go test | cross-compiled binary |
| 🦀 **Rust** | systems, performance-critical, memory-safe | cargo test | cross-compiled binary |
| ⚙️ **C++** | high-performance & embedded | GoogleTest | host binary · **flash to device** |
| 🟪 **Kotlin** | JVM services & Android | Kotest | shadowJar / container |
| 🔴 **Scala** | JVM, functional, data-heavy | MUnit | sbt assembly |
| 🔵 **F# / .NET** | functional-first .NET (records, unions) | Expecto | `dotnet publish` |
| ⚛️ **React** | browser front-ends (TypeScript + Vite) | Vitest + jsdom | static `dist/` — any host or CDN |

**Building a full-stack app?** React and the service behind it are two components — pAiCoder builds
each in the stack that suits it and keeps the type contract between them consistent.

Every project is designed the same spec-first way — you approve the `SPEC.md` before a line is written — and audited the same way, in whichever language fits the job. Not sure which stack? Just describe the project and let pAiCoder choose; name a language explicitly and it honors your call.

### Inline & docstring completion

Ghost-text suggestions as you type in **any language**, powered by *your* chosen model. Write a docstring and let pAiCoder fill in the function.

```python
def multiply(a, b):
    """Multiply two numbers and return the result."""
    # → press Tab to accept:  return a * b
```

- **Tab** or **Alt+\\** to accept a suggestion; **Ctrl+Enter** (**Cmd+Enter** on a Mac) implements the docstring at the cursor.
- Two VS Code settings per feature choose the provider and model (`paicoder.completion.inline.*` and `paicoder.completion.docstring.*`); the default is xAI `grok-4.5`.
- For the cleanest experience, quiet the built-in dropdown: `"editor.quickSuggestions": { "other": "off" }`.

### Deploy to any major cloud

Turn a diagram or a description into production-ready infrastructure — then ship it.

**AWS · Azure · Google Cloud · Oracle Cloud**

- AWS generates a CloudFormation stack + GitHub Actions pipelines; Azure generates Bicep; Google and Oracle generate Terraform.
- `aws-deploy` · `azure-deploy` · `google-deploy` · `oracle-deploy` — each pairs with a `-status` and a `-destroy`.
- A broad library of deployment patterns (serverless APIs, containers, event-driven, data pipelines, AI/ML, and more).
- A deterministic audit validates the templates and **blocks the deploy until secrets and placeholders are filled** — no half-configured launches.

### Deploy open-source LLMs 🤖

Stand up your own model-serving endpoint — pAiCoder sizes it, generates the infrastructure, and gates the launch with a deterministic audit.

```
llm-design  →  llm-build  →  llm-deploy
```

- **`llm-design`** first asks **how you want to deploy — a GPU VM (Terraform) or Kubernetes** — then how many concurrent users you expect and your use case (chat, RAG, coding, batch). From that it recommends an open-weight model (e.g. Qwen, Mistral, Llama), the right GPU count (sized from the model's weights plus KV-cache room for your users), and a monthly cost estimate, and writes a reviewable `SPEC.md` you can tweak — with the serving flags that model's vLLM recipe needs.
- **`llm-build`** generates everything needed to serve it: for **VM** targets, Terraform plus a startup script that installs the NVIDIA driver and serving engine (vLLM / SGLang / Ollama); for **Kubernetes**, plain manifests (a GPU `Deployment`, a `LoadBalancer` Service, and a `Secret`) tailored to your provider's GPU classes and node pools — each with ready-to-run deploy/destroy scripts.
- **`llm-deploy`** runs the audit, shows the estimated cost and asks before it creates anything billable; **`llm-status`** shows the live endpoint; **`llm-destroy`** tears it all down.

**Twelve targets, one OpenAI-compatible endpoint:**

- **GPU VM (Terraform):** AWS · Azure · Google Cloud · Oracle Cloud · DigitalOcean · Nebius · Vultr · Scaleway · Lambda Cloud · Crusoe · Hyperstack · CoreWeave
- **Managed Kubernetes:** AWS **EKS** · Google **GKE** · Azure **AKS** · Oracle **OKE** · DigitalOcean **DOKS** · CoreWeave **CKS**

Pick Kubernetes on any of those six and you get plain manifests for that provider — the right GPU node
selector, the right cluster CLI, the right node-pool commands — not a generic template you have to
translate.

Every deployment exposes an **OpenAI-compatible** `/v1` endpoint you can point any client at — including pAiCoder itself.

### Bring your model back into pAiCoder 🔗 *(new)*

The loop closes: once you've deployed an open-source LLM — or if you already run one — register it and build with it.

```
llm-assign      # register a deployed / external OpenAI-compatible LLM + assign it to a role
llm-assign <url> [--role ROLE]   # the same in one line — the model is read from the server
llm-providers   # list your registered custom providers and the roles they hold
llm-unassign    # remove one and revert its role to the default
```

`llm-assign` auto-detects an endpoint you just deployed (or lets you enter any OpenAI-compatible URL + model; it asks for a key only when the server needs one, and never sends your other providers' keys to it), then assigns it to a role — **PLANNER, CODER, AUDITOR, or AUTO_AUDITOR** — saving it on your machine. Deploy Qwen or Llama on your own GPU, set it as your `CODER`, and you're coding with a model that's fully private, fully yours, and free of per-token cost.

### Design hardware, too — idea → synthesizable SystemVerilog 🔧 *(new)*

Not just software. Describe a hardware block and pAiCoder turns it into a reviewable **hardware `SPEC.md`**, then into **modern, synthesizable SystemVerilog** with a self-checking testbench — ready for your own simulation and synthesis flow.

```
verilog-design  →  verilog-build
```

- **`verilog-design`** runs a short wizard — target device (**AMD**, **Intel**, **Lattice**, or portable), clock + reset scheme, and one of **13 hardware block types**:
  - **Memory** — FIFO, RAM, direct-mapped cache, on-chip SRAM controller
  - **Compute** — ALU, SIMD engine, systolic MAC / GEMM tile, DSP datapath
  - **Control & glue** — FSM controller, arbiter, AXI4-Lite / AXI4-Stream / APB / Wishbone SoC peripheral
  - **Reference blocks** — a SHA-256-style hash core and an educational RV32I CPU subset

  From your answers it writes a **deterministic `SPEC.md`** that pins every module's ports, parameters, clocking, and interface contracts up front — plus a rough resource + timing estimate so you catch an over-budget design *before* you build it.
- **`verilog-build`** generates the RTL to that spec: **IEEE-1800 SystemVerilog**, synthesizable subset — `always_ff` / `always_comb`, `logic`-typed, `` `default_nettype none ``, no inferred latches, clean reset / CDC discipline — plus a **self-checking testbench**, a `README`, and an exact, **device-aware `DEPLOYMENT.md`** with the precise lint / simulate / synthesize commands for your part. A fast, read-only static audit flags anti-patterns before you ever open a tool.

**You verify — on your toolchain, your way.** pAiCoder writes clean, review-ready RTL and hands you the exact commands; it never runs a simulator or synthesizer itself, so nothing surprising happens to your environment. Lint with **Verilator** or **Verible**, simulate with **Verilator** / **Icarus**, synthesize with **Vivado**, **Quartus**, or **Yosys + nextpnr** — the generated `DEPLOYMENT.md` spells out each command for your device.

> **Honestly scoped.** Each block is bounded to what a generator can produce *correctly*. The two reference blocks say so up front, right at the top of their spec: the hash core is a **learning implementation** to check against the standard test vectors (not production crypto, not side-channel hardened), and the RISC-V core is an **educational RV32I subset** (not a conformant CPU — no CSRs, traps, or pipeline). No block oversells what it is.

> `verilog-design` writes the spec, then *offers* to build (`[y/N]`) — nothing is generated until you say so.

### Your choice, your cost

Most AI coding tools lock you into one model. pAiCoder lets you assign a model to each ROLE — in
**pAiCoder: Setup — Configure API Keys & Roles**:

- **PLANNER** — deep reasoning: design, spec, orchestration
- **CODER** — implementation and inline completion
- **AUDITOR** — an independent second opinion on audits
- **AUTO_AUDITOR** — a hallucination guard

**Recommended:** PLANNER = Anthropic (claude-opus-5-5) and CODER = OpenAI (gpt-5.6-luna) — planning
quality matters most, and this pairing has been the most reliable and cost-effective in practice. Meta (muse-spark) is a
strong alternative and reads architecture diagrams. Want fully local and free? Point a role at
**Ollama**, or at your own deployed open-source LLM (`llm-assign`).

### More in that CHAT panel

A full coding-agent **Project Chat**, **parallel implementation** across a whole spec, code and security **audits** with one-shot fixes, safe **refactors**, and resource checks — all from **`pAiCoder: Open Panel`**. Type `help` to explore, `doctor` to check your setup.

---

## 🧭 Command reference

Type these in the CHAT panel. `help` lists everything available in your build; `doctor` shows which features are enabled.

**Build from an idea**
- `design <description>` or `load-design <file> [<file> …]` — generate a `SPEC.md` (several design files are read together) · `implement` — build it · `add-feature` — add a sub-feature
- `audit` · `security` · `refactor` — quality passes with one-shot fixes
- `eval` · `fix-eval` — check the project's structure against `SPEC.md` · `tests` — write end-to-end tests · `run-tests` — run them

**Safety, history and cost**
- `checkpoint <name>` · `checkpoints` · `restore <name>` — named snapshots of this folder's files (a restore saves an undo point first)
- `cost` · `stats` · `project-budget [+N]` — spend so far, usage, and the project's spending limit
- `tool-stats` · `agent-events` — what the model's tool calls did, and every budget stop, pause or refusal

**Web access — off by default** · `enable-web` / `disable-web`
Turns the agent's web tools on or off for the session (**off by default**, so out of the box the agent uses only your project and its own knowledge — no network). When on, the agent can search the web and read pages, and pAiCoder asks you to approve each call — showing the exact query or URL — unless auto-approve is on.
- `web_search` queries two search engines — **DuckDuckGo**, with **Bing** as a fallback.
- `web_fetch` can only open a built-in list of **official documentation sites** (Python, MDN, the AWS/GCP/Azure/Oracle docs, GitHub, PyPI/npm, and the like). That list is the safety boundary — it can't be changed or widened to private or internal addresses. Search can range more widely, but only those official pages can actually be fetched and read.

**Deploy app infrastructure** — AWS · Azure · Google · Oracle
- `aws-deploy` · `azure-deploy` · `google-deploy` · `oracle-deploy`
- each pairs with `…-status` and `…-destroy`

**Serve open-source LLMs**
- `llm-design` → `llm-build` → `llm-deploy` — size, generate, and launch a serving endpoint
- twelve clouds as a **GPU VM**, six of them as **managed Kubernetes** (EKS · GKE · AKS · OKE · DOKS · CKS)
- `llm-status` · `llm-destroy` — inspect or tear down a deployment

**Use your own models**
- `llm-assign` · `llm-providers` · `llm-unassign` — register a self-hosted / external LLM and assign it to a role

**Design hardware (SystemVerilog)**
- `verilog-design` → `verilog-build` — idea → reviewable hardware `SPEC.md` → modern synthesizable SystemVerilog + a self-checking testbench, with device-aware lint/sim/synth commands you run yourself

---

## Evaluation License

pAiCoder is free to use for **30 days** from first download. See [LICENSE](https://github.com/dachuyn/paicoder/blob/main/LICENSE) for details.

## Links

- [GitHub](https://github.com/dachuyn/paicoder)
- [Issues](https://github.com/dachuyn/paicoder/issues)
- [Website](https://www.paicoder.com)
- Contact: supports@paicoder.com

---
