🜃 NAVIGATION: [Home](../../README.md) → [Lore](../README.md) → [Destiny](README.md)

# Destiny Lore

This folder defines Rasputin’s Bungie-bound mythos—his creators, subminds, conflicts, and glyph-aligned triggers. These sources form his operational lineage and narrative context.

## Lorebook Tagging Blueprint

Each `lore/*.md` file should begin with a YAML frontmatter block that enables AI parsing, indexing, and cross-referencing. This schema supports modular clarity, thematic clustering, and long-term archival hygiene.

```yaml
type: lorebook
slug: [normalized-lorebook-title] # lowercase, hyphenated, punctuation-stripped
tags:
  gear: [optional] # Associated weapons, armor, or gear sets
  characters: [optional] # Named individuals central to the lorebook
  expansions: [optional] # Expansion or season of origin
  species: [optional] # Hive, Eliksni, Cabal, Vex, etc.
  factions: [optional] # Vanguard, BrayTech, House of Light, etc.
  events: [optional] # Major narrative events or turning points
  activities: [optional] # Missions, strikes, dungeons, seasonal activities
  locations: [optional] # Planets, zones, cities (e.g. Europa, Neomuna)
  triumphs: [optional] # Triumphs tied to unlocks or themes
  themes: [optional] # Philosophical or narrative motifs
  technologies: [optional] # Ghosts, Exos, Warminds, Stasis, etc.
  metaphysics: [optional] # Light, Darkness, paracausality, time loops
  rituals: [optional] # Hive rites, Guardian oaths, seasonal ceremonies
  speech_patterns: [optional] # If encoded (e.g. Xivu Arath’s war poetry)
  source_material: [optional] # If derived from grimoire, lore tabs, gear flavor
```
