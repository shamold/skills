---
name: mac-cleanup
description: Audit macOS storage, clean approved clutter and verify results. Include Homebrew if present.
---

# Mac cleanup

Verify the target Mac. Without access, request redacted diagnostics. Honor audit-only requests. Never expose private files or secrets.

1. **Survey once, read-only.** Baseline free space and faults. Scan apps, packages, startup jobs, developer tools, caches, installers, links and local Trash.
2. **Investigate leads.** Confirm ownership via bundle IDs or receipts. Check active use, projects, dependencies and embedded runtimes. Caches may hold sessions or offline data. Skip uncertain targets.
3. **Batch decisions.** Preview scope, size and tradeoffs. Distinguish uninstall, data removal and emptying Trash. Reuse scoped approvals. Require explicit consent for permanent deletion, sudo or installs.
4. **Clean.** Protect personal data, backups, shared tools, managed files and external volumes. Recheck paths, owners and mounts. Prefer native uninstallers and dry runs. Stage ordinary files in local Trash. Never follow links during deletion or bypass protections.
5. **Verify each batch.** Reconcile partial changes before retrying. Repeat only for new leads. Test retained tools. Report changes, limitations and measured free-space gain separately from Trash.

Check Homebrew via PATH, `/opt/homebrew` and `/usr/local`. Skip if absent. Per installation, check dependents and services. Uninstall with `HOMEBREW_NO_AUTOREMOVE=1`. Review `autoremove --dry-run` and `cleanup -n` before approved changes. Compare `brew missing` and `brew doctor` before and after.
