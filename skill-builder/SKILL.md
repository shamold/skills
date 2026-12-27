---
name: skill-builder
description: Create, test or shorten reusable agent skills (SKILL.md) from workflows or examples.
---

Define triggers, exclusions and observable pass criteria before drafting. Ask only blocking questions. Strip private details and prior approvals. Preserve existing interfaces.

Default to slug/SKILL.md. Match slug to folder (1-64 lowercase ASCII letters or digits, single internal hyphens allowed).

```yaml
---
name: slug
description: "What it does and when to use it (max 1024 characters)."
---
```

Keep nonobvious decisions, safeguards, recovery and verification. Link optional details. Script repeatable work only when useful.

Validate YAML, paths and links. Safely test a typical request, edge case and near miss (no trigger) against the original or no skill. Trim and retest each criterion. Restore lost checks. Report gaps and measured savings if available. Install or publish only on request.
