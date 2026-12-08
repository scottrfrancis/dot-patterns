---
name: data-diode-list-control
description: >
  Use when guarding a one-way egress boundary: pushing to a public remote, emailing a
  bundle off a locked-down machine, publishing an artifact, shipping logs. Apply
  block/allow/pending (black/white/gray) lists so known-bad identifiers are blocked outright
  and unrecognized ones hold the egress for one human decision before they can leak.
id: data-diode-list-control
category: security-egress
invocation: model
aliases: [black-white-gray, scrublist, egress-control]
triggers: [egress, pre-push, redaction, allowlist, scrublist, one-way boundary, one-way door, publish, air-gap]
source: base
license: null
origin-url: null
stance: null
status: active
related: [defense-in-depth, escalation-ladder]
builds-on: [one-way-two-way-door]
visibility: public
---

# Data-Diode List Control (Black / White / Gray)

## Intent

A one-way egress boundary, a data diode, lets content out and cannot recall it: a public
push, an off-box email, an outbound webhook. The risk is a known-bad or unrecognized
identifier riding out in otherwise fine content (a client name, a host, a person, a
codename). A blacklist alone is brittle, because it only catches what you already thought
of. The pattern adds a discovery tier, so the blacklist grows before the leak, and holds the
egress while an unknown waits for a decision.

## Structure

| List | Role | On match | Edited by |
|---|---|---|---|
| Blacklist | deny | block the egress (hard gate) | you |
| Whitelist | allow | silence: known-safe, ignore | you |
| Graylist | pending | hold the egress until one decision promotes the item to black or white | tool proposes; you promote |

```
   content crossing the boundary → extract candidate identifiers
        in BLACK? → BLOCK      in WHITE? → SILENCE      in neither → GRAY → HOLD
                                     promote ─► BLACK (scrub) or WHITE (safe) ─► release
```

## House adaptation

- **A gray result holds a one-way door.** Bezos's 2015 shareholder letter separates one-way
  doors, decisions that are "irreversible or nearly irreversible", from two-way doors you can
  walk back through. Every egress this pattern guards is a one-way door: a public push lives
  on in forks and caches, and a sent email stays sent. An undecided identifier therefore
  waits for a human decision before it crosses. Where content can be recalled or corrected
  cheaply (a private remote, a draft, a log you control), the boundary is a two-way door: the
  gray advises, and an audit after the fact is enough.
- Keep the hold cheap, or people route around it. Promotion is one human action
  (`promote TERM --to black|white`), a promoted term never asks again, and recorded grays
  nag once. Blocking on unknowns trains bypass when holds are frequent or slow to clear, so
  tune detection when holds become routine.
- Detect broadly, block narrowly. Fuzzy detection (proper nouns, CamelCase, domains,
  host/user strings) finds candidates; exact or regex blocking never false-positives. A bare
  common word on the blacklist gets the gate disabled out of frustration.
- Recall over precision for grays, precision over recall for the blacklist. A recorded gray
  costs one decision per new term.
- Hold before the point of no return, automatically: a pre-push or pre-send hook, not a step
  to remember. The value is catching the unremembered leak.
- The lists are secrets-adjacent: the blacklist enumerates what you're hiding. Keep list
  files local and uncommitted; ship only placeholder `.example` templates.
- Per-destination profiles when one boundary differs from another (public, a same-employer
  channel, an air-gapped sink): parameterize the lists by hop.

## Reference instantiation

`dot-copilot` field kit: `bin/make-field-bundle.sh` scrub gate (blacklist, aborts the
build), `bin/entity-advisory.py` with the graylist (`--promote TERM --to scrub|allow`, and
`--strict`, which exits 1 on new grays and is the mode for a one-way boundary), the
`pre-push` hook, and the `/scrub-check` agent pass. This `dot-patterns` repo uses the lists
to reconcile mixins (base = white, duplicate = black, overlap = gray) and to gate the public
publish. `escalation-ladder` states the general rule: reversibility decides what a gray
result blocks.

## Anti-patterns / when NOT

- Advise-only grays on a one-way boundary: the unknown identifier leaves before anyone reads
  the advice.
- Reversible flows, or a small, fully known sensitive set: a plain blacklist is enough. The
  graylist earns its keep when you don't yet know everything to block.
- Never a substitute for not collecting the sensitive thing in the first place. This is
  defense in depth, not the primary control.

## Prior art

- One-way and two-way doors. Jeff Bezos's 2015 letter to Amazon shareholders calls
  consequential decisions that are "irreversible or nearly irreversible" one-way doors
  (Type 1), to be made slowly and carefully, and most others two-way doors (Type 2) that a
  small group should make quickly, warning that large organizations drift into using the
  heavy process for both ([2015 letter](https://ir.aboutamazon.com/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF)).
  Takes the test for when a gray result may hold. Departs in applying it to each egress
  rather than to each decision, and in keeping the hold to one quick human action so the
  heavy process the letter warns about never forms.
