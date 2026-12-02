# OpenClaw Blackstart

ForgeChainOS black-start recovery baseline — the minimal known-good rebuild state.

**Status:** Draft v0.1 (Dec 2, 2026). Pending Security review.

**Canonical source:** FORGECODEX vault note under `02 - AREAS/Creation Engine` (once written).
**Off-vault copies:** Trello Forge Blackstart board + ForgeChainOS board Build list.

**Director:** Cowork (S77)
**Observer:** Groky
**Executing:** Fixer, Security, Verifier, Clerk, Scout, Hunter, Recon, Privacy

## Hard Requirements

- **H1:** MCP bridge is non-losing on both sides. A drop is a protocol failure.
- **H2:** Power-resume automation on both boxes. Failure to auto-recover is a protocol failure.

## Structure

- `BLACKSTART.md` — Full recovery steps (the document)
- `CHANGELOG.md` — Version history and sync log
- `LICENSE` — MIT

## Sync

This repo, the Trello cards, and the FORGECODEX vault note must stay in sync. Cowork owns the sync. No secrets, credentials, private addresses, or topology-revealing hostnames in any public copy.
