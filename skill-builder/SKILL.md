---
name: skill-builder
description: Create, test or shorten reusable agent skills (SKILL.md) from workflows or examples.
---

First define triggers, exclusions and testable criteria. Ask only blocking questions. Strip private details and prior approvals. Preserve existing interfaces.

Default to slug/SKILL.md. Match slug to folder (1-64 lowercase ASCII letters or digits, single internal hyphens allowed).

```yaml
---
name: slug
description: "Purpose and triggers (max 1024 characters)."
---
```

Keep nonobvious decisions, safeguards, recovery and verification. Link optional details. Script repeatable work only when useful.

Validate YAML, paths and links. Safely test a typical request, edge case and near miss (no trigger) against the original or no skill. Trim, retest each criterion and restore lost checks. Report gaps and measured savings if available. Install or publish only on request.
