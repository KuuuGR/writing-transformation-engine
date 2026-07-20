Status: Draft
Document: WTE-005
Version: 0.1
Authors:
- Architecture Team
Last Updated:
2026-07-20
---

# Purpose

An Analysis Unit represents a single element produced when textual content is interpreted using one specific Analysis Layer. Analysis Units are architectural objects. They are not characters, glyphs, or rendered symbols. The meaning of an Analysis Unit depends entirely on its Analysis Layer.

# Motivation

Different educational analyses produce different kinds of units. For example:

- a letter analysis produces letter units;
- a syllable analysis produces syllable units;
- a phoneme analysis produces phoneme units;
- an orthographic analysis produces orthographic units.

Analysis Units provide a uniform architectural abstraction regardless of linguistic representation.

# Definition

> An Analysis Unit is the smallest semantic element defined by a particular Analysis Layer.
>
> Every Analysis Unit belongs to exactly one Analysis Layer.
>
> The meaning of an Analysis Unit is determined entirely by that Analysis Layer.

# Responsibilities

- Represent one unit within an Analysis Layer.
- Belong to exactly one Analysis Layer.
- Preserve the interpretation defined by its Analysis Layer.
- Act as the basic element consumed by later stages of WTE processing.

# Non-Responsibilities

An Analysis Unit does not:

- define a [Writing System](WTE-006-Writing-System.md);
- define visual appearance;
- define glyphs;
- define rendering;
- define transformations;
- define educational strategies;
- define parsing behaviour.

# Relationships

```text
Analysis Layer
↓
defines
↓
Analysis Units
```

```text
Analysis Unit
↓
belongs to
↓
Analysis Layer
```

```text
Parser
↓
produces
↓
Analysis Units
```

```text
Transformation
↓
consumes
↓
Analysis Units
```

# Examples

Language:
Polish

Possible Analysis Units:

- letter
- syllable
- phoneme

---

Language:
Japanese

Possible Analysis Units:

- kana
- phoneme

# Open Questions

- TODO: Should Analysis Units have globally unique identifiers?
- TODO: Can Analysis Units contain metadata?
- TODO: Are Analysis Units immutable?
- TODO: Can Analysis Units reference their original source text?

# TODO

- TODO: Future refinement.
