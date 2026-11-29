---
name: complementary-plugins
description: List and install plugins that complement snap-it: backup-planner, system-recovery-mode. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `snap-it` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `backup-planner` | `danielrosehill` | Plan, document, and implement a backup and data-protection strategy for the current project — from architecture discovery through script generation… | https://github.com/danielrosehill/Claude-Backup-Planner-Plugin |
| `system-recovery-mode` | `danielrosehill` | AI-assisted Linux system recovery — slash commands and agents (diagnose, logs, network, disk, services, packages) for diagnosing and fixing a broken… | https://github.com/danielrosehill/Claude-System-Recovery-Mode |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install backup-planner@danielrosehill
   claude plugins install system-recovery-mode@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- snap-it takes local snapshots before risky changes, backup-planner covers off-machine protection.
- snap-it takes the snapshot first, system-recovery-mode repairs the system if a change breaks it.
