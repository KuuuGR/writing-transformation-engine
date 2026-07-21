Status: Draft

# Architecture Principles

# Purpose

These principles describe the fundamental rules that govern the WTE architecture without describing implementation.

Specification work follows the [Specification Maintenance](Specification-Maintenance.md) standard.
The authority of Accepted ADRs is established by [ADR-0000](../decisions/ADR-0000-Architectural-Decisions-Are-Normative.md).
Architectural constraints are consolidated in [WTE-101 Architectural Invariants](../specification/WTE-101-Architectural-Invariants.md).
Structural dependencies and execution flow are distinguished by [ADR-0007](../decisions/ADR-0007-Execution-Flow-Is-Independent-From-Structural-Dependencies.md).

## Documentation First

Documentation precedes implementation.

Status: Draft

## Cursor Is the Scribe

Cursor documents decisions. Cursor never invents architecture.

Status: Draft

## Unknown Means TODO

Missing information becomes TODO. Never invent missing concepts.

Status: Draft

## Stable Terminology

Every architectural concept must have exactly one canonical name. Avoid synonyms unless explicitly defined.

Status: Draft

## Separation of Concerns

Architectural responsibilities should remain clearly separated. Specific responsibilities are TODO.

Status: Draft

## Implementation Independence

The specification must remain independent of any programming language, framework, or UI technology.

Status: Draft

## Evolution Through Specification

Architecture evolves by updating the specification, not by reverse-engineering implementation.

Status: Draft
