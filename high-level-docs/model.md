# Model — Learner, AI Roles, Concept Graph, Learning Modes

---

## The Learner as a Trainable System

The learner is modeled as a system H(θ) where θ represents internal representations — concepts, abstractions, heuristics, and the connections between them.

The training objective is:

> L(θ) = error + λ₁·dependence + λ₂·brittleness − λ₃·generalization

- **error** — correctness, latency, fidelity on tasks
- **dependence** — degree to which the learner outsources cognition to AI rather than constructing representations internally
- **brittleness** — failure rate under noise, variation, or novel framing
- **generalization** — performance on unseen tasks and cross-domain transfer

The goal is not to minimize error alone. A learner who solves problems by leaning on AI has low error but high dependence — that is not learning. The system optimizes the full objective.

---

## AI as Constrained Co-Trainer

AI is not a teacher. It is a constrained co-training system with multiple distinct roles:

| Role | Behavior |
|---|---|
| Curriculum generator | Selects and sequences tasks at the learner's frontier |
| Adversary | Generates edge cases, failure inputs, and distribution shifts |
| Evaluator | Assesses correctness, robustness, and generalization |
| Interrogator | Probes reasoning, surfaces inconsistencies, introduces productive ambiguity |
| Meta-model | Tracks learner state, detects patterns, adapts curriculum |

**Core constraint**: AI must not collapse the learning gradient.
- No solutions before the learner has made a genuine attempt
- No premature resolution of uncertainty
- Information is revealed in stages, not upfront

**The system invariant**: AI expands the search space of learning, but never replaces the internal construction of representations.

---

## The Concept Graph

Learner state is represented as a topologically ordered concept graph. Nodes represent concept clusters; edges represent prerequisite dependencies. This graph is the primary data structure from which the curriculum is derived and against which progress is measured.

For graph construction and maintenance, see graph.md. For stability mechanics and resurfacing, see stability.md.

### Node Schema

Each node contains:

- **id** — unique concept identifier
- **parents** — prerequisite concept ids
- **highest_level_reached** — the maximum abstraction level (L0–L5) at which this concept has been practiced; level is a property of the task, not of the concept itself
- **stability_by_level** — map from each practiced level to a float [0, 1]; initial value 0.5 (see stability.md §Stability Mechanics)
- **frontier** — structured descriptor of the boundary of competence (see below)
- **dependence** — per-axis cognitive attribution: retrieval, reasoning, structuring (see §Dependence Profile below)
- **last_contact** — timestamp of most recent contact of any kind: practice session, evaluation, or review; drives review scheduling

Tasks may target any level ≤ `highest_level_reached`. A node may have `highest_level_reached = L3` while still having low stability at L1 or L2 — the spiral can and should return to reinforce lower levels that have not yet stabilized.

### The Frontier

The frontier is the gradient of the learning system. It is not a single descriptor — it is a structured signal decomposed into three parts:

**1. Failure modes** — typed categories:
- `abstraction_gap` — cannot apply the concept at higher abstraction
- `composition_failure` — concept breaks when combined with others
- `edge_case_break` — fails on boundary conditions
- `performance_misunderstanding` — incorrect mental model of cost or behavior
- `incorrect_generalization` — over- or under-applies the concept in novel contexts

**2. Boundary statement** — 1–2 sentences describing where understanding stops. Examples: "Understands basic routing but fails when middleware chains interact with async error handling." "Can implement the algorithm but cannot reason about time complexity under adversarial input."

**3. Last failure anchor** — a concrete, specific instance: the task, the mistake, the gap. This gives AI a non-vague target for future task generation.

Without this structure, the frontier becomes ambiguous — too vague for AI to act on and inconsistent over time.

### Frontier Evolution

Frontiers are not static:
- **Shrink** as understanding deepens
- **Shift** as new complexity is introduced (old gap closes, new one appears)
- **Split** when a concept decomposes into distinct sub-competencies

Frontier refinement is the observable signal of learning progress. A node whose boundary statement has not changed across multiple sessions is either stagnant or the concept is genuinely mastered — distinguish by testing at L4–L5.

### Dependence Profile

Each node tracks cognitive dependence along three axes:

| Axis | Description | Objective |
|---|---|---|
| Retrieval | Relying on AI to recall facts, syntax, API details | Acceptable — efficiency gain |
| Reasoning | Relying on AI to work through logic or derivation | Reduce — this is the core cognitive work |
| Structuring | Relying on AI to organize approach or decompose problems | Reduce — this is the metacognitive work |

For operational recognition signals and trend tracking, see loop.md §Dependence Tracking.

### Context Compression

The full graph need not be loaded at once. Use selective linearization:

- **Working set**: current topic nodes + immediate dependencies + recently failed nodes + high-centrality nodes
- **Ordering**: by relevance to current task, recency of failure, dependency depth
- **Compact encoding**: one structured block per node (id, level, stability, frontier boundary, failure modes)
- **Frontier-only mode** (tight context): just the boundary statements for active nodes — often sufficient for task generation

---

## Learning Modes

The brain has multiple encoding pathways and retrieval pathways that do not fully overlap. Strong encoding through one channel does not guarantee retrieval through another.

**Root cause of most learning failure**: study time concentrates in receptive modes (reading, watching) while the actual test — or real task — demands generative or procedural modes. The mismatch, not the material difficulty, is usually the problem.

**Core heuristic**: if you cannot explain it without looking at your notes, you do not know it yet. That is diagnostic information — it identifies which generative mode to practice next.

### The Six Modes

| Mode | Encoding channel | Cognitive signature |
|---|---|---|
| Receptive-linguistic | Decoding symbols into meaning | Recognition is enough; vague familiarity masquerades as understanding |
| Generative-linguistic | Constructing language from internal representations | The gap between understanding and articulation becomes visible immediately |
| Auditory / prosodic | Rhythm, emphasis, narrative arc | Delivery and emotional marking are encoded alongside content |
| Spatial / visual | Structure and geometry | If you cannot place it in the structure, you do not understand the structure |
| Kinesthetic / procedural | Implicit / procedural memory | Cannot be acquired through reading; must be executed, not described |
| Reconstructive | Rebuilding under social scrutiny | Vague understanding is immediately exposed; full reconstruction required |

### Mode Selection by Goal

| Goal | Mode(s) to use |
|---|---|
| Initial understanding | Receptive |
| Retention | Generative-linguistic |
| Identifying gaps | Reconstructive |
| Deep storage | Spatial + elaboration (elaboration: connecting new knowledge to existing concepts, examples, and experiences — adding semantic richness to the encoding rather than storing it in isolation) |
| Skill acquisition | Kinesthetic / procedural |
| Test or real-task preparation | Match the mode to the target demand |

### Interaction Design by Mode

Each mode requires a different interaction structure. The consistent skeleton across all modes: (1) stimulus — what AI presents, (2) response format — what the learner must produce, (3) evaluation axis — what is checked, (4) follow-up — the move that pushes from surface response into genuine understanding.

Variety within each mode is essential. A mode used in only one form collapses into a rote pattern the learner optimizes around rather than learns from. The examples below are not exhaustive — they are anchors for a much larger space.

---

**Receptive-linguistic**

Stimulus is material to read or observe. Response is recognition — matching, selecting, identifying. Appropriate at L0–L1 as a first pass; becomes shallow as the only interaction at higher levels.

*Interaction forms:*
- **Comprehension questions**: present a passage or specification; ask what it says, means, or implies in a specific context
- **Error detection**: present a description with a subtle embedded mistake; ask the learner to identify it without being told one exists
- **Comparative recognition**: present two accounts of the same concept; ask the learner to identify the specific claim on which they differ
- **Inference boundary**: present premises explicitly; ask what follows and — critically — what does not follow
- **Sequence identification**: present steps of a process in shuffled order; ask for the correct ordering and the reason each step must precede the next
- **Contextual disambiguation**: present a term used in an unfamiliar context; ask what it means there, as distinct from its default meaning

*The lever*: ask why a wrong answer is wrong. This forces the learner to articulate the decision boundary — which is generative work — and immediately reveals whether the recognition was real or a guess.

---

**Generative-linguistic**

Stimulus is a concept, question, or prompt. Response is produced language — the learner must construct, not recognize. The evaluation axis is accuracy of the reconstruction, not fluency or style.

*Interaction forms:*
- **Own-words explanation**: give a concept; require explanation without using the source's phrasing or the concept's own name
- **Compression**: give a multi-paragraph explanation; require a one-sentence version that preserves the key insight — compression reveals what the learner actually understood
- **Definition inversion**: require a definition precise enough that someone could recognize the concept from it without already knowing what it is
- **Contrast generation**: describe two related concepts without naming them; require the reader to identify which is which from the descriptions alone
- **Level translation**: explain the same concept to three different audiences (novice, peer, domain expert) — the language must change substantively each time, not just in vocabulary
- **Analogy construction**: require an analogy from a completely different domain; then require an explanation of where the analogy breaks down — the breakdown is often more informative than the analogy itself
- **Error annotation**: given a piece of work (code, process description, argument), write comments explaining what each part does and why — forces generative engagement with someone else's structure

*The lever*: when the learner uses a term in their response, ask them to define that term without using it. This chains generative demands recursively and prevents vocabulary from substituting for understanding.

---

**Spatial / visual**

Stimulus is a structural or relational description. Response is placement, layout, or topology — narrated in text since freehand drawing is not available, but the cognitive demand is spatial. If the learner cannot narrate where things go, they cannot draw it either.

*Interaction forms:*
- **Blank structure narration**: describe a system's skeleton (architecture, data structure, network topology); ask the learner to place each component and explain why it belongs there
- **Before/after state**: describe a structure and an operation; ask the learner to describe the resulting structure — what changed, what stayed the same, what moved
- **Path tracing**: given a starting state and a trigger, describe the path execution takes through the structure step by step
- **Dependency mapping**: given N components, describe which depends on which and in which direction — then describe what breaks if one is removed
- **Layer assignment**: describe a set of responsibilities and ask the learner to assign each to the correct layer of a known model (e.g., network stack, MVC, OS abstraction levels), with justification
- **Boundary identification**: describe a system and ask the learner to identify exactly where it ends — what is inside the boundary, what is outside, and what crosses it
- **Anomaly detection**: present a described structure with one component in the wrong place or with a wrong connection; ask the learner to find and fix it

*The lever*: "why does X go there and not here?" Placement without justification is pattern matching, not spatial understanding. The justification reveals the underlying model.

---

**Kinesthetic / procedural**

Stimulus is a problem to solve or a system to operate. Response is execution — not a description of the method, not a plan, but the actual work. This mode cannot be satisfied by talking about what one would do.

*Interaction forms:*
- **Implement from specification**: given a precise specification, produce a working implementation
- **Debug**: given a broken implementation and a description of the failure, find and fix the defect — without being told what kind of defect it is
- **Extend**: given a working implementation, add a new behavior without breaking existing ones — tests whether the learner understands the structure well enough to modify it safely
- **Port**: rewrite an implementation in a different language, paradigm, or framework — forces separation of the algorithm from its surface form
- **Optimize**: given a working but inefficient implementation, improve it without changing observable behavior — requires understanding why the original works
- **Hand trace**: given code or a procedure and a specific input, manually trace execution and predict the output without running it — tests whether the learner's mental model matches the actual mechanism
- **Reverse engineering**: given an output or a behavior, reconstruct the input or the process that produced it
- **Incremental construction**: build a system in stages, where each stage must actually run before the next is added — prevents the habit of writing large amounts of untested code

*The lever*: give a broken or partially-wrong worked example and ask the learner to find and correct the error. This tests procedural pattern recognition — the ability to recognize when something is wrong and why — which is harder and more transferable than forward execution alone.

---

**Auditory / prosodic**

> Not directly implementable in a text-based computerized workflow. Included for completeness and for source sets that include lectures, talks, or recorded material.

Where audio material is part of the source set, bridge to an implementable mode: ask the learner to reconstruct the speaker's argument in writing (converts to generative-linguistic) or to identify the structural claims and their ordering (converts to spatial). The auditory encoding is the input channel; the evaluation uses a different mode's criteria.

---

**Reconstructive**

Stimulus is a request to explain, teach, or justify — addressed to someone who does not already know. Response is a complete reconstruction of the concept from internal representation. There is no source to refer back to; the learner must rebuild from what they have internalized.

*Interaction forms:*
- **Teach the naive student**: AI plays someone encountering the concept for the first time and asks questions a confused beginner would genuinely ask — not to be difficult, but to locate the exact boundary where the learner's model stops
- **Correct the misconception**: AI presents a specific wrong belief about the concept; the learner must correct it without being condescending and without simply asserting the right answer — they must explain why the misconception is wrong
- **Write the FAQ**: identify the three questions someone new to this concept would most likely ask, then answer each — forces the learner to anticipate confusion rather than just explain from their own vantage point
- **Teach the edge case**: explain why the concept breaks or behaves unexpectedly in a specific edge case — not the normal case, which is easier, but the boundary where the mental model fails
- **Analogy audit**: evaluate a provided analogy for the concept — where is it accurate, where does it mislead, and what would someone get wrong if they took the analogy too literally
- **Design the test**: write the questions you would use to assess whether someone else understands this concept — forces meta-awareness of what actually matters and what surface knowledge can fake
- **Socratic defense**: answer a series of increasingly probing follow-up questions where each answer must build on and remain consistent with the previous one — sustained reconstruction under pressure

*The lever*: calibrate the naivety of the AI persona to target the specific suspected gap in the learner's frontier. A naive question aimed precisely at a known weak point is more diagnostic than a general request to explain. The goal is not a complete explanation — it is to locate exactly where the model breaks down.
