Status: Draft
Document: WTE-100
Version: 0.1
Authors:
- Architecture Team
Last Updated:
2026-07-20
---

# Purpose

This document provides a consolidated view of the relationships between architectural concepts already defined by WTE. It introduces no new architectural rules. It exists solely to improve readability and architectural consistency.

Architectural constraints are consolidated in [WTE-101 Architectural Invariants](WTE-101-Architectural-Invariants.md).
Architectural layers organize existing concepts only. They do not introduce additional behaviour.
Structural dependencies and execution flow are distinguished by [ADR-0007](../decisions/ADR-0007-Execution-Flow-Is-Independent-From-Structural-Dependencies.md).

# Scope

- [Language](WTE-003-Language.md)
- [Analysis Layer](WTE-004-Analysis-Layer.md)
- [Analysis Unit](WTE-005-Analysis-Unit.md)
- [Writing System](WTE-006-Writing-System.md)
- [Representation Mapping](WTE-007-Representation-Mapping.md)
- [Transformation](WTE-008-Transformation.md)
- [Learning Strategy](WTE-009-Learning-Strategy.md)
- [Learning Profile](WTE-010-Learning-Profile.md)

# Relationship Overview

```text
Language
↓
provides
↓
Analysis Layer
```

---

```text
Analysis Layer
↓
defines
↓
Analysis Unit
```

---

```text
Analysis Unit
↓
is represented by
↓
Writing System
```

---

```text
Writing System
↓
participates in
↓
Representation Mapping
```

---

```text
Representation Mapping
↓
is consumed by
↓
Transformation
```

---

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

# Relationship Table

| Source | Relationship | Target |
|---------|--------------|--------|
| Language | provides | Analysis Layer |
| Analysis Layer | defines | Analysis Unit |
| Analysis Unit | is represented by | Writing System |
| Writing System | participates in | Representation Mapping |
| Representation Mapping | is consumed by | Transformation |
| Learning Strategy | selects | Analysis Layer |
| Learning Strategy | selects | Writing System |
| Learning Strategy | may select | Transformation |
| Learning Profile | provides context for | Learning Strategy |

# Architectural Layers

## Execution Layer

Contains:

- Learning Profile
- Learning Strategy

Purpose:
Select and coordinate architectural components to achieve an educational objective.

---

## Core Domain

Contains:

- Language
- Analysis Layer
- Analysis Unit
- Writing System
- Representation Mapping
- Transformation

Purpose:
Define the educational transformation model.

---

## Infrastructure Layer

Contains:

- Parser
- Renderer

Purpose:
Execute processing defined by higher architectural layers.

Parser and Renderer are infrastructure components even though their specifications have not yet been created.

# Dependency Direction

```text
Execution Layer
↓
Core Domain
↓
Infrastructure Layer
```

- Execution control flows downward.
- Structural dependencies are defined by the specification.
- Core Domain remains independent from Execution Layer and Infrastructure Layer.

# Component Position

| Component | Layer |
|----------|-------|
| Learning Profile | Execution Layer |
| Learning Strategy | Execution Layer |
| Language | Core Domain |
| Analysis Layer | Core Domain |
| Analysis Unit | Core Domain |
| Writing System | Core Domain |
| Representation Mapping | Core Domain |
| Transformation | Core Domain |
| Parser | Infrastructure Layer |
| Renderer | Infrastructure Layer |

# Architectural Principles

- Execution Layer coordinates.
- Core Domain defines architecture.
- Infrastructure Layer executes processing.
- Execution control flows downward.
- Structural dependencies are defined by the specification.

# Relationship Principles

- Relationships already defined by accepted specifications remain authoritative.
- This document summarizes relationships only.
- If a conflict exists, the original specification and Accepted ADR take precedence.
- This document must always remain synchronized with the specification.
