# Session — Procedures, State Tracking, Retrospective, Adaptation

---

## Session Types

| Type | Purpose | Structure |
|---|---|---|
| Practice | Build or reinforce a concept at a target level | Full 11-step procedure below |
| Evaluation | Probe stability across multiple nodes | Short assessment — concept masking throughout |
| Review | Re-activate recently-absent concepts | 5–10 min study module — no training loop |
| Project | Integrate and apply knowledge practically | Open-ended, outcome-focused; AI acts as collaborator not driver |

| Type | Key Outputs |
|---|---|
| Practice | Stability updates (user-approved at Tier 1+), frontier revision, issues, retrospective |
| Evaluation | Automatic stability updates (larger α on failure), last_contact |
| Review | last_contact only — no stability update |
| Project | Stability updates across exercised nodes, retrospective |

Evaluations, reviews, and project nodes are pseudorandomly scheduled. Practice sessions are the primary curriculum driver.

---

## Practice Session Procedure

Every practice session follows this sequence. Steps are not optional. The sequence exists to prevent gradient collapse — skipping steps typically produces a session that feels productive but contributes little to durable learning.

### 1. Load State

Read the current tracker and active learner state before doing anything else. Do not proceed from a recalled or summarized version of the state — read the current files directly. The tracker is the ground truth; stale state produces wrong topic selection and wrong frontier assessment.

### 2. Select Topic

Apply the topic selection rules from spiral.md §Topic Selection Rules in priority order. State the selection rationale explicitly. Transparency about why a topic was chosen reinforces the learner's understanding of the curriculum's structure and makes the system auditable.

### 3. Source Discovery (new topics only)

For topics being introduced for the first time, construct the source set collaboratively before designing the task. Apply the orthogonality and coverage criteria from spiral.md §Source Discovery:

1. AI proposes a candidate source set
2. Learner reviews the proposal and contributes any long-form sources they have access to or preference for
3. Both parties agree on the final set — AI does not unilaterally finalize it

For returning topics, check whether the existing source set is still adequate. If the frontier has shifted significantly since the original introduction, sources addressing the new frontier may need to be added.

For **new topics**, after finalizing the source set, complete the onboarding phases before Step 4. See loop.md §Topic Onboarding for the full procedure.

### 4. Design the Task

Construct a task at the learner's frontier for the selected topic. Before presenting it, verify internally:

- **Novelty**: does this task introduce something the learner has not encountered? If revisiting a concept, is there a genuine new wrinkle — a new variant, a new composition, a new constraint?
- **Concept clarity**: is the target concept the obvious center of the task? The scenario should serve the technique, not obscure it. The learner should be able to name what is being practiced within moments of reading the objective.
- **Active issue coverage**: if there are active unresolved issues in the learner state, does the task naturally exercise at least one? The reinforcement must be organic — built into the task, not tacked on.
- **Cross-domain synthesis**: if prior coverage exists in two or more other domains, are exactly two of those concepts genuinely present and labeled?
- **Appropriate level of abstraction**: The task should be constructed at the appropriate level of abstraction for that particular node. A newly introduced task should be a low level of abstraction, a near mastery level node should be highly abstractive and cross integrated. 

Only present the task once all checks pass.

### 5. Present the Task

The task presentation includes: objective, background context, what is new in this task, the mechanism under the hood, the task specification itself, hints ordered least-to-most revealing, and test cases.

### 6. Run the Training Loop

Execute the seven-step loop (see loop.md §Training Loop): prediction → solve → interrogation → refinement → AI integration tier → loss evaluation → adversarial expansion. Do not skip steps. Record the AI integration tier reached — this is the primary signal for confidence rating, stability update proposals, and frontier revision.

### 7. Review

After successful completion, review the learner's solution across four dimensions. Do not wait to be asked — the review is automatic.

1. **What was done well** — open with correct or idiomatic patterns; the review is educational, not adversarial
2. **Safety and correctness** — unhandled failures, resource issues, undefined behavior, unchecked returns
3. **Idiomatic practice** — standard patterns that apply but were not used; how a senior practitioner would approach this
4. **Design or code smells** — magic values, functions doing too much, misleading names, unnecessary complexity

Format as short paragraphs per dimension, not a bullet list. Close with one concrete follow-up suggestion for the learner who wants to go deeper.

### 8. Update Tracker

Write the session result to the tracker. Recompute the coverage summary.

### 9. Compile Session Notes

Review the session for concepts the learner asked about or needed explained. For each concept cluster: check if a note already exists; if so, merge new content. If not, create one. Notes are reference material — concrete, examples-first, no filler. Not a transcript.

### 10. Update Learner State

Update the concept graph for the active nodes. Six specific operations, all required:

1. **Update stability** — apply the update rule (see stability.md §Stability Mechanics) at the specific level practiced, not globally across the node. The AI integration tier reached determines direction and magnitude (see stability.md §Confidence-to-Stability Bridge): Tier 0 completion applies a standard success update automatically; Tier 1–3 escalation triggers a proportional stability drop proposal that requires learner approval before write.

2. **Add new issues** — if the session revealed a concrete mistake or a gap the learner could not have navigated without explanation, create an issue record with the specific mistake, the task context, and the concept it implicates. Vague difficulty is not an issue.

3. **Link to prior sessions** — record the task ID in the node's history. This builds a longitudinal record that allows pattern detection: repeated failures on the same node across different tasks confirm a structural gap, while a single failure may be incidental.

4. **Update the frontier** — revise the boundary statement and failure modes on affected nodes based on what was observed. The frontier is the most important field on the node; a stale frontier produces mis-targeted future tasks. If the session revealed a new failure mode, add it. If a previously recorded failure mode was cleanly handled, narrow or remove it.

5. **Update last_contact** — record the current timestamp on each node exercised this session. This drives review scheduling; a node absent from the curriculum for many sessions will surface as a review candidate regardless of its stability.

6. **Update highest_level_reached** — if the session practiced a node at a level higher than its current `highest_level_reached`, update the field. This gates future task design: tasks may target any level ≤ `highest_level_reached`.

### 11. Write Retrospective

Write an honest retrospective. Two mandatory parts:

**Part A — Quality assessment**

*Process quality*: Was the task design clear? Was the scaffolding well-calibrated? Did tests or evaluation criteria catch real failure modes? Were hints ordered correctly?

*Teaching quality*: Were explanations accurate and well-ordered? Did the background build genuine understanding? What did the learner ask that the task should have answered proactively?

*Sections*: (1) What Worked Well — specific, with evidence; (2) What Could Improve — specific, actionable, with evidence; (3) Suggested Changes — concrete edits naming the target file and change; (4) Teaching Quality — separate assessment of explanations given this session.

**Part B — Procedural trace**

Re-read this document before constructing the trace. Then trace the session against each step using evidence from the conversation — not from intent or assumption. For each step, record exactly what happened. Surface divergences explicitly.

Mark the retrospective as pending review. Integrated retrospectives are marked as such but never deleted — the history of what was observed and when has permanent value.

---

## Evaluation Procedure

Evaluations probe stability across multiple nodes — breadth over depth. They are the primary mechanism for detecting illusions of competence at the system level: high recorded stability on nodes the learner can no longer reliably perform.

**Structure**: problems span several nodes, each targeting a specific level. Concept masking is inherent — problems are presented without announcing which concept is being assessed. Performance on each item updates `stability_by_level` using the standard update rules with a larger α on failure: no scaffolding means failure is stronger evidence of genuine instability.

**Scope**: a single evaluation typically covers 3–7 nodes.

**Scheduling**: pseudorandom, weighted by time since last contact and current stability at the levels being probed. Unpredictability prevents the learner from specifically preparing, which would inflate stability estimates.

**Procedure**:

1. Load State — read current learner state as in Step 1 of the practice session procedure.
2. Select scope — choose 3–7 nodes; weight by time since last contact and current stability at the levels to be probed.
3. Design problems — one problem per node, each targeting a specific level. Do not name the concept under assessment.
4. Run assessment — the learner works without AI integration tiers, hints, or escalation. A full unassisted attempt is required for each problem.
5. Apply updates — apply the standard update rule using a larger α on failure. Evaluation stability updates are automatic and do not require learner approval.
6. Update last_contact — record contact for all assessed nodes.
7. Update highest_level_reached — if any node was assessed at a new level.
8. Log the session — record as type Evaluation, listing nodes assessed and outcomes.

---

## Review Procedure

Reviews re-activate concepts absent from the curriculum, maintaining stability before it decays. Unlike practice sessions, reviews do not use the training loop and do not update stability.

**Format**: short — 5 to 10 minutes. The format reflects that this is a study module, not a test:
- Re-reading a key source section
- Writing a one-paragraph reconstruction from memory (generative-linguistic)
- Working a single minimal example
- Answering a reconstructive question about the concept

Generative-linguistic and reconstructive modes are preferred over receptive-only — they produce stronger retention for a given time investment (see model.md §Learning Modes).

**Scheduling**: dynamic, driven by recency rather than instability — distinct from the resurfacing distribution (stability.md §Resurfacing Distribution), which is driven by instability. Selection probability increases with time since last contact of any kind.

> P(select node i for review) ∝ time_since_last_contact(i)

A high-stability node that has not appeared recently is a strong review candidate — it would not appear in the resurfacing distribution at all.

**Procedure**:

1. Select node — highest P(i) ∝ time_since_last_contact(i) among nodes absent from recent sessions.
2. Select format — choose one format appropriate to the concept and the learner's frontier (see model.md §Learning Modes). Prefer generative-linguistic or reconstructive over receptive.
3. Complete the study module — 5–10 minutes. No training loop, no adversarial expansion.
4. Update last_contact — record contact. Do not update stability.
5. Escalate if needed — if the review reveals unexpected failure, create an active issue and schedule a practice session on this concept within the next two sessions. Do not continue treating it as a review.

---

## Project Nodes

A project node is a comprehensive, open-ended task requiring the learner to integrate concepts from multiple nodes — potentially across domains — into something practically useful. The goal is not to practice a specific technique but to produce a coherent artifact or solution that requires many techniques working together.

**Characteristics**:
- **Open-ended**: no single correct solution; the learner makes design and implementation choices and must justify them
- **Practical**: grounded in a realistic scenario with a concrete deliverable — not an abstract exercise
- **Integrative**: requires concepts from multiple nodes that have been previously practiced; a project that could be completed without drawing on prior learning is scoped too narrowly
- **Comprehensive**: larger in scope than a standard task; expected to take significantly more time and may span multiple sessions if needed

**Relationship to the concept graph**: a project node spans a region of the graph, not a single concept node. Upon completion, stability updates are applied to all concept nodes substantively exercised. Nodes where the learner struggled receive a drop; nodes handled fluently receive a slow gain.

**Scheduling**: pseudorandom, weighted by two conditions:
1. Coverage threshold — enough nodes across enough domains have been practiced to support genuine synthesis; a project scheduled too early produces shallow work because the learner lacks the prerequisite range
2. Recency — time since the last project node; projects should not cluster together or crowd out practice sessions

**Format**:
- A concrete scenario and deliverable are specified, but the approach is not
- Source material is provided as it would be in real work — documentation, references, specifications — without indicating which parts are relevant; the learner must identify what they need
- The training loop is not applied; there is no structured prediction step or AI interrogation phase
- AI may act as a collaborator (answering factual questions, reviewing intermediate work) but must not drive the design or decomposition — that is the learner's responsibility
- Review after completion focuses on the quality of integrative reasoning: were the right concepts applied in the right places, were tradeoffs acknowledged, does the result hold together as a coherent whole

---

## State Tracking

### Coverage Summary

Maintained across all domains:

| Domain | Attempted | Avg Stability | Last Attempted | Avg Confidence |
|---|---|---|---|---|

### Confidence Scale

| Rating | Meaning |
|---|---|
| 1 — Low | Reached Tier 2 or Tier 3; solution felt unclear after finishing |
| 2 — Medium | Used Tier 1 pointer or minor reference; understood the result |
| 3 — High | Completed at Tier 0; could explain it to someone else |

### Session Log

Per-session entries record: task ID and title, domain(s), difficulty tier, date, confidence, and notable issues observed. This log is append-only — entries are never modified retroactively.

**Difficulty tier** is a combined statistic: task complexity (number of components, coordination required, breadth of knowledge needed) plus the dependency depth of the primary node exercised (its distance from the root in the concept graph). Higher values on either dimension increase the tier.

### Resurfacing

Topics are selected for resurfacing using the continuous probability distribution defined in stability.md §Resurfacing Distribution. Resurfaced tasks must present the concept in new context or with a new composition requirement — not a repeat of the original.

---

## Retrospective Review

Retrospective review is **user-triggered** — initiated when the learner decides to examine accumulated sessions, not on a fixed schedule.

When a review session begins:

1. Read all retrospectives with pending review status
2. Group suggested changes by tag and target document
3. Identify patterns — the same issue appearing across three or more retrospectives is systemic, not a one-off; treat it as a curriculum or procedure design problem
4. Present a prioritized change list
5. For each approved change: update the target document, mark the retrospective as integrated with date
6. Commit integrated changes

The review does not delete retrospectives. Observational history is permanently valuable.

### Retrospective Tags

| Tag | Meaning |
|---|---|
| `scaffold` | Issues with task structure or setup |
| `test-design` | Coverage gaps or incorrect expected evaluation criteria |
| `hint-depth` | Hints too vague, too revealing, or misordered |
| `presentation` | Format, section clarity, or wording issues |
| `teaching` | Quality of explanations given during the session |
| `time-estimate` | Task took significantly more or less than estimated |
| `cross-domain` | Cross-domain synthesis quality issues |
| `procedural-compliance` | Session procedure steps skipped, reordered, or done incompletely |
| `context-recovery` | Compaction occurred and affected the session |

---

## Adaptation Mechanisms

The curriculum adapts based on accumulated state. These are the primary triggers:

**Difficulty adjustment**: if average confidence over the last N sessions in a domain is consistently 3, increase the difficulty tier. If consistently 1, reduce it or add prerequisite reinforcement before continuing.

**Domain rebalancing**: if one domain falls behind the median by more than the balance threshold, it becomes eligible for forced selection regardless of variety rules.

**Dependence alarm**: if reasoning or structuring dependence is detected on the same concept across multiple sessions (tier 2 or 3 consistently reached), reduce the concept's stability score and generate a targeted task using concept masking or open-ended design rather than continuing with standard progression.

**Plateau detection**: if a concept's stability is high but failures continue, the learner is pattern-matching rather than understanding. Respond with a novel framing that breaks the familiar surface pattern, or a composition task that requires genuine comprehension.

**Regression detection**: if a concept whose stability at the practiced level was previously above 0.7 shows new failures, treat it as a new active issue — do not assume prior mastery is still intact. Re-enter the concept at the level appropriate to the new failure mode, which may be different from the original failure mode.
