Status: Accepted

# Title

Execution Flow Is Independent From Structural Dependencies

# Context

During the review of the architectural layering it became apparent that infrastructure components reference domain concepts while remaining controlled by higher-level orchestration.

This is intentional.

The architecture therefore distinguishes structural references from execution control.

# Decision

WTE distinguishes two independent architectural concerns.

## Structural Dependency

Structural dependencies describe which architectural concepts a component must understand in order to perform its responsibility.

Structural dependencies are permitted across architectural layers whenever required by the specification.

Examples include:

- Parser references Language.
- Parser references Analysis Layer.
- Parser produces Analysis Units.
- Renderer references Writing System.

These structural references do not imply architectural control.

## Execution Flow

Execution flow defines which component makes architectural decisions.

Execution decisions always flow downward.

Learning Strategy selects:

- Analysis Layer;
- Writing System;
- Transformation.

Parser, Transformation and Renderer execute those decisions.

Infrastructure components must never make architectural decisions independently.

# Consequences

This decision:

- separates knowledge from control;
- removes ambiguity regarding architectural layering;
- permits infrastructure components to reference domain concepts;
- preserves Learning Strategy as the architectural coordinator.
