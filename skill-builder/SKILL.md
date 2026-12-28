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

Trim and count full versions with one tokenizer. Validate YAML, paths and links.

For each draft, a fresh authorized agent must independently test every criterion against baseline (original or first working draft, initially no skill). Simulate normal, edge, nontrigger and unsafe cases.

Test every creation and update in fresh ephemeral read-only Codex chats without memory, routing hints, duplicate installs or delegation. Expose the draft. Omit its name from prompts. Stop probes before execution. Require trace evidence of draft loading for a natural request only, never a separate near miss. Clean up. Block release on failure or uncertainty.

Keep the shortest compliant version preserving functionality and safety. Compression must save tokens. Missing counts or independent tests? Preserve baseline and return drafts only. Report counts, tests and gaps. Install or publish only on request.
