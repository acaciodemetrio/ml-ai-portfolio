# Technical tutoring — how we work through this track

This document is the **working agreement** between Acacio and the Cursor tutor as portfolio projects (P4 → P5 → P2 → P1 → P6) are executed over time. Projects are not rushed; each step is **explained for career growth in AI Engineering** (and adjacent ML Engineering), not only “make it run.”

---

## Goals of tutoring

| Goal | What success looks like |
|------|-------------------------|
| **Understand why** | You can explain trade-offs in an interview without reading slides |
| **Ship evidence** | README + metrics + evals + failure modes on GitHub |
| **Connect to hiring** | You map each milestone to skills interviewers probe (especially **evals** and **agents**) |
| **Avoid tutorial traps** | No duplicate chatbot repos; no merging work and personal data |

---

## When we are “in a project”

You open a session with context, for example:

- “Starting **P4** — milestone v1 golden eval set”
- “**P5** — debugging tool selection failures”
- “Review README before I call P4 phase done”

The tutor will **default to teaching mode**: concepts first where useful, then implementation, then “what to write in the repo and say in an interview.”

---

## What the tutor covers (by theme)

### Cross-cutting (every project)

- Problem framing and **baseline** before complexity
- **Evals** as product quality (CI, datasets, regression)
- Security basics (secrets, PII, read-only tools)
- Cost and latency vocabulary ($/1k requests, p95)
- Honest **failure modes** and scope limits

### AI Engineering career themes

| Theme | Typical milestones |
|-------|---------------------|
| **RAG quality** | P4 — hybrid, rerank, abstain, citation metrics |
| **Agents** | P5 — tools, trajectories, guardrails, tracing |
| **LLMOps** | P4/P5 v2+ — semantic cache, prompt/model versioning |
| **Classical MLOps** | P2, P1 — time splits, drift, train–serve parity |
| **Integration** | P6 — compose prior work; personal vs work deployments |

The tutor ties work to the [six-skill checklist](./PORTFOLIO-MLE-AI-GUIDE.md#26-six-ai-engineer-skills-common-social--interview-checklist) where relevant.

---

## Session structure (default)

For each significant work block, expect something like:

1. **Intent** — What milestone from the guide? What “done” means.
2. **Concept bite** — 3–7 minute read: the one idea that matters (e.g. point-in-time leakage, faithfulness vs fluency, tool trajectory eval).
3. **Build** — Code/config together; tutor runs commands on your machine when needed.
4. **Career note** — “Interviewers often ask…” / “Red flag if…”
5. **Repo artifact** — What to commit (code, `eval/`, ADR, README paragraph, metric table).
6. **Checkpoint** — Optional short recap you can paste into `docs/journal/YYYY-MM-DD.md` in the **implementation repo**.

You can ask to skip implementation and do **concept-only** sessions (e.g. before interviews).

---

## Artifacts we maintain over time

| Artifact | Where | Purpose |
|----------|--------|---------|
| Guide + resources | This meta-repo | Map and reading lists |
| `docs/adr/NNN-title.md` | Per-project repo | Why we chose X over Y |
| `docs/journal/` | Per-project repo | Dated tutor recaps (optional but valuable) |
| `eval/` | P4, P5 | Versioned quality gates |
| README metrics | Per-project repo | Proof for recruiters |

The tutor will **remind you** to update README and eval baselines when a phase completes — not as bureaucracy, as interview ammunition.

---

## Tutor will not

- Start a new project repo without your go-ahead
- Commit to **your** Git remotes without you asking
- Put **work** proprietary data or corp repos on personal GitHub
- Pretend movie-science “Jarvis” scope is realistic for P6

---

## Phased recap (what we’ll detail when you start)

| Project | Tutor emphasis when you begin |
|---------|-------------------------------|
| **P4** | Retrieval stages, golden set before prompts, CI eval gate, interview RAG questions |
| **P5** | Tool contracts, SQL guardrails, agent eval layers, traces |
| **P2** | Temporal validation, contracts, drift narrative |
| **P1** | Leakage, offline/online parity, latency story |
| **P6** | Composition only after P4+P5 gates; personal vs work split |

---

## How to resume after a break

1. Read last `docs/journal/` entry or last README “status” in the implementation repo.
2. Tell the tutor: “Resume **P4** at phase X” + link or path to repo.
3. Tutor reads current code/README and continues without assuming memory from old chats.

---

## Related docs

- [PORTFOLIO-MLE-AI-GUIDE.md](./PORTFOLIO-MLE-AI-GUIDE.md)
- [LEARNING-RESOURCES.md](./LEARNING-RESOURCES.md)
- [CAPSTONE-ASSISTANT.md](./CAPSTONE-ASSISTANT.md)

*Last updated: 2026-12-29*