---
name: escalation-ladder
description: >
  Use when an automated system must decide whether a claim may be acted on without a person:
  this answer is right, this change is safe to merge, this text is safe to publish, this tool
  call is harmless, this spend is within limits. A policy sets how far each class of claim must
  climb. Rungs of rising cost and authority each grant within the authority delegated to them,
  refuse with evidence, or escalate. A missing result escalates, every decision is recorded, and
  authority moves only on the record.
id: escalation-ladder
category: workflow
invocation: model
aliases: [laddered-gates, claim-escalation, approval-matrix, policy-gate, approver-escalator, step-up-approval]
triggers: [approve or escalate, auto-approve, auto-merge, human in the loop, needs-human, standing approval, risk tier, approval threshold, over-escalation, permission prompt, quorum, consensus gate, learning to defer, abstain, delegation of authority, step-up]
source: base
license: null
origin-url: null
stance: null
status: experimental
related: [data-diode-list-control, explain-from-the-record, stand-up-the-instrument]
builds-on: [delegation-of-authority, step-up-authentication, one-way-two-way-door, learning-to-defer, conformal-risk-control, independent-protection-layers, n-version-programming, chain-of-responsibility]
supersedes: null
superseded-by: null
visibility: public
---

# Escalation Ladder

## Intent

An automated system produces claims that someone must accept before an action follows: an
agent's answer before it is submitted, a branch before it merges, a document before it is
published, a tool call before it runs. A single judge fails in one of two directions. A lenient
judge approves too much: Anthropic's QA agent "identified real issues, then talked itself into
approving the work", and Runway's people overturned about 1.5% of its AI approvals. A strict judge
escalates too much: an approver whose rules list topics with no threshold sends nearly every job
to a person, and a permission mode that asks on every call teaches people to click yes. People
match their response rate to a gate's precision, so over-escalation trains rubber-stamping and
ends in the first failure. The ladder separates three things a single judge mixes: a policy says
how far each class of claim must climb, each rung decides only inside the authority the policy
gives it, and the record decides when that authority changes.

## Structure

1. **Claim.** An assertion with its class, its evidence by reference, and the action it would
   unlock, including whether that action can be undone.
2. **Policy.** One versioned table keyed by claim class: the rung that must grant it, each rung's
   authority limit, the classes that never delegate, and the expiry of every standing grant. The
   policy decides how far a claim climbs. A rung never does.
3. **Rungs, in rising cost and authority.** Deterministic check, then calibrated classifier, then
   an independent verifier (another agent, another model family, another line), then a person,
   then an outside oracle where one exists. Each rung returns exactly one of three outcomes:
   grant, within its authority; refuse, with evidence the claimant can act on; or escalate,
   because it is unsure, the claim exceeds its authority, or its evidence is missing.
4. **Ledger.** One decision record per rung decision (see `explain-from-the-record`): the claim,
   the rung, the policy version, the outcome, the evidence, and later the verdict of the person or
   oracle above it.
5. **Calibration loop.** Thresholds and authority move on outcomes from the ledger. A rung earns
   authority over a class when its grants hold up, and loses it when the class spends its error
   budget.

```
claim ─► deterministic ─► classifier ─► independent ─► person ─► oracle
            │ grant/refuse   │ grant/refuse  │ grant/refuse  │        │
            └─ escalate ─────┴─ escalate ────┴─ escalate ────┘        │
                    policy: how far each claim class must climb ◄─────┘ ledger
```

## House adaptation

- **The policy decides how far a claim climbs.** In agent-factory a live puzzle part needs two
  independently built lines to agree before its answer goes to the submission gate, and a rerun
  may go on one line after its example suite. The example suite does not decide which rule
  applies; the policy does.
- **A rung with nothing to check escalates.** Missing evidence, an empty test suite, a classifier
  timeout and a crashed verifier are escalations, never passes. agent-factory broke this rule: an
  empty example suite counted as a pass, so a rerun's unchecked answer could reach the gate on one
  line's word.
- **Rungs are independent of the claimant and of each other.** Two checks that share a model,
  prompts, logic or evidence count as one. A verifier on the builder's model family adds less than
  one on another family: same-model ensembles recover under 0.3 of the gain independent failures
  would give, and mixed families 0.43 to 0.44. Whoever makes a claim never grants it.
- **A refusal says what would satisfy the rung.** Feed back the failing cases, the known-wrong
  bounds or the assurance level required, cap the rounds, then hold for a person.
- **Reversibility decides what a gray result blocks.** An uncertain result holds a one-way
  door, an action that cannot be undone (submit, publish, deploy, spend), and becomes an audit
  after the fact at a two-way door (a merge to `main` that can be reverted).
  `data-diode-list-control` applies this to egress, where every boundary is a one-way door.
- **Authority is granted in writing, scoped and time-limited.** A standing approval names the
  claim classes, the window ("days 2 to 6, one night"), its preconditions and the conditions that
  stop it, and lapses on its end date. Sub-delegate one level only, in writing, with an end date.
- **Some classes never delegate.** Spend, access, promotion to production, live external
  submissions and changes to the policy itself escalate without consulting a model.
- **Thresholds move on outcomes, never on queue length.** Lowering a threshold to shorten the
  escalation queue hides errors. Calibrate a classifier's score on your own labels (one fitted
  temperature on about 100 rows is a start), never on a model's stated confidence, which runs
  high. Start every new rung in observe mode, logging what it would have decided beside what the
  person decided.
- **Small counts start tight.** With zero bad grants in n clean ones, the 95% upper bound on the
  false-grant rate is about 3/n, so certifying 1% takes about 300 clean grants in one class.
- **Score against an oracle where one exists; otherwise audit a random sample of grants.** An
  oracle that judges held and granted claims alike removes the selective-labels bias that hides
  wrong grants.
- **Measure four rates per class:** escalations, unnecessary escalations (the person waves the
  claim through), false grants (overturned, reverted or rejected by the oracle) and escaped
  defects, with the time each decision took.

## Reference instantiation

- [agent-factory](https://github.com/scottrfrancis/agent-factory) runs three ladders:
  - answers: the solver's self-test, the example suite, known-wrong bounds, a second independent
    line agreeing, the submission gate on a separate host, and Advent of Code as the outside
    oracle (`docs/plan.md`, Gate);
  - publishing: an answer, example and input black list, redaction, an independent leak scan,
    the owner's review of the first publication, then merge (ADR-0008, ADR-0016);
  - builds: acceptance tests that fail on the base commit, tests the solver may not change, the
    whole workspace green, mutation testing, an out-of-scope path check, then merge under a
    scoped standing approval (ADR-0013).
- A homelab coding harness's tool gate: an ordered rule list, then a side-effect gate that asks
  in every mode. It replaced a permissive mode that ran privileged commands hundreds of times
  without asking and a strict mode that asked on nearly every call.
- Status is experimental. The mechanics run in both places. The policy is still spread across
  ADRs, notes and standing approvals rather than one table, no rung's catch rate has been counted
  from the ledger, and the calibrated classifier rung has made no decisions. Promote to active
  when one project keeps a single policy table and reports the four rates per class.

## Anti-patterns / when NOT

- One judge for every claim, model or person.
- An approver prompt listing topics to escalate with no threshold, or told "don't escalate to be
  safe" as its only control.
- A verifier that shares the builder's model, prompts or evidence, counted as an independent rung.
- A rung that passes when its result is missing or its check is empty.
- A model's verbal confidence used as the threshold input.
- Lowering thresholds to clear a backlog of escalations.
- Treating a person's silence as a grant.
- An escalation that hands the person a second review instead of a decision: say what must be
  decided and where the evidence is.
- Not needed for one-off actions a person takes anyway, for claims with no repeatable class to
  calibrate on, or for reversible, low-stakes actions where a log and an occasional audit
  suffice.

## Prior art

- Delegation of authority (approval matrix). COSO's Internal Control framework is the usual
  reference; practitioner guides describe a table of decision types, roles and limits, with the
  rule that whoever starts a transaction does not approve it and that sub-delegation is written,
  one level deep and dated ([rework.com](https://resources.rework.com/libraries/founder-led-companies/delegation-of-authority-matrix),
  [UCLA](https://tax.ucla.edu/corporate-accounting/controls-and-accountability/control-practices/approvals-authorizations-preventive)).
  Takes the table, the limits and segregation of duties. Departs in moving authority on measured
  outcomes rather than by role.
- Step-up authentication. RFC 9470 (2023) lets a resource server answer
  `insufficient_user_authentication` with the assurance level it needs, and the client climbs to
  it ([RFC 9470](https://www.rfc-editor.org/rfc/rfc9470.html)). Takes the refusal that names what
  would satisfy it. Departs in escalating to a different verifier rather than asking the same party
  for stronger proof.
- One-way and two-way doors. Jeff Bezos's 2015 letter to Amazon shareholders separates
  decisions that are "irreversible or nearly irreversible" (one-way doors, Type 1) from those a
  small group can make quickly and reverse (two-way doors, Type 2)
  ([2015 letter](https://ir.aboutamazon.com/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF)).
  Takes the reversibility test that decides what a gray result holds. Departs in applying it
  to each claim's action rather than to a decision as a whole.
- Learning to defer. A model learns when to hand a case to an expert (Mozannar and Sontag,
  ICML 2020, [arXiv 2006.01862](https://arxiv.org/abs/2006.01862)). Departs in making deferral one
  rung among several, with the policy rather than the model deciding which classes may be decided
  below the top.
- Conformal risk control. Learn then Test and conformal risk control choose a threshold from
  labelled decisions with a finite-sample bound on errors among the automated ones
  ([arXiv 2110.01052](https://arxiv.org/abs/2110.01052),
  [arXiv 2208.02814](https://arxiv.org/abs/2208.02814)). Takes the threshold-setting method.
  Departs in starting from the 3/n bound, since a small project's counts cannot support a tight
  certificate for months.
- Independent protection layers. LOPA under IEC 61511 counts a safeguard only if it shares no
  logic or sensor with the others ([Purdue P2SAC](https://engineering.purdue.edu/P2SAC/presentations/documents/12.23.lopa)).
  Takes the independence test. Departs in letting layers grant as well as stop, and in including
  people and an outside oracle as layers.
- N-version programming. Independently built versions vote (Avizienis 1985). Knight and
  Leveson (1986) rejected the independence assumption, and 2026 replications with coding agents
  found common-mode failure that voting still reduced
  ([Ron, Baudry and Monperrus](https://arxiv.org/abs/2606.20158),
  [Nogueira et al.](https://arxiv.org/abs/2607.02808)). Takes agreement as a rung. Departs in
  treating agreement as evidence for one rung, never as proof, and requiring different model
  families.
- Chain of Responsibility (GoF, favored). Each handler decides or passes the request on.
  Departs in failing closed, so a claim that reaches the end of the chain escalates to a person
  rather than dropping, and in keeping the order of the chain in policy data.
- Also informing the entry: ITIL change enablement, whose pre-approved standard changes are the
  allow rung; straight-through claims processing, where moving thresholds to cut exception volume
  is a known way to hide errors
  ([Fuse Insight](https://www.fuseinsight.com/blog/full-claims-automation-myth/)); and Claude Code
  auto mode and Claude Approvals, for a published operating point (0.4% false positives with a
  17% miss rate on overeager actions) and observe mode
  ([Anthropic](https://www.anthropic.com/engineering/claude-code-auto-mode),
  [Claude Approvals](https://code.claude.com/docs/en/approvals)).
