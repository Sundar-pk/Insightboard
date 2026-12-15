# AIDLC-XPRS: Comparison Analysis

Basis: public GitHub READMEs and docs, read December 2026. "Not stated" means the pages are silent, not that it is absent. AIDLC-XPRS facts are from team slides.

## AIDLC-XPRS vs BMAD Method

- Controls: XPRS enforces at runtime (guardrails, fail-closed kill switch, approved-tools gateway); BMAD controls are team conventions
- Audit and cost: XPRS has a chain-hashed audit log and tokens metered per skill, story and application; BMAD: not stated
- Where work lives: XPRS hands off through Jira, Confluence and Git; BMAD keeps its ticket tree in the repo
- Agility: BMAD has mature agile personas, Fast Lane or Full Depth, modules and a large community; XPRS has three lanes (trivial, lite, full) but not all factories are built
- Reach: BMAD works with 6 agent tools; XPRS works with 2 (OpenCode and Claude) plus the internal model

## AIDLC-XPRS vs AWS AI-DLC

- Closest peer: both cover the whole lifecycle with human gates; AI-DLC covers all its phases today, XPRS has 3 factories built, 1 partial, 4 designed
- Safety layer: XPRS has PII and secret filtering, prompt-injection checks and a kill switch; AI-DLC has a blocking Stop hook and advisory sensors, with no PII guardrail or emergency halt stated
- Bank fit: XPRS integrates Jira, Confluence, GitLab, Sonar, Fortify, Nexus and has banking skills; AI-DLC is generic
- Engine maturity: AI-DLC has a deterministic orchestrator, documented resume and recovery, two-tier knowledge, a learning loop and an evaluation framework; XPRS has none of these documented yet
- Reach: AI-DLC supports 7 harnesses with an AWS-backed open-source community; XPRS supports 2 and is internal only

## AIDLC-XPRS vs Kiro

- Category: Kiro is a spec-driven IDE (requirements, design, tasks, steering, hooks); XPRS is an operating model running in OpenCode and Claude
- Lifecycle: Kiro focuses on spec to code; XPRS spans ten phases through eight factories
- Governance: Kiro pages do not describe PII guardrail, kill switch, tamper-evident audit or cost per story; XPRS has all four
- Context: Kiro loads steering files always or conditionally; XPRS pulls from Jira and Confluence and filters sensitive data before the model
- Lock-in: Kiro is a proprietary IDE; XPRS is tool-agnostic within its harnesses and can use the internal model; Kiro offers a more polished out-of-the-box experience

## AIDLC-XPRS vs Spec Kit

- Category: Spec Kit is a toolkit (constitution, specify, plan, tasks, implement, converge); XPRS is a governed lifecycle
- Ecosystem: Spec Kit has 30 integrations and 100+ community extensions; XPRS has 2 harnesses and 142 internal skills
- Governance: Spec Kit has hooks and gate extensions; runtime guardrails, kill switch and cost telemetry not stated
- Offline: Spec Kit documents offline and air-gapped installs; XPRS ships as an internal package
- Supply chain: Spec Kit community extensions are not audited; XPRS skills are internally built

## AIDLC-XPRS vs OpenSpec

- Category: OpenSpec is a lightweight spec layer (proposal, spec deltas, design, tasks); XPRS is a full lifecycle model
- Brownfield: OpenSpec separates baseline specs from changes, which suits existing systems
- Gates: OpenSpec has few gates by design; XPRS has a gate per factory and no auto-commit
- Audit and cost: OpenSpec has archived change folders only; XPRS has chain-hashed audit and cost per story
- Reach: OpenSpec supports 30+ assistants; XPRS supports 2

## Context management: one point each

- AIDLC-XPRS: pulls context from Jira, Confluence and Git; filters secrets, PII and client IDs before the model; meters tokens per skill and story
- BMAD Method: tickets are the memory; agents read the relevant ticket first and treat decisions as settled; fresh chat per build of about 500 changed lines
- AWS AI-DLC: state file per intent is the source of truth; recovery file written before compaction; two-tier knowledge; learning loop turns approved corrections into rules
- Kiro: steering files load always or conditionally alongside the active spec; skills and powers load on demand; works only inside the Kiro IDE
- Spec Kit: constitution holds standing principles; spec, plan and tasks per feature; no context-size guidance stated
- OpenSpec: baseline specs kept apart from a folder per change; archive merges changes into baseline; README says clear context before implementing
- Common pattern: durable decisions in files, small scoped units of work, conditional loading
- XPRS differentiators: context filtered before the model and tokens measured per story
- XPRS to document: state location and resume, skill loading, per-stage token budgets, internal model context window, fresh-context workers

## Capability summary

- Whole lifecycle: XPRS yes (3 factories built, 1 partial, 4 designed); AI-DLC yes; BMAD, Spec Kit, OpenSpec partial; vibe coding no
- Human gates: XPRS yes; AI-DLC yes; BMAD, Spec Kit, OpenSpec partial; vibe coding no
- Runtime guardrails and kill switch: XPRS yes; AI-DLC partial; others not stated
- Tamper-evident audit: XPRS yes; AI-DLC partial (audit trail); others not stated
- Cost per story: XPRS yes; AI-DLC partial (session-cost after the fact); others not stated
- Bank toolchain: XPRS yes; others partial or not stated
- Banking skills: XPRS yes (which ones to confirm); others not stated
- Harnesses supported: XPRS 2; BMAD 6; AI-DLC 7; Spec Kit 30; OpenSpec 30+

## Governance: risk and control

- Secrets and PII reach the model: XPRS guardrails strip them first; others not stated
- Prompt injection in tickets or docs: XPRS detects before the model acts; others not stated
- Fake "done" claims: XPRS blocks claims without tool output and records evidence; AI-DLC uses sensors and a referee; others rely on review by convention
- Agent approves itself: XPRS human gate per factory and no auto-commit; AI-DLC gate at nearly every stage; BMAD human marks done
- Runaway loops and spend: XPRS loop and budget service plus LLM gateway; AI-DLC reports cost after the fact; others not stated
- Emergency stop and tampering: XPRS fail-closed kill switch and chain-hashed audit; AI-DLC audit trail, emergency halt not described

## Gaps in AIDLC-XPRS

- 3 factories built, 1 partial (tester), 4 designed (planner, release, operations, modernizer)
- 79 of 142 skills built (to confirm 79 counts skills)
- Two harnesses only: OpenCode and Claude
- No external validation; claims are from public pages, not tested hands-on
- Context mechanics undocumented
- Learning loop and fresh-context workers not confirmed
- Comparison slide: mark unbuilt rows "partly built"

## Ideas to borrow

- Recovery file before context compaction (AI-DLC)
- Two-tier knowledge with a human-approved learning loop (AI-DLC)
- Session size guide of about 500 changed lines (BMAD)
- Clear context before implementation (OpenSpec)
- Baseline-versus-change split for brownfield work (OpenSpec)
- Private catalog for distributing skills (Spec Kit)
- Evaluation harness for every framework change (AI-DLC)

## Fair testing across applications

- Common core for every framework and application: one bug fix, one small enhancement, one story with unit tests, one design or documentation task
- Application add-ons: UI change, ingestion or middleware change, PL/SQL logic change, infrastructure change
- Stretch: re-engineering, a larger feature
- Scorecard: quality and rework, time saved, cost per story, governance and safety, toolchain fit, adoption effort
- Same model, repeated runs, independent judges

## To confirm with the XPRS team

- Where workflow state is stored and how it resumes
- How the 142 skills load (all or on demand)
- Per-stage token budgets and limit handling
- Internal model context window
- Whether stages run in fresh context or sub-agents
- How the project guideline is curated, versioned and shared
- What 142 and 79 count; how release 1.1.1 relates to the rc32 label
- Which banking and compliance skills exist
- Whether enforcement is identical in OpenCode and Claude

## Sources

- BMAD Method: https://github.com/bmad-code-org/BMAD-METHOD
- AWS AI-DLC: https://github.com/awslabs/aidlc-workflows
- Spec Kit: https://github.com/github/spec-kit
- OpenSpec: https://github.com/Fission-AI/OpenSpec
- Kiro: https://kiro.dev/docs/specs/ (read as search extracts only)
