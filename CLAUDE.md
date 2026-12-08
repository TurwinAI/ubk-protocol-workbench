# CLAUDE.md

**The methodology for this repository lives in [`AGENTS.md`](AGENTS.md). Read it
first and follow it for all work — it is the single source of truth, and this file
only adds Claude Code specifics on top.** Do not duplicate the rules here; if this
file and `AGENTS.md` ever disagree, `AGENTS.md` wins.

## In one line

Manifest → guarded batch → RED-first build → **independent** adversarial
verification (never self-certify) → graded evidence, no over-claim → signed
attestation the gates re-derive → **human merge** (never self-merge). Halt at
circuit breakers; escalate what's human. See `AGENTS.md` §1–§5.

## Claude Code specifics

- **Load the governing skills before acting** via the Skill tool:
  `agent-philosophy` (the constitution) and `agent-harness` (the operating
  method). Compose domain skills (`verified-code`, `spec-writer`,
  `adversarial-review`, `document-architect`, …) on top.
- **Use the L5-aware default route.** For portfolio work or multiple approved
  engagements, run the L5 activation audit first. Use `governed-organization`
  only when every required proof passes. If one proof fails, report L5 as
  inactive and use only the highest proven lower level. Do not simulate L5 or
  infer authority from installation. For one bounded engagement, use the
  proportional L0 through L4 lifecycle and do not add L5 ceremony.
- **Independent verification is a real separate actor.** Spawn an adversarial
  reviewer as a subagent (Task/Agent) with the brief "break this, don't bless it,"
  per `AGENTS.md` §2 — the builder session does not certify its own batch.
- **Attestation runs through the `attest` MCP tools**, not by hand:
  `attest.manifest` (open a batch + arm the guard), `attest.record_evidence` (the
  server executes your verifier and assigns the grade), `attest.verify`,
  `attest.check` (offline re-derivation), and `attest.witness` (mint a witnessed
  proof of a live action). See `AGENTS.md` §6.
- **Before you push:** run the gate battery locally (the gate scripts in
  `deployment/consumer-gate/` and `plugins/turwin-harness/composition/scoring-loop/`
  — the `*_gate.py` / `*_check.py` / `score_*.py` scripts, not their `test_*.py`
  suites), close the batch guard, then open a **draft** PR. In CI the battery is
  split across two workflows: `harness-gate.yml` runs the Gate 0–6 battery, and
  `consumer-gate-selfcheck.yml` runs `attest_gate` (envelope re-derivation) +
  `closure_check`. The merge is the owner's.
- **Attribution / secrets:** end commits and PRs with the attribution lines the
  session is configured to use; commit **only public keys**, never private keys or
  any credential, in any artifact.

Everything else — the loop, separation of powers, evidence grading, circuit
breakers, what stays human, and how the method goes org-wide — is in `AGENTS.md`.
