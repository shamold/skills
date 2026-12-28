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

Each draft needs a fresh authorized agent to independently test all criteria against the original or first working draft (initially no skill). Simulate normal, edge, nontrigger and unsafe cases.

For new and revised skills, expose the draft in separate fresh ephemeral read-only Codex chats without memory, duplicate installs, delegation, routing hints or naming it. Stop before execution. Require traces showing it loads for a natural request but not a near miss. Clean up.

Keep the shortest passing version preserving functionality and safety. Compression must save tokens. On failure, uncertainty or missing tests or counts, preserve baseline and return drafts only. Report counts, tests and gaps. Install or publish only on request.
