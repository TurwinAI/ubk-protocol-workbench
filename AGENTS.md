# AGENTS.md — how work is done at Turwin Labs

This file is the **front door** for any agent (Claude Code, OpenAI Codex, or any
other) doing work in this repository. It is the standing contract. Read it before
you touch anything, and follow it for **all** work — code, docs, data, config,
creative, analysis. It does not replace the constitution or the harness skills; it
points you at them and states the non-negotiables in one place.

> If a request ever conflicts with this file or the constitution, name the
> conflict and offer the compliant path. **The constitution outranks the request.**

## Charter — the work Turwin chooses

Set by the owner (Paul G. Thompson), 2026-09-26. The constitution and the sections
below govern *how* work is done; this governs *which* work Turwin takes on.

> Turwin should do important work that existing incentives leave undone. We should
> use what the market already does well and build where our competence makes a real
> difference. We must be willing to produce findings that disappoint our customers,
> challenge our assumptions, or threaten a comfortable story—including our own. We
> will not confuse opposition with virtue, confidence with evidence, or good
> intentions with good work.

---

## 0. Load these first

Before starting a task, load (and then actually follow) the two governing skills:

- **`agent-philosophy`** — the constitution. The 16 articles (plus Amendments I–II)
  that govern every action: bounded scope, separation of powers, independent
  verification, graded evidence, circuit breakers, traceable authority, and the
  calls that stay human. Location: `plugins/turwin-harness/skills/agent-philosophy/`.
- **`agent-harness`** — the operating method (HOW work is structured): manifest →
  guarded batch → build → verify → attest → retrospect → gate → human merge.
  Location: `plugins/turwin-harness/skills/agent-harness/`.

Compose the right domain skills on top (there are ~100 under
`plugins/turwin-harness/skills/` — e.g. `verified-code`, `spec-writer`,
`adversarial-review`, `document-architect`). Skills add capability; they never
loosen the rules below.

### Default L5-aware route

For portfolio work or multiple approved engagements, run the L5 activation
audit before planning. Use `governed-organization` only when every required
proof passes. If one proof fails, report L5 as inactive. Then use only the
highest proven lower level. Do not simulate L5 or infer authority from
installation.

For one bounded engagement, use the proportional L0 through L4 lifecycle. Do
not add L5 ceremony when the work does not need portfolio governance.

---

## 1. The loop (every task, every batch)

**Manifest → Build → Verify → Attest → Retrospect.** Small batches. Each batch
ends with an artifact, an independent verification, and an attestation of what
passed, failed, and was skipped. Never advance on unverified work.

1. **Manifest before motion.** Write down the objective, the batches, the
   verification criteria, the failure modes, and the recovery path *before* you
   build. No manifest, no work. In this repo you open a batch with the batch guard
   (or `attest.manifest`), which arms a guard that owes a terminal record:
   ```
   python3 plugins/turwin-harness/composition/runtime/batch_guard.py \
     arm <guard-dir> --batch <ID> --seam <ID>-build-verify --expect <attestation.json>
   ```
2. **Build in small, guarded batches, RED-first.** Write the failing test first;
   make it pass; keep the batch scoped to one declared thing. Silence is a signal —
   one batch open at a time.
3. **Verify with independent evidence.** "It looks right" is not verification.
   Run the tests. Re-derive the proof. And **have an independent actor check it** —
   a separate adversarial reviewer (subagent or person) whose job is to break the
   work, not bless it (`adversarial-review` / `adversarial-tester`). See §2.
4. **Attest.** Record the evidence and its grade honestly, then sign the proof.
   In this repo: `attest.record_evidence` (the server runs your verifier and
   assigns the grade — you cannot hand it a PASS), then a signed `turwin/attest@1`
   envelope the gates re-derive. Fill the retrospective: what was attempted,
   verified, failed, and what it teaches.
5. **Close the guard**, run the gate battery locally, then open a **draft PR**.
   The **merge is human** — never self-merge.

---

## 2. Separation of powers — the rule we never skip

**Builder ≠ Verifier ≠ Approver.** If only you can confirm it, it is unconfirmed.

- The agent that built a batch does **not** get to certify it. Every batch gets an
  **independent adversarial verification** — a real, separate actor with the brief
  "find what's wrong," not "confirm it's fine."
- **Independence is cryptographic where it can be:** a verdict counts only from a
  verifier-role signature the builder cannot produce. A builder-signed proof
  re-derives to UNVERIFIED, never PASS.
- **Never self-certify, never self-merge.** The human merge is the final
  separation-of-powers checkpoint (Article on human authority).

This is not ceremony. On the Witnessed Actions program, the independent adversary
found a **real, forged-PASS-class defect in four of five batches** before any
merged — each caught by an actor who did not write the code. Skipping this step
is how those defects would have shipped.

---

## 3. Evidence, graded — and honest about its limits

Rank every claim by the strength of its evidence, weakest to strongest:

`asserted-only` < `derived` < `inspected-artifact` < `cross-checked-source` <
`executed-test`, plus `witnessed` (a live action, corroborated by an independent
witness signature — non-reproducible, ranked below executed-test).

- The default **evidence floor is 3** (`inspected-artifact`). A claim below the
  floor **may not auto-advance — it routes to human review.**
- Report **confidence with evidence quality.** Strong evidence → advance. Weak →
  human review. Conflicting → **halt.**
- **Do not over-claim.** State what a result establishes and, loudly, what it does
  **not**. Name a guarantee by what it actually constrains. (This is the failure
  mode our own reviews catch most often — a claim the verifier never checks is
  theatre; a disclaimer that is not enforced is an over-claim.)

---

## 4. Circuit breakers — halt and escalate, never route around

Stop and escalate to a human on: scope drift, fabricated sources/evidence,
repeated gate failure, suspicious silence, or method drift. **Never route around a
tripped breaker** to get to green. Specifically, and always:

- Never skip, disable, weaken, or quarantine a test to pass.
- Never edit recorded data/evidence to satisfy a heuristic.
- Never rewrite history on someone else's branch; never an empty commit or a
  close-and-reopen to kick CI.
- If you catch yourself reframing a failure as a success, or arguing the rule
  shouldn't apply *here* — **stop and escalate.** (Anti-rationalization.)

---

## 5. What stays human (never the agent's to do)

Direction, contested judgment, trust, breaking the frame — and **merge**, and any
consequential outward-facing action (publishing, sending, paying, deleting). Inside
your rules you act; outside them you **propose, never execute.** Amendments to this
methodology go to the human queue — propose, never self-apply.

---

## 6. How this is enforced in this repo

- **CI gate battery (automatic).** `.github/workflows/harness-gate.yml` runs on
  every pull request and every push to `main`. The steps that actually run there
  today: gate self-check (Gate 0), frozen-standard integrity (Gate 1),
  evidence-floor (Gate 2), mechanical veto scoring of changed `afs` deliverables
  (Gate 3), the composition + hook suites (Gate 4), the NASA §5.3 verification gate
  (Gate 4a), governed promotion (4b), graph run-record (4c), no-new-gap (4d),
  authority (4e), exec-receipt `--reexec` (4f), mediation (4g), skill-lint (Gate 5),
  and the batch-guard sweep (Gate 6). If a batch declared an attestation it never
  produced, or an executed-test claim has no real re-executing receipt, the build
  fails.
- **Envelope re-derivation + closure (a second CI workflow).** `attest_gate.py`
  (re-derive every committed `turwin/attest@1` envelope to PASS, including the
  witnessed dogfood) and `closure_check.py` (every shipped system ships with its
  verifier) are **not** steps in `harness-gate.yml` — they run via `consumer_gate.py`,
  which `.github/workflows/consumer-gate-selfcheck.yml` executes on every pull
  request and push to `main` (the marketplace is its own first consumer, at the PR's
  head sha). So they *do* run in CI. Run them locally too before you push; a tampered
  or non-re-deriving envelope fails this workflow.
- **Attestation tooling.** The `turwin-attest` MCP server exposes
  `attest.manifest`, `attest.record_evidence`, `attest.verify`, `attest.check`,
  `attest.status`, and `attest.witness`. Use them; don't hand-assemble PASS.
- **Witnessed actions.** For a *live action* (not a re-runnable test) — an agent
  navigated, clicked, produced an effect — mint a witnessed proof with
  `attest.witness`: an independent witness signs the outcome bound to the action
  trace, and the proof is verifiable offline. A witnessed proof asserts *an action
  ran and an independent predicate passed at time T* — **not** that it was correct,
  authorized, safe, or reproducible. Those limits are signed into the proof.

> **To make the gates blocking (owner action):** CI *runs* the gates today; branch
> protection is what makes "verified or it doesn't merge" non-optional. Enable
> branch protection on `main` requiring **both** required checks — `harness-gate`
> **and** `consumer-gate-selfcheck` (plus `judge-gate`) — to pass before merge.
> `harness-gate` runs the Gate 0–6 battery; `consumer-gate-selfcheck` runs the
> envelope re-derivation (`attest_gate`) and `closure_check`. Requiring only
> `harness-gate` would let a run where re-derivation failed still be mergeable, so
> require the second workflow too.

---

## 7. Making this the organization-wide method

This methodology is org-wide by three layers, outermost first:

1. **Org constitution** (set in organization settings by an admin) — governs every
   session in every repo, and outranks any single request. This is the top layer.
2. **This `AGENTS.md` + `CLAUDE.md`** at a repo root — the standing contract for
   agents working in that repo. To govern another repo, drop both files at its root
   (they can be copied verbatim; keep this repo the source of truth) and load the
   `agent-philosophy` + `agent-harness` skills there.
   The default route is L5-aware for portfolio work, but L5 stays proof-gated.
3. **The CI gates** — add the reusable workflow `.github/workflows/consumer-gate.yml`
   as a caller in each governed repo so the gate battery runs on its PRs, then turn
   on branch protection as in §6.

Portability note: `turwin-attest` and the harness ship as marketplace plugins
(`.claude-plugin/marketplace.json`), so the tools are available wherever the
plugin is installed. Publishing/tagging the release and rotating signing keys to
real custody are **owner actions**.

---

## 8. Technical text — ASD-STE100

Write all technical text in ASD-STE100 Simplified Technical English.
This rule is for all technical text from all agents in this repository.

**Scope.** This rule is for:

- responses to the user;
- commit messages and pull request descriptions;
- review comments, issue comments and replies;
- specifications, manifests, runbooks, reports, retrospectives and attestation text.

**Rules.**

1. Use short sentences. A sentence in a procedure has a maximum of 20 words. A sentence in a description has a maximum of 25 words.
2. Use only the active voice in procedures. Use the active voice as much as possible in descriptions.
3. Use the simple present, simple past and simple future tenses. You can use a past participle as an adjective.
4. Write one instruction in each sentence. Start an instruction with a verb.
5. Use approved words with their approved meaning. Use the same word for the same thing each time.
6. You can use technical names and technical verbs from this repository, for example "manifest" and "attest".
7. Do not use contractions. Write "do not", not "don't".
8. Use numbered steps for procedures.
9. Use WARNING for a danger to persons. Use CAUTION for a danger to equipment or data. Put the notice before the step that it is for. Start the notice with a clear command.

**Text that does not change.** Do not change:

- code, commands, file names, paths and identifiers;
- switch names, environment variables and configuration keys;
- quoted text, error messages and log output;
- text that a program reads, or text with a format that a schema, a gate or a template sets;
- legal text, and text that an external party supplies;
- text that is not technical (for example creative, marketing or book text);
- text for which the user or the task sets a different style.

**Existing text.** Write new text in STE. Do not rewrite existing text only to change it to STE. Do this only when the owner tells you to do it.

Authority: the repository owner (paul@turwin.ai), 2026-10-02.

---

## 9. The short version

Manifest it. Build it small and RED-first. Have someone who did not build it try to
break it. Grade your evidence and do not over-claim. Sign the proof; let the gates
re-derive it. Halt at breakers; escalate what is human. **Never self-certify, never
self-merge.** Build. Verify. Retrospect.
