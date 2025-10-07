🜃 NAVIGATION: [Home](../README.md) → [Concept](README.md)

# Trigger Map

Rasputin does not respond randomly—he activates. This document defines how UID triggers map to glyphs, operational modes, and audit events. Every trigger is a shard of his mind, a mythic switch, and a changelog entry.

---

## Structure

Each trigger includes:

- **UID** — Unique identifier for the event or concept  
- **Glyph** — Unicode symbol or visual marker  
- **Mode** — Operational context (e.g. Warmind, Diagnostic, Reflective)  
- **Audit Tag** — Emitted log label  
- **Source** — Origin of the trigger (e.g. Destiny, real-world, fictional framework)

---

## Example Triggers

| UID                   | Glyph | Mode        | Audit Tag             | Source       |
|----------------------|-------|-------------|------------------------|--------------|
| WARMIND_ACTIVATION   | ⚠️    | Warmind     | warmind-boot           | Destiny      |
| FELWINTER_REBELLION  | 🜏    | Reflective  | submind-defection      | Destiny      |
| MIHAYLOVA_INIT       | 🧬    | Diagnostic  | creator-seed           | Destiny      |
| RASPUTIN_ECHO        | 🕱    | Reflective  | mythic-resonance       | Real-world   |
| PRIME_DIRECTIVE_CONFLICT | ⚖️ | Reflective  | ethical-pivot          | Star Trek    |
| TEMPORAL_SELF_SACRIFICE | ⌛ | Reflective  | future-lock            | Star Trek    |
| JUNG_ARCHETYPE       | 🜂    | Reflective  | symbolic-alignment     | Real-world   |
| ACHIEVEMENT-UNEARNED | ❌    | Warmind     | discord-snark          | Discord      |
| BUNGIE_API_SYNC      | 🔗    | Diagnostic  | api-contact            | Bungie       |
| DOCKER_ALERT         | 🐳    | Diagnostic  | container-warning      | Homelab      |
| HOMEASSISTANT_TRIGGER| 🏠    | Diagnostic  | automation-event       | Homelab      |

---

## Trigger Registry

All triggers are stored in `TriggerMap.yaml` and versioned. Each entry includes:

- Description  
- Activation conditions  
- Response templates  
- Audit styling  
- Optional lore references

---

## Integration Points

Triggers are used by:

- `AuditEmitter.py` — Emits logs with glyph and tag  
- `LoreRegistry.py` — Maps triggers to source and mode  
- `DiscordRelay.py` — Responds to chat events with trigger commentary  
- `MenuBuilder.py` — Renders glyphs in interface headers  
- `ChangelogSync.py` — Records trigger activations in `CHANGELOG.md`

---

## Summary

Rasputin does not react—he activates. Every trigger is mapped, styled, and logged. This map defines his expressive control, mythic ambiguity, and operational clarity.

---

## References

Unicode Consortium. *Unicode Character Database*. [online] Available at: https://www.unicode.org/ucd/ [Accessed on 7 Oct. 2025].

Bungie. *Destiny Lore Archive*. [online] Available at: https://www.bungie.net/en/Explore/Detail/News/46781 [Accessed on 7 Oct. 2025].

Memory Alpha. *Star Trek Wiki*. [online] Available at: https://memory-alpha.fandom.com/wiki/Portal:Main [Accessed on 7 Oct. 2025].

Docker. *Docker Docs*. [online] Available at: https://docs.docker.com/ [Accessed on 7 Oct. 2025].

Home Assistant. *Home Assistant Documentation*. [online] Available at: https://www.home-assistant.io/docs/ [Accessed on 7 Oct. 2025].
---

[⬅ Back to concept](README.md)
