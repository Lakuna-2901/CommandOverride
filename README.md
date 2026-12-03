# CommandOverride

Lets server owners override existing commands and define aliases with configurable messages and actions.
---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [TheBusyBiscuit-plugin-archive/CommandOverride](https://github.com/TheBusyBiscuit-plugin-archive/CommandOverride). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **1.8-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Bukkit 1.14.2 -> Paper API 1.21.1; Java 21; PlaceholderAPI updated to 2.11.6; CS-CoreLib2 used as in the original (via jitpack).
- The upstream auto-updater (CS-CoreLib2 BukkitUpdater) is no longer started, and the bundled config's auto-update now defaults to false.
