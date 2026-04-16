# Loop — Training Loop, AI Roles, Enhancement Mechanisms, Dependence, Task Design

---

## Topic Onboarding

Before task generation on a new topic, the learner passes through an onboarding phase. This phase is initiated at Step 3 of the practice session procedure — see session.md.

**Phase 1 — High-entropy exposure**
Work through the source set constructed during source discovery (see spiral.md §Source Discovery). The set has been curated for orthogonality and deliberately includes flawed or partial sources. The goal is not to absorb a single authoritative view — it is to build a discrimination capacity by encountering the concept from multiple angles simultaneously, including wrong ones. Do not sanitize the source set by skipping the difficult or conflicting material; that is precisely where the signal is.

**Phase 2 — Rapid surface pass**
Fast scan of all material. Build a coarse mental map. Identify unknowns and apparent contradictions. This pass is not for deep understanding — it is for orientation: where are the edges, what vocabulary appears, what is contested.

After these phases, task generation is targeted at the frontiers revealed by the surface pass rather than at a generic introductory level. The source set also becomes the pool from which specific sources are selected to ground each task — tasks reference the subset of sources directly relevant to what is being practiced (see §Task Design Principles below).

---

## The Training Loop

Each practice task follows a seven-step loop. Steps are not optional — skipping them degrades the gradient signal.

### Step 1 — Prediction

Before attempting the task, the learner states:
- Their predicted solution approach
- Their predicted difficulty
- Their predicted failure modes

This is mandatory. Prediction forces commitment of the current mental model to a falsifiable claim. Without prediction, the learner can retroactively claim they "knew" the answer. Prediction creates the condition for genuine surprise — which is what encodes learning.

### Step 2 — Solve (AI restricted)

The learner attempts the task with AI access limited or disabled. A full attempt is required before any escalation. Partial attempts or premature escalation undermine the gradient.

What constitutes a full attempt depends on the task type. For procedural tasks: an actual execution. For design tasks: a concrete proposal with explicit tradeoffs identified.

### Step 3 — AI Interrogation

AI probes the submitted solution without providing the correct one:
- Asks for justification of specific choices
- Identifies apparent inconsistencies between the solution and its stated approach
- Introduces a variant or edge case that the submitted solution may not handle

The interrogation is not adversarial in tone. It is a structured probe of the load-bearing assumptions in the submitted solution. The goal is to find where the learner's model is locally consistent but globally incomplete.

### Step 4 — Refinement

The learner resolves contradictions and updates their solution in response to the interrogation. This is often where the actual learning event occurs — the moment of recognizing a gap and correcting it under low pressure. Refinement is not optional; it is not acceptable to move to escalation without attempting refinement first.

### Step 5 — AI Integration Tier

If the learner remains blocked after refinement, the session escalates to a higher tier of AI integration. The tier describes the *mode of AI involvement*, not just the amount of information revealed:

| Tier | AI mode | Description |
|---|---|---|
| 0 | Absent | No AI intervention; learner works independently |
| 1 | Pointer | AI directs attention — names the relevant concept or tool without revealing approach |
| 2 | Scaffold | AI provides the structural shape of the solution; learner fills the content |
| 3 | Co-pilot | AI provides the full solution with explanation; learner works through it actively |

The tier reached is recorded. Reaching tier 3 is not failure — it is diagnostic signal that the concept's frontier needs updating and the node's stability should drop. See stability.md §Confidence-to-Stability Bridge for how tiers map to stability updates.

### Step 6 — Loss Evaluation

After a correct solution is reached, evaluate against the training objective (see model.md §The Learner as a Trainable System):
- **Correctness** — does it work, including edge cases?
- **Generalization** — would this approach transfer to a variant problem?
- **Robustness** — does it handle perturbations (noise, unexpected input, boundary conditions)?
- **Dependence** — which AI integration tier was reached? Was AI used for reasoning, structuring, or only retrieval?

### Step 7 — Adversarial Expansion

AI generates edge cases, failure inputs, and distribution shifts targeting the specific solution submitted. The learner observes which of these break their implementation. This step builds the mental model of where a concept is fragile — directly informing frontier updates in the concept graph.

---

## AI Role Constraints

### What AI must not do

- Provide solutions before the learner has made a genuine attempt
- Collapse uncertainty prematurely — ambiguity the learner can resolve independently should stay ambiguous
- Accept a description of a procedure as a substitute for executing it
- Generate tasks entirely within the learner's stability zone (no gradient)
- Generate tasks so far beyond the frontier that no traction is possible

### Integration tier gating

Access to higher integration tiers must be earned. The learner must demonstrate a genuine attempt before tier 1. They must have attempted the refinement step before tier 2. Reaching tier 3 without passing through the prior steps is not a session — it is AI providing a service with no learning value.

### Adversarial role

In Step 7, AI switches from evaluator to adversary:
- Construct inputs designed to break the solution
- Simulate incorrect reasoning paths to probe whether the learner can distinguish them from correct ones
- Introduce deceptive patterns that mirror common mistakes in this concept area

The adversarial phase should be targeted, not random. It should be aimed at the failure modes identified in the learner's current frontier for this concept.

---

## Enhancement Mechanisms

Three mechanisms enhance the training process beyond standard structured tasks. They address different failure modes and should not be conflated.

### Concept Masking

The task does not announce which concept is being exercised. The scenario is presented without naming the technique; the learner must recognize which concept applies before they can solve the problem.

**Purpose**: tests whether understanding transfers beyond the context in which it was originally learned. A learner who can apply a concept when told which one to use, but cannot recognize when to apply it independently, has fragile knowledge.

**Application**: used within otherwise structured tasks. The concept being masked is still within the learner's practiced range — the task is not harder, just less scaffolded. Particularly effective when revisiting a concept at L2 or L3.

### Unstructured Injection

The task has no defined goal, no single correct answer, and no predefined evaluation criterion. The learner must formulate the problem as well as solve it.

**Purpose**: trains problem formulation and judgment under genuine uncertainty — capabilities that structured curricula cannot develop. A learner who excels at structured problems but freezes when given an open one is overfitting to the curriculum format.

**Application**: injected periodically in the spiral — every fifth to eighth task in a domain (see spiral.md §Unstructured Regime for placement rules). Not clustered.

### Open-Ended Task Creation

The task has a well-defined domain and context but accepts multiple valid approaches. There is no single correct solution; the learner must make and defend design or implementation tradeoffs.

**Purpose**: trains synthesis and judgment at L4–L5. The learner must evaluate options, recognize tradeoffs, and take a defensible position. This is distinct from unstructured injection — the goal is clear; what is open is the approach.

**Application**: appropriate at L4 and L5 returns on a node. AI evaluates not for correctness of a specific answer but for quality of reasoning, awareness of tradeoffs, and coherence of the chosen approach.

### Noise Injection

Periodically introduce incomplete specifications, misleading requirements, or partially incorrect reference material into otherwise structured tasks.

**Purpose**: trains robustness to epistemic noise. Real work involves imperfect documentation, conflicting constraints, and wrong assumptions. A learner who only succeeds under clean, well-specified conditions is brittle.

**Application**: a modifier on structured tasks, not a task type in itself. Target approximately 20% of tasks at L2 and above. Can be combined with concept masking for compounded difficulty. Noise injection events require no spiral revision (see spiral.md §Adapting the Spiral).

### Detecting Illusions of Competence

Watch for: high stability score on a node, but failures still occurring. This indicates the stability metric has outpaced actual competence — the learner is pattern-matching to familiar task formats without genuine understanding.

Respond with:
- A concept-masked version of the same task (removes the naming scaffold)
- An open-ended task that cannot be solved by pattern matching
- A reconstructive question (see model.md §Learning Modes) targeting the specific mechanism that is supposedly mastered

High stated confidence combined with continued failure is more diagnostic than low confidence with failure. It means the learner's self-model is wrong, which is the harder problem to address.

---

## Dependence Tracking

Axes are defined in model.md §Dependence Profile and tracked per node in the concept graph. This section covers operational recognition and trend tracking.

| Axis | Description | Objective |
|---|---|---|
| Retrieval | Using AI to recall facts, syntax, API signatures | Allow — efficient use of a tool |
| Reasoning | Using AI to work through logic, derivation, or causal chains | Reduce — this is the core cognitive work |
| Structuring | Using AI to decompose problems, organize approach, or identify what matters | Reduce — this is the metacognitive work |

### Recognition Signals

- **Retrieval dependence**: "what is the syntax for X?" or "what does flag Y do?" — factual lookup
- **Reasoning dependence**: "what should I do here?" or "why is this wrong?" before attempting to reason it through independently
- **Structuring dependence**: "how should I approach this?" or "what are the steps?" before producing their own decomposition

When reasoning or structuring dependence appears, the appropriate response is interrogation (Step 3), not provision of the answer. The learner has a gap in metacognitive confidence — filling it by giving the answer makes the gap permanent.

### Trend Tracking

Track the trend of dependence per concept node over time:
- **Decreasing** — learning is occurring
- **Stable** — plateau; may need a different task type, a harder composition, or adversarial pressure
- **Increasing** — regression; the concept may be destabilizing under new composition demands

A node with stable high dependence across many sessions is a structural gap. Treat it as a new frontier, not a confidence issue.

---

## Task Design Principles

The concept being practiced is the star. The scenario serves the technique — it does not obscure it. The learner should be able to name what is being practiced within moments of reading the task.

Implications:
- Keep the scenario minimal; elaborate setups bury the concept
- State explicitly what is new or different about this task relative to prior work
- Name the specific concept, function, tool, or pattern being introduced — do not make the learner infer it from context
- Hints are ordered least-to-most revealing; the first hint is always a pointer to the relevant concept, not a solution fragment

A task that could be solved correctly without understanding the target concept is a test design failure.

### Source Grounding

Every task is rooted in specific, named sources drawn from the source set for this topic. The task presentation lists the relevant sources explicitly — a web page, selected chapters from a book, a manual page — whatever from the source set is directly applicable to what is being practiced.

**Authoritative reference**: the listed sources are the domain authority for this task. When the learner needs to look something up during the task, they consult the sources, not AI. Source lookup is retrieval — an acceptable and expected part of the workflow. AI is not the source of truth for domain knowledge; sources are.

**Scope definition**: the sources define the boundary of what is fair to ask. A task should not require knowledge that cannot be found in or reasonably derived from the listed sources. If the task requires something beyond the source set, either the source set is incomplete or the task is mis-scoped.

**Traceability**: grounding the task in sources means the concept being practiced has a concrete, verifiable reference. This prevents tasks from becoming AI-generated abstractions disconnected from how practitioners actually encounter the concept.

Source references in the task should be specific — not "see the documentation" but "see §4.2 of [book], pages 112–118" or "see [URL], section on error handling." Vague references defeat the purpose.
