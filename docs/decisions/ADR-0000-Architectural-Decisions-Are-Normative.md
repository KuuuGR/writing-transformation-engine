Status: Accepted

# Title

Architectural Decisions Are Normative

# Context

As the WTE specification grows, architectural decisions and specification documents may temporarily diverge.

The project requires a clearly defined hierarchy of authority so that contradictions can be resolved consistently.

# Decision

Accepted ADRs are the authoritative source of architectural decisions.

If an Accepted ADR conflicts with an unresolved TODO or an undecided statement in a specification document:

- the ADR takes precedence;
- the conflicting TODO must be removed or rewritten;
- the specification must be updated to align with the accepted decision.

Architectural conflicts between two Accepted ADRs must never be resolved automatically.

They must always be reported to the architects.

# Consequences

This decision establishes:

- one authoritative source for architectural decisions;
- predictable evolution of the specification;
- automatic retirement of TODOs once an architectural decision has been accepted.
