# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([TheBusyBiscuit-plugin-archive/CommandOverride](https://github.com/TheBusyBiscuit-plugin-archive/CommandOverride)) and in this fork's git history.

## [1.8-lakuna.1] — 2026-12-03

Unofficial port of [TheBusyBiscuit-plugin-archive/CommandOverride](https://github.com/TheBusyBiscuit-plugin-archive/CommandOverride) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Bukkit 1.14.2 -> Paper API 1.21.1; Java 21; PlaceholderAPI updated to 2.11.6; CS-CoreLib2 used as in the original (via jitpack).
- The upstream auto-updater (CS-CoreLib2 BukkitUpdater) is no longer started, and the bundled config's auto-update now defaults to false.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
