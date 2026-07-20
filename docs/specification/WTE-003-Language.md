Status: Draft
Document: WTE-003
Version: 0.1
Authors:
- Architecture Team
Last Updated:
2026-07-20
---

# Purpose

The Language concept exists within WTE because every transformation begins with a Language, and only a language knows how its text can be analyzed.

# Motivation

Different languages organize written text differently. WTE itself must never contain language-specific knowledge. Instead, every supported language provides its own model.

# Definition

> A Language defines how textual content can be analyzed.
>
> It provides one or more Analysis Layers that describe valid ways of interpreting the text.
>
> A Language does not define how the text is represented visually.

# Responsibilities

- Provide one or more [Analysis Layers](WTE-004-Analysis-Layer.md).
- Define which analyses are valid for the language.
- Provide language-specific parsing rules.
- Remain independent from visual representation.

# Non-Responsibilities

A Language does not:

- define writing systems
- define glyphs
- define fonts
- define rendering
- define educational strategies
- perform transformations

# Relationships

```text
Language
↓
provides
↓
Analysis Layer
```

---

```text
Language
↓
may be used by
↓
Parser
```

---

```text
Language
↓
is independent from
↓
Writing System
```

# Examples

Polish

Possible Analysis Layers:

- Letter
- Orthographic Unit
- Phoneme

---

English

Possible Analysis Layers:

- Letter
- Orthographic Unit
- Phoneme

# Open Questions

- TODO: Can Analysis Layers be added by extensions?
- TODO: Should Language metadata be standardized?

# TODO

- TODO: Future refinement.
