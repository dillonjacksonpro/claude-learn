# Spiral — Abstraction Levels, Construction, Topic Selection, Source Discovery, Cross-Domain

---

## Abstraction Levels (L0–L5)

Curriculum is not a linear sequence through material. It is a spiral traversal of the concept graph where each topic is revisited at increasing levels of abstraction.

| Level | Capability |
|---|---|
| L0 | Recall — retrieve facts, definitions, syntax |
| L1 | Application — apply in a known, bounded context |
| L2 | Transformation — adapt to variation and novel framing |
| L3 | Constraint handling — work within limits, edge cases, tradeoffs |
| L4 | Synthesis — combine concepts to produce novel solutions |
| L5 | Cross-domain integration — transfer and apply across domain boundaries |

A learner at L1 on a concept has not internalized it — they have a fragile local copy. The spiral returns them to the concept with a new constraint, new context, or composition requirement. Each return targets an upward shift in level.

Completion at L1 is not mastery. Mastery is evidenced by consistent performance at L3+, stable per-level stability scores in the concept graph, and a narrowing frontier.

### Understanding and Complexity Are Orthogonal

Abstraction level (L0–L5) measures depth of understanding. Task complexity measures how much is involved in the implementation — number of components, coordination required, breadth of knowledge needed. These are independent dimensions.

A task can have low complexity and require L3 understanding (a focused constraint-handling exercise with a small implementation). A task can have high complexity and require only L1 understanding (a large but straightforward application of a known technique). Do not conflate them. A learner can fully master a low-complexity task; mastery of the concept is the goal, not complexity of the vehicle.

When calibrating tasks: set the abstraction level to target the current frontier, then set complexity to what the learner can hold in working memory for this session.

### Unstructured Regime

Not all tasks should have defined goals. Periodically inject open problem nodes:
- Undefined or ambiguous goals
- Conflicting constraints
- No predefined evaluation criterion

Purpose: train problem formulation and reasoning under uncertainty — capabilities that a fully structured curriculum cannot develop. A learner who only succeeds in clean, well-specified environments is brittle in proportion to how well-designed the curriculum was.

Placement: every fifth to eighth task in a domain. See loop.md §Enhancement Mechanisms for implementation details.

---

## Spiral Construction

Given the decomposed concept graph, the spiral is the traversal sequence: the order in which topics are introduced, returned to, and elevated in level.

### Static vs. Dynamic

The spiral cannot be fully pre-planned. A static sequence assumes the learner's frontier will evolve as predicted — it will not. The spiral is partially static (dependency ordering and domain structure constrain what comes when) and partially dynamic (topic selection at each session responds to current state).

Treat the spiral as a planned skeleton revised session by session. The static component is topological order and domain balance. The dynamic component is which node in the available layer gets selected next and at what level.

### Generating the Initial Skeleton

1. **Topological sort** within each domain. This gives a valid first-introduction ordering — no concept before its prerequisites.
2. **Interleave domains** to maintain balance. Simple approach: round-robin across domains at each dependency layer. Weighted approach: bias toward domains with lower average stability or greater coverage lag (coverage lag: a domain's deviation below the median coverage depth across all domains).
3. **Place unstructured nodes** at intervals — not clustered. Every fifth to eighth task in a domain is a reasonable starting density.
4. **Schedule spiral returns** for each node. After introduction at L1, plan returns at L2, L3, and L4. The gap between returns should increase with each level — this implements natural spacing. Each return must target a higher level or a new composition; returning to the same level on the same framing is repetition without gradient.

### Elevation Rules

**Current level** is defined as the highest practiced level whose stability is below 0.7. This is the level the spiral should reinforce before advancing.

Elevation triggers for scheduling the next return to a node:
- **Per-level stability ≥ 0.7 at current level** → schedule return at current level + 1
- **Per-level stability ≥ 0.85 at current level** → eligible for skipping a level
- **New cross-domain connection available** → suitable for L4 or L5 return regardless of stability

Do not elevate if stability at the current level is below 0.7. A shaky L1 should be reinforced at L1 before L2 is attempted.

### Cross-Domain Node Placement

Cross-domain synthesis tasks are placed in the spiral at the point where the learner has sufficient coverage in two or more domains to support genuine synthesis — not injected at random. Defer them until prerequisite coverage exists in both contributing domains.

A cross-domain node counts toward both domains' coverage. It is particularly useful for rebalancing a lagging domain.

### Adapting the Spiral

After each session, revise the skeleton:
- Tier 3 escalation reached → do not elevate on next return; reinforce at same level with new context
- Node retired (overall stability ≥ 0.9 across all practiced levels) → remove from return schedule
- New issue created → insert a reinforcement task within the next two sessions in that domain
- Cross-domain synthesis revealed a missing node → add it to the graph after its prerequisites
- Noise injection applied to a task → no spiral revision required; noise is a task-level modifier (see loop.md §Enhancement Mechanisms), not a graph-level event

---

## Topic Selection Rules

Apply in priority order:

1. **Hard block** — do not introduce topic T if a prerequisite for T has never been attempted
2. **Resurface** — topics selected by the stability-weighted resurfacing distribution (see stability.md §Resurfacing Distribution) take priority over new topics in the same domain
3. **Balance** — no domain should fall more than a fixed threshold behind the median coverage
4. **Variety** — do not repeat the same domain on consecutive sessions unless requested
5. **Freshness** — prefer topics not recently practiced
6. **Cross-domain synthesis** — when prior coverage exists in two or more other domains, the current task must incorporate a concept from exactly two of those domains

State the selection rationale explicitly at the start of each session. This makes the curriculum auditable and reinforces the learner's understanding of why a topic was chosen.

---

## Source Discovery

Before a new topic is practiced, a source set must be constructed. Source discovery is **collaborative**: AI proposes sources following the criteria below; the learner reviews and contributes, particularly for long-form sources (books, primary references) where the learner may already have preferences or access.

### The Orthogonality Criterion

The source set should approach the concept from distinct angles. Sources that are paraphrases of each other add no value. Dimensions of orthogonality to cover:

- **Abstraction**: mechanism explanation, use-case illustration, and black-box treatment
- **Domain of application**: the same concept in different problem domains
- **Stance**: a source arguing for the concept's importance alongside one identifying its limitations
- **Formality**: rigorous definition alongside informal intuition-building

### Deliberate Inclusion of Flawed Sources

Include at least one source that is partial, outdated, oversimplified, or contains a common misconception. This builds a discrimination capacity that clean source sets cannot produce. A learner who has only seen correct explanations cannot recognize an incorrect one in the wild.

The flaw should be genuinely common — a real misconception practitioners encounter, not a contrived mistake.

### Coverage Check

Before finalizing, verify the source set covers:
- The primary mechanism
- At least one failure mode or limitation
- At least one real application context
- Enough to generate an initial frontier estimate

A source set that only covers the happy path produces a learner with no model of where the concept fails.

### Source Set Size

Three to five well-chosen sources with high orthogonality is typically sufficient. A larger set with redundancy is worse than a smaller set without it.

---

## Cross-Domain Synthesis

Cross-domain synthesis is not decoration — it is a first-class curriculum mechanism.

It prevents concepts from being siloed in their domain of origin, forces identification of structural similarities across domains, and is the primary pathway to L5 capability. It models how expert practitioners actually think.

When applying: identify one concept from each of two domains with prior coverage and incorporate both into the current task. The connection must be a genuine technical relationship — not a forced reference or surface-level similarity.

Label cross-domain concepts explicitly: name the source domain and the concept being drawn from it. A cross-domain task counts toward coverage in both contributing domains.
