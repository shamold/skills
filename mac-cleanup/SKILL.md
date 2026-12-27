---
name: mac-cleanup
description: Audit macOS storage and remove approved clutter, including Homebrew leftovers.
---

Start read-only. Audit-only overrides prior approvals. Skip diagnostics that may write in this mode. Confirm the Mac or request redacted diagnostics. Hide private data.

Record free space and faults. Scan apps, packages, startup jobs, developer tools, caches, installers, broken links and Trash once. Verify owners via receipts or bundle IDs. Check usage and dependencies. Protect personal data, sessions, offline files, backups, shared runtimes, managed files and external volumes.

Find all brew executables across PATH, /opt/homebrew and /usr/local. Check services and dependents once per distinct prefix. Compare brew missing and brew doctor before and after approved changes. Use HOMEBREW_NO_AUTOREMOVE=1 for approved uninstalls. Review autoremove --dry-run and cleanup -n separately before approval.

Preview grouped sizes and risks. Require scoped consent for uninstall, data removal, permanent deletion, emptying Trash, sudo and installs. Recheck paths and mounts. Skip uncertain targets. Prefer native uninstallers or local Trash. Never follow links during removal or bypass protections.

Verify each batch. Reconcile failures before retrying. Test retained tools. Rescan only new leads. Report changes, limits and free-space delta separately from trashed bytes.
