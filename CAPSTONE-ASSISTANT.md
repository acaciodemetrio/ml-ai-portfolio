# P6 — Personal / team assistant (capstone)

A **integration capstone**, not a movie-style “Jarvis.” You only start P6 after the earlier projects exist as **proven building blocks** (code, evals, patterns you trust). The capstone wires them into one assistant you actually use—first **personal**, then **professional** (you alone → optional team pilot).

---

## Design principle

| Rule | Meaning |
|------|---------|
| **Compose, don’t restart** | P6 imports patterns from P4/P5/P2/P1; no fresh RAG-from-tutorial |
| **Gates, not vibes** | Same eval + scenario tests as portfolio repos; personal use still gets regression tests |
| **Narrow surface** | Few tools, read-only by default; destructive actions need explicit confirmation |
| **Two deployments** | Personal stack (your laptop + personal GitHub) ≠ work stack (corp Git, corp identity, corp data rules) |

---

## What each prerequisite must deliver before P6

| Project | Capability P6 needs | Minimum “done” definition |
|---------|---------------------|----------------------------|
| **P4** RAG | Grounded answers over *your* docs with citations + abstain | CI eval suite green; hybrid + rerank documented with metrics |
| **P5** Agent | Tool loop, guardrails, tracing, scripted scenarios | ≥10 scenarios; read-only SQL or equivalent sandbox; failure modes in README |
| **P2** Pipeline | Scheduled ingest, validation, monitoring habit | One cron’d job; Pandera (or similar) blocks bad batches; drift or performance report |
| **P1** Real-time | Low-latency path for *one* scoring or routing decision | Parity test offline vs online **or** ONNX/API p95 documented |

**P1 optional for v1 personal assistant** if routing is rules + small classifier later. **P4 + P5 are mandatory** for a credible capstone.

---

## Two products, one architecture pattern

### Personal assistant (P6a)

**You** are the only user. Data: personal notes, calendar, hobbies, learning repos, public APIs.

- Host: local machine + Docker; secrets in OS keyring / `.env` (gitignored).
- Repo: `~/Projetos/github/` (personal Git identity).
- LLM: Ollama for dev; API with spend cap for hard evals.
- Tools (examples): search P4 index, calendar read-only, reminders, “what did I commit this week on GitHub.”

### Work assistant (P6b)

**You first**, then **team pilot** if security and value are clear. Data: runbooks, internal docs (where allowed), metrics *you* may access, ticketing read-only.

- Host: per company policy (often **not** personal GitHub for code or data).
- Repo: corporate GitLab (e.g. internal fork or new internal repo); reuse **patterns** from portfolio, not copy-paste of secrets or proprietary corpora to personal machines.
- Identity: SSO / service accounts; audit log of tool calls.
- Rollout: **single-user (you) → 3–5 power users → team** only after DRI, security review, and eval set on *sanitized* or approved sources.

```
┌─────────────────────────────────────────────────────────────┐
│  P6 shell: router + policy + session + audit log            │
├──────────────┬──────────────┬──────────────┬────────────────┤
│ P4 retrieve  │ P5 tool exec │ P2 freshness │ P1 route/score │
│  (cite/abstain) │ (sandbox)  │  (index age) │  (optional)    │
└──────────────┴──────────────┴──────────────┴────────────────┘
```

---

## Suggested phases

### Phase 0 — Prerequisites (portfolio track)

Complete P4 → P5 (minimum). P2 strongly recommended before work variant. P1 when you want routing/latency story.

### Phase 1 — Personal MVP (P6a-v1)

One interface (CLI or minimal web). **Three** tools max:

1. `search_knowledge` — P4 stack, citations required.
2. `calendar_today` / `calendar_week` — read-only Google Calendar (or local ICS).
3. `add_reminder` — local store or simple API.

No voice. Eval: 20 scripted questions (10 knowledge, 10 scheduling/reminder).

### Phase 2 — Personal “daily driver” (P6a-v2)

- P2-style nightly job: refresh corpora (notes export, starred docs).
- Hybrid router from optional moderation pattern: cheap classifier or rules → LLM only when needed.
- Memory: session summary stored with user ID; no unbounded chat log in prompt.

### Phase 3 — Work solo (P6b-v1)

- New deployment; **approved** document set only (runbook PDFs, public internal APIs).
- Same three-tool discipline; corporate auth; all calls logged.
- Eval set built with teammates’ *synthetic* questions (no PII in git).

### Phase 4 — Team pilot (P6b-v2)

- Shared index with access control (group = AD group / GitLab group).
- Rate limits, cost dashboard, on-call owner.
- “Abstain + link to source” default for compliance-sensitive answers.

---

## Personal vs work: decision table

| Dimension | Personal (P6a) | Work (P6b) |
|-----------|----------------|------------|
| Git remote | GitHub personal | Corporate GitLab |
| Training data | Your files, you consent | Employer data policy + Legal/Security |
| LLM API | Your key / Ollama | Approved vendor or internal gateway |
| Eval data in repo | Synthetic OK | Sanitized only; never prod PII |
| Default permissions | Read-only + confirm writes | Read-only + ticket-style approval for actions |
| Success metric | You use it weekly | Time saved + ticket deflection + zero incidents |

---

## What *not* to do

- One repo mixing personal Gmail and work Slack with the same vector DB.
- “Team rollout” before solo evals pass for 30 days.
- Voice-first before text agent scenarios are green.
- Skipping P4/P5 and jumping to a branded “Jarvis” UI.

---

## Interview framing

> “I built a capstone assistant by composing an eval-driven RAG service and a guarded tool agent, then added scheduled index refresh and optional low-latency routing. I ran it personally for X weeks, then adapted the pattern for work with separate auth, audit logs, and a stricter corpus.”

That reads as **engineering**, not cosplay.

---

## Repo naming (when you start)

| Variant | Suggested repo |
|---------|----------------|
| Personal | `portfolio-personal-assistant` (GitHub) |
| Work | Internal name per squad conventions (not required to mirror on public GitHub) |

Link both from this meta-repo **project status** table when they exist.

---

## Related docs

- [PORTFOLIO-MLE-AI-GUIDE.md](./PORTFOLIO-MLE-AI-GUIDE.md) — P1–P4 track
- [LEARNING-RESOURCES.md](./LEARNING-RESOURCES.md) — reading list per project

*Last updated: 2026-12-23*