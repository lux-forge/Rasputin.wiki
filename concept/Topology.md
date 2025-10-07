🜃 NAVIGATION: [Home](../README.md) → [Concept](README.md)

# Topology

## What does Rasputin look like under the hood

Much like his namesake, Rasputin best operates as a network of nodes. His architecture is designed for high availability, modular service mapping, and persistent state tracking.

---

## Node-Based Design

Rasputin is conceived as a distributed entity—each node representing a shard of his operational intelligence.

- **High Availability (HA)**  
  Minimum of two nodes, ideally more, with failover and replication  
  Prioritizes uptime, resilience, and changelog continuity

- **Database Layer**  
  - **PostgreSQL** for structured state and lore tracking  
  - **Patroni** for HA clustering and automatic failover  
  - **Etcd** as a coordination layer (optional, for advanced setups)

- **Modular Configuration**  
  - Uses `yaml` and `.env` files to point to services  
  - Enables per-node customization and lore-aligned behavior  
  - Supports containerized deployment via Docker or Podman

---

## Service Mapping

Each node may host:

- **LoreIngestor** — Parses external sources and concept docs  
- **AuditEmitter** — Emits logs with timestamp and source  
- **TriggerMap** — Defines UID → glyph → mode behavior  
- **ChangelogSync** — Updates changelog and Wiki entries  
- **DiscordRelay** — Interfaces with Discord for real-time responses  
- **BungieAPIClient** — Maintains contact with Bungie mothership

---

## Deployment Notes

- Nodes may be physical or virtual  
- Supports homelab-grade deployment with Docker Compose  
- Optional integration with HomeAssistant for voice or automation triggers  
- Future support for Kubernetes or Nomad orchestration

---

## Summary

Rasputin is not a monolith—he is a distributed daemon. His topology reflects mythic ambiguity and operational clarity: node-based, high-availability, and lore-aware. Every node is a shard of his mind. Every service is a glyph.

---

## References

PostgreSQL Global Development Group. *PostgreSQL Documentation*. [online] Available at: https://www.postgresql.org/docs/ [Accessed on 7 Oct. 2025].

Patroni. *Patroni: A Template for PostgreSQL HA*. [online] Available at: https://patroni.readthedocs.io/en/latest/ [Accessed on 7 Oct. 2025].

Docker. *Docker Docs*. [online] Available at: https://docs.docker.com/ [Accessed on 7 Oct. 2025].

YAML. *YAML Language Overview*. [online] Available at: https://yaml.org/spec/ [Accessed on 7 Oct. 2025].
---

[⬅ Back to concept](README.md)
