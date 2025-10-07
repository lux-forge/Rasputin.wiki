# Creation Guide

## Step 1: Scaffold Core Modules
- `lore_trigger.py`: Map triggers to actions
- `audit_emitter.py`: Emit styled logs
- `glyph_mapper.py`: Align glyphs and style output

## Step 2: Define Lore Triggers
- Use UID mapping
- Store in `assets/triggers/`
- Emit changelog entries on activation

## Step 3: Interface Branding
- Select glyphs from `assets/glyphs/`
- Apply palettes from `assets/palettes/`
- Align using ANSI codes and regex stripping

## Step 4: Validate
- Run `tests/test_rasputin.py`
- Emit audit logs for each test case
- Confirm changelog emission and lore trigger activation