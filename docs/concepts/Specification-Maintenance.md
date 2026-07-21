Status: Accepted

# Specification Maintenance

The project scribe documents architectural decisions and maintains the internal consistency of the WTE specification according to the following principles.

## Continuous Consistency

The specification is a living document. Every newly created specification document must be evaluated for its impact on the existing documentation.

## Cross References

Whenever a new specification document is created, verify whether existing documents should reference it. Potential documents to review include:

- Vision
- Glossary
- Domain Model
- Existing Specification Documents
- Architecture Principles
- ADRs
- README

Only add references where appropriate. Do not rewrite existing content unless necessary for consistency.

The [WTE-100 Object Relationships](../specification/WTE-100-Object-Relationships.md) reference must remain synchronized with the specification.
The [WTE-101 Architectural Invariants](../specification/WTE-101-Architectural-Invariants.md) reference must remain synchronized with the specification and Accepted ADRs.
Structural dependencies and execution flow are distinguished by [ADR-0007](../decisions/ADR-0007-Execution-Flow-Is-Independent-From-Structural-Dependencies.md).

## Stable Terminology

Never introduce synonyms for existing architectural concepts. Always reuse the canonical terminology defined by the specification. If terminology appears inconsistent, report the issue instead of resolving it.

## No Silent Architecture Changes

Never redefine accepted concepts. Never extend accepted responsibilities. Never remove architectural constraints. Architectural evolution must always be initiated by the architects.

## Authority of Sources

```text
Accepted ADR
↓
Specification
↓
Glossary
↓
Vision
```

Vision explains why the project exists. Glossary defines terminology. Specification defines architectural concepts. Accepted ADRs establish architectural decisions.

Accepted ADRs override unresolved TODOs.

## Unknown Means TODO

Whenever information is missing:

- create a TODO;
- never invent architecture;
- never infer missing concepts.

## Consistency Before Completeness

Preserving consistency across the specification is more important than documenting every possible detail.

## Architectural Conflicts

If two specification documents appear inconsistent:

- do not resolve the conflict;
- report it in the Completion Report;
- optionally introduce a TODO where appropriate.

## Repository Workflow

```text
Architect Discussion
↓
Architectural Decision
↓
Specification Update
↓
Cross-Reference Review
↓
Consistency Validation
↓
Repository Update
```

## Future Prompt Contract

Every future prompt given to the project scribe is expected to use the following required structure:

- Role
- General Rules
- Specification Maintenance
- Goal
- Tasks
- Constraints
- Completion Report
