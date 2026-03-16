# Implementation Boundaries

## Runtime Core

- turn loop
- tool orchestration
- completion validation
- failure normalization
- state transitions
- required-action handling
- journaling

## Extension Layers

- policy engines
- hooks
- skills
- commands
- product adapters
- domain adapters

## Product Shell

- UX presentation
- approval surfaces
- settings and preferences
- branding and workflow shortcuts

## Constraint

The runtime core should stay narrow enough that replacing the product shell or policy layer does not require redesigning task semantics.