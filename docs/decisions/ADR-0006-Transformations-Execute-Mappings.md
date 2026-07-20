Status: Accepted

# Title

Transformations Execute Representation Mappings

# Context

Representation knowledge and execution are separate architectural concerns.

# Decision

Transformations execute conversions by consuming Representation Mappings.

Transformation logic does not contain mapping definitions.

# Consequences

This decision:

- separates behaviour from knowledge;
- enables reusable mappings;
- simplifies testing;
- allows different execution engines to reuse identical mapping definitions.
