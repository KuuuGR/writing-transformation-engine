Status: Accepted

# Title

Representation Mappings Are Declarative

# Context

Knowledge describing relationships between Writing Systems should remain separate from the execution of transformations.

Embedding mapping knowledge inside transformation logic would tightly couple data and behaviour.

# Decision

Representation Mappings contain declarative correspondence between Writing Systems.

Representation Mappings do not perform transformations.

Transformations consume Representation Mappings.

# Consequences

This decision:

- separates knowledge from execution;
- allows multiple transformations to reuse the same mapping;
- enables independent validation of mapping definitions.
