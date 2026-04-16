# Graph — Decomposition and Maintenance

---

The concept graph is defined in model.md §The Concept Graph. This document covers construction and ongoing maintenance of the graph structure.

## Decomposition: Identifying Nodes

A node represents a concept cluster: a coherent unit of knowledge or skill that can be practiced, evaluated, and tracked independently. The right granularity is the level at which a failure mode can be named precisely. If a node is too coarse ("understands networking"), its frontier is unactionable. If too fine ("knows that TCP uses a three-way handshake"), it cannot be meaningfully practiced in isolation.

A useful test: can you write a task that exercises this node and only this node at L1 (see spiral.md §Abstraction Levels)? If not, the node is probably either too broad (split it) or too narrow (merge it with a sibling).

## Decomposition: Identifying Edges

Edges encode prerequisite relationships: node A → node B means A must be attempted before B is introduced. Edges are not the same as conceptual similarity — two closely related concepts may have no prerequisite relationship if either can be understood independently.

Bias toward fewer edges. Over-constraining the graph delays introduction of concepts unnecessarily and makes the curriculum harder to balance across domains.

## Decomposition: Domain Structure

Group nodes into domains. Domains provide breadth structure; the dependency graph within each domain provides depth structure. Domains should cover distinct areas of expertise such that mastery requires progress across all of them.

No domain should fall significantly behind others in coverage. Systematic gaps in one domain compound: later cross-domain synthesis tasks will be impaired, and the learner will tend to avoid the gap rather than fill it.

## Graph Maintenance

The graph is revised as evidence accumulates. Three operations:

- **Add** — when a failure reveals a gap that has no existing node to capture it
- **Split** — when a concept that appeared atomic turns out to have distinct sub-competencies that fail independently
- **Merge** — when two nodes are never independently exercised and always co-occur in failures

Graph decomposition is a design act; maintenance is a responsive act. Both are ongoing.
