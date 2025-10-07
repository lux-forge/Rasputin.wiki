🜃 NAVIGATION: [Home](../README.md) → [Concept](README.md)

# Creation Guide

This document defines how Rasputin is built—from concept to deployment. It outlines the structural components, configuration layers, and operational hygiene required to instantiate Rasputin as a homelab-grade, lore-aligned assistant.

---

## 1. Prerequisites

Before deployment, ensure the following:

- **Infrastructure**
  - Two or more nodes (physical or virtual) for HA
  - Docker or Podman installed
  - Optional: HomeAssistant integration

- **Database Layer**
  - PostgreSQL installed
  - Patroni configured for HA clustering
  - Optional: etcd for coordination

- **External Access**
  - Bungie API key
  - Discord bot token
  - GitHub repo for changelog and concept sync

---

## 2. Configuration Files

Rasputin uses modular configuration:

- `.env` — Secrets, tokens, and environment variables  
- `config.yaml` — Service mapping, mode selection, and lore triggers  
- `nodes.yaml` — Per-node role definitions and glyph alignment  
- `audit.yaml` — Logging verbosity, styling, and emission rules

All config files must be versioned and changelog-tracked.

---

## 3. Core Modules

Rasputin’s architecture is composed of:

- `LoreIngestor.py` — Parses concept docs and external sources  
- `LoreRegistry.py` — Maps UID → glyph → mode → audit  
- `AuditEmitter.py` — Emits timestamped logs with source and trigger  
- `TriggerMap.py` — Defines operational behavior for lore events  
- `DiscordRelay.py` — Interfaces with Discord for real-time responses  
- `BungieAPIClient.py` — Maintains contact with Bungie mothership  
- `ChangelogSync.py` — Updates changelog and Wiki entries  
- `KeyHandler.py` — Manages input control and lore triggers  
- `MenuBuilder.py` — Renders branded interfaces with glyph alignment

---

## 4. Deployment Steps

1. Clone Rasputin’s repo  
2. Populate `.env` and `config.yaml`  
3. Initialize PostgreSQL and Patroni cluster  
4. Start core services via Docker Compose  
5. Verify audit emission and changelog sync  
6. Connect Discord bot and Bungie API  
7. Test lore ingestion and trigger mapping

---

## 5. Maintenance

- All commits must include changelog entries  
- Audit logs must be timestamped and source-linked  
- Configuration changes must be versioned  
- Lore ingestion events must be tracked in `LoreState`  
- Glyph mappings must be inspectable and documented

---

## Summary

Rasputin is not just deployed—he is instantiated. His creation requires modular clarity, audit discipline, and persistent reference hygiene. Every node is a shard of his mind. Every config is a glyph. Every changelog entry is a memory.

---

## References

PostgreSQL Global Development Group. *PostgreSQL Documentation*. [online] Available at: https://www.postgresql.org/docs/ [Accessed on 7 Oct. 2025].

Patroni. *Patroni: A Template for PostgreSQL HA*. [online] Available at: https://patroni.readthedocs.io/en/latest/ [Accessed on 7 Oct. 2025].

Docker. *Docker Docs*. [online] Available at: https://docs.docker.com/ [Accessed on 7 Oct. 2025].

YAML. *YAML Language Overview*. [online] Available at: https://yaml.org/spec/ [Accessed on 7 Oct. 2025].

Bungie. *Destiny 2 API Documentation*. [online] Available at: https://bungie-net.github.io/ [Accessed on 7 Oct. 2025].

Discord. *Discord Developer Portal*. [online] Available at: https://discord.com/developers/docs/intro [Accessed on 7 Oct. 2025].
---

[⬅ Back to concept](README.md)
