---
name: mac-cleanup
description: Audit macOS storage and remove approved clutter, including Homebrew leftovers.
---

Start read-only. Audit-only overrides prior approvals and forbids diagnostics that may write. Confirm the Mac or request redacted diagnostics. Hide private data.

Record free space and faults. Scan apps, packages, startup jobs, developer tools, caches, installers, broken links and Trash once. Verify ownership, usage and dependencies. Before recommending app remnant removal, cross-check bundle IDs and installer receipts against executable presence and loaded jobs. Enabled does not mean loaded. Protect personal data, sessions, offline files, backups, shared runtimes, managed files and external volumes.

Find every brew on PATH, /opt/homebrew and /usr/local. Check services and dependents once per prefix. Compare brew missing and brew doctor before and after approved changes. Uninstall with HOMEBREW_NO_AUTOREMOVE=1. Review autoremove --dry-run and cleanup -n separately before approval.

Preview grouped sizes and risks. Require scoped consent for uninstall, data removal, permanent deletion, emptying Trash, sudo and installs. Recheck paths and mounts. Skip uncertain targets. Prefer native uninstallers or local Trash. Never follow links during removal or bypass protections.

Verify each batch and test retained tools. Stop until failures are reconciled. Rescan only new leads. Report changes, limits, free-space delta and bytes trashed separately.
