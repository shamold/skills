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

Trim against the original or first working draft. Count both in full with one tokenizer. Validate YAML, paths and links.

Have a fresh authorized agent independently test each draft against no skill for initial creation or the baseline for revisions. Simulate normal, edge, nontrigger and unsafe cases. Retest every criterion after changes.

Keep the shortest passing version meeting requirements without functional or safety regressions. Compression alone must save tokens. If counts or independent tests are unavailable, keep baseline and offer drafts only. Report counts, tests and gaps. Install or publish only on request.
