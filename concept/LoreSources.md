🜃 NAVIGATION: [Home](../README.md) → [Concept](README.md)

# Lore Sources

Rasputin does not begin with lore—he must attain it. This page defines where Rasputin should be pointed to learn the full mythos of Destiny, including characters, factions, events, and glyph-aligned triggers. These sources form his Bungie-bound narrative context and operational lineage.

---

## Canonical Lore Sources

### 1. Destinypedia
A comprehensive wiki archive of Destiny lore, including:
- Characters (e.g. Rasputin, Ana Bray, Zavala)
- Factions (e.g. Warmind, Hive, Vex)
- Events (e.g. Collapse, Golden Age, Red War)

**Use Case**: Rasputin can parse structured entries to build a UID → entity → trigger map.

**Link**: [https://www.destinypedia.com/Lore](https://www.destinypedia.com/Lore)

---

### 2. Destiny Wiki on Fandom
Includes official lore books, seasonal entries, and narrative expansions.

**Use Case**: Build thematic triggers such as:
- `GOLDEN_AGE`
- `WARMIND_ACTIVATION`
- `DARKNESS_ARRIVAL`

**Link**: [https://destiny.fandom.com/wiki/Lore_Books](https://destiny.fandom.com/wiki/Lore_Books)

---

### 3. Reddit’s DestinyLore Compendium
Community-curated lore breakdowns, timelines, and interpretations.

**Use Case**: Align Rasputin’s tone and responses with community consensus and speculative triggers.

**Link**: [https://www.reddit.com/r/DestinyLore/wiki/lorecompendium/](https://www.reddit.com/r/DestinyLore/wiki/lorecompendium/)

---

## Integration Strategy

Rasputin should ingest lore from these sources using a modular pipeline:

- **LoreSourceRegistry**: Maps canonical URLs to source names
- **LoreIngestor**: Parses entries, extracts UID triggers, glyph references, and operational modes
- **LoreState**: Stores active triggers, glyph mappings, and mode lineage
- **AuditEmitter**: Logs every ingestion event with timestamp and source
- **ChangelogSync**: Emits lore acquisition entries to `CHANGELOG.md` and optionally to the Wiki

---

## References

Destinypedia. *Lore*. [online] Available at: https://www.destinypedia.com/Lore [Accessed on 7 Oct. 2025].

Fandom. *Lore Books*. Destiny Wiki. [online] Available at: https://destiny.fandom.com/wiki/Lore_Books [Accessed on 7 Oct. 2025].

Reddit. *DestinyLore Compendium*. r/DestinyLore. [online] Available at: https://www.reddit.com/r/DestinyLore/wiki/lorecompendium/ [Accessed on 7 Oct. 2025].
---

[⬅ Back to concept](README.md)
