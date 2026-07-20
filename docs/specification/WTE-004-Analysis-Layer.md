Status: Draft
Document: WTE-004
Version: 0.1
Authors:
- Architecture Team
Last Updated:
2026-07-20
---

# Purpose

An Analysis Layer defines one valid way of interpreting the textual content of a particular Language. An Analysis Layer does not transform text. It defines how text is divided into Analysis Units.

# Motivation

Different educational goals require different interpretations of the same text. Examples include:

- letter-based analysis;
- orthographic-unit analysis;
- phoneme analysis;
- syllable analysis.

A Language may support one or more Analysis Layers. WTE itself does not define which layers exist.

# Definition

> An Analysis Layer defines one valid interpretation of textual content for a specific Language.
>
> It specifies how text is segmented into Analysis Units.
>
> Multiple Analysis Layers may coexist for the same Language.

# Responsibilities

- Define one valid analysis of textual content.
- Specify how text is segmented into [Analysis Units](WTE-005-Analysis-Unit.md).
- Belong to exactly one Language.
- Remain independent from [Writing Systems](WTE-006-Writing-System.md).
- Remain independent from educational strategies.

# Non-Responsibilities

An Analysis Layer does not:

- define glyphs;
- define writing systems;
- define rendering;
- define transformations;
- define learning strategies;
- perform parsing itself.

# Relationships

```text
Language
↓
provides
↓
Analysis Layer
```

```text
Analysis Layer
↓
segments text into
↓
Analysis Units
```

```text
Analysis Layer
↓
may be used by
↓
Parser
```

```text
Analysis Layer
↓
is independent from
↓
Writing System
```

# Examples

Language:
Polish

Possible Analysis Layers:

- Letter
- Orthographic Unit
- Phoneme

---

Language:
Japanese

Possible Analysis Layers:

- Kana
- Phoneme

# Open Questions

- TODO: Can Analysis Layers be extended by plugins?
- TODO: Should Analysis Layers have stable identifiers?
- TODO: Should one Analysis Layer be designated as the default?

# TODO

- TODO: Future refinement.
