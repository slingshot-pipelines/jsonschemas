# AGENTS.md

## Adding a new schema

Schemas reference each other by absolute `raw.githubusercontent.com/.../main/...` URLs, so a reference only resolves once the referenced schema exists on `main`.

**If a PR adds a new schema file, it must not also add a reference to that schema.** Split the work into two separate PRs, in this order:

1. **First PR:** add the new schema file only.
2. **Second PR:** add the `$ref` to the new schema (for example, from a component type schema or `component.schema.json`), after the first PR has merged.

This applies to every kind of reference, including `$ref`s in `properties`, `allOf`/`if`/`then` blocks and `dependentSchemas`.
