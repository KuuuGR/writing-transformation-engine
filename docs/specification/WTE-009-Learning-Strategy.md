Status: Draft
Document: WTE-009
Version: 0.1
Authors:
- Architecture Team
Last Updated:
2026-07-20
---

# Purpose

A Learning Strategy defines how WTE should process textual content for a particular educational purpose. A Learning Strategy selects existing architectural components. It does not create them. A Learning Strategy coordinates execution but does not perform execution.

Architectural position and dependencies are documented in [WTE-100 Object Relationships](WTE-100-Object-Relationships.md).
Structural dependencies and execution flow are distinguished by [ADR-0007](../decisions/ADR-0007-Execution-Flow-Is-Independent-From-Structural-Dependencies.md).
Educational context is provided by [WTE-010 Learning Profile](WTE-010-Learning-Profile.md).

# Motivation

Different educational goals require different processing decisions. For example:

- learning to read;
- pronunciation practice;
- phonemic awareness;
- spelling practice;
- Braille learning.

Although the underlying language remains the same, different architectural components may be selected.

# Definition

> A Learning Strategy defines which architectural components should be used to accomplish a particular educational objective.
>
> A Learning Strategy selects existing components.
>
> It performs no linguistic analysis and defines no representations.

# Responsibilities

- Select an Analysis Layer.
- Select a Writing System.
- Select an appropriate Transformation when necessary.
- Define processing choices for a learning objective.
- Remain independent from implementation.

# Non-Responsibilities

A Learning Strategy does not:

- define Languages;
- define Analysis Layers;
- define Analysis Units;
- define Writing Systems;
- define Representation Mappings;
- perform Transformations;
- perform Parsing;
- perform Rendering.

# Relationships

```text
Learning Strategy
↓
selects
↓
Analysis Layer
```

---

```text
Learning Strategy
↓
selects
↓
Writing System
```

---

```text
Learning Strategy
↓
may select
↓
Transformation
```

---

```text
Learning Profile
↓
provides context for
↓
Learning Strategy
```

Learning Strategy consumes the Learning Profile when selecting architectural components.

# Examples

Possible Learning Strategies:

- Early Reading
- Phoneme Practice
- Pronunciation Training
- Spelling Practice
- Braille Reading

# Open Questions

- TODO: Can strategies inherit from other strategies?
- TODO: Should strategies expose configurable parameters?
- TODO: Can strategies compose multiple transformations?
- TODO: Should strategies define validation rules?
- TODO: Can strategies adapt dynamically during learning?

# TODO

- TODO: Future refinement.
