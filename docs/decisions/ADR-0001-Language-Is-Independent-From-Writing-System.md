Status: Accepted

# Title

Language Is Independent From Writing System

# Context

During architectural design it became clear that language analysis and visual representation are fundamentally different concerns.

# Decision

A Language is responsible only for defining how text can be analyzed.

Writing Systems are responsible only for representing analysis units visually.

Neither concept owns the other.

# Consequences

This separation allows:

- multiple writing systems for one language
- one writing system to support multiple languages
- independent evolution of language modules and writing systems
