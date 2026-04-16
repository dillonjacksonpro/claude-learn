# Stability — Mechanics, Resurfacing, Issue Tracking

---

Each concept node carries stability values per practiced level — floats in [0, 1] representing the durability of the learner's understanding at each level. AI integration tiers, which determine the direction and magnitude of updates, are defined in loop.md §Training Loop (Step 5).

## Stability Mechanics

**Initial value**: 0.5 for all nodes. This encodes genuine uncertainty: a new node's stability is unknown, not zero. Starting at 0.5 prevents the system from treating all unpracticed concepts as maximally unstable while avoiding false confidence.

**Update rules**:
- **On success**: `stability += α × (1 − stability)` — grows more slowly as stability approaches 1
- **On failure**: `stability -= α × stability` — drops more slowly as stability approaches 0

The same α applies in both directions. Stability never reaches exactly 0 or 1 — it approaches these bounds asymptotically.

## Confidence-to-Stability Bridge

Confidence is a lesson-level signal (1–3) recorded per session. The AI integration tier reached during the training loop determines the stability update for the node:

| Tier reached | Stability update |
|---|---|
| 0 — no escalation | Standard success update applied automatically |
| 1 — Pointer | δ drop proposed |
| 2 — Scaffold | 2δ drop proposed |
| 3 — Co-pilot | 3δ drop proposed |

Tier 1–3 drops are proposals: AI states the magnitude and rationale; the learner approves before the write is applied. The base unit δ = α provides a suitable default — three consecutive Tier 3 sessions will substantially degrade a node's stability from its initial value.

## Resurfacing Distribution

Resurfacing is not scheduled by fixed interval. Topics are selected probabilistically, weighted by instability:

> P(select node i) = (1 − stability_i) / Σ_j (1 − stability_j)

All nodes with stability < 1.0 remain in the pool. Lower-stability nodes are more likely to be selected. No concept is ever completely eliminated — the denominator ensures the distribution is always defined. This is a continuous resurfacing mechanism, not a binary queue.

When resurfacing, present the concept with new context or a new composition requirement — not a repeat of the original task.

## Issue Tracking

Separately from stability, the system tracks **active issues**: specific, concretely observed failure modes that need targeted reinforcement. Issues are not vague difficulty — they name the exact mistake and the gap it reveals.

Issue lifecycle:
```
Created → Active → Retired
```

- **Created**: learner makes a concrete mistake or asks for an explanation that reveals they could not have produced correct work without it
- **Active**: issue is woven naturally into future tasks in that domain; it may contribute to stability drops on the affected node
- **Retired**: the concept has been exercised correctly without prompting across enough sessions that the issue is considered resolved; retired manually or when stability on the relevant level reaches threshold

Active issues must be exercised naturally in task design — built in, not tacked on. If an issue does not fit the current task organically, skip it this session.
