Status: Accepted

# Title

Analysis Units Belong to Exactly One Analysis Layer

# Context

Analysis Units require an unambiguous linguistic interpretation.

Allowing one unit to belong to multiple Analysis Layers would make that interpretation ambiguous.

# Decision

Every Analysis Unit belongs to exactly one Analysis Layer.

The Analysis Layer completely determines the interpretation of the Analysis Unit.

# Consequences

This decision:

- guarantees unambiguous interpretation;
- simplifies transformations;
- keeps linguistic analysis isolated from writing systems.
