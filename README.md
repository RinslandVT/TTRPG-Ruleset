# Ortocorda TTRPG Ruleset

Ortocorda is a setting-agnostic tabletop roleplaying system built around one unified engine: **3d6, three attributes, and three pillars of play**.

The active ruleset lives in **Version B**. Version A is an older archived rules track and should not be treated as the current rules reference.

## Current Ruleset

Start here:

- [`Version B/Ortocorda_Core_v1.md`](Version%20B/Ortocorda_Core_v1.md) — the active core rules document.
- [`Version B/Ortocorda_Playtest_Packet.md`](Version%20B/Ortocorda_Playtest_Packet.md) — a self-contained playtest packet with a rules refresher, pre-generated characters, a three-scene adventure, and feedback prompts.
- [`Version B/DesignDoc.md`](Version%20B/DesignDoc.md) — the design intent, constraints, and reasoning behind Version B.

## Core Concept

Ortocorda is designed to be learned quickly and run consistently across combat, social conflict, and exploration.

The basic resolution engine is:

```text
3d6 + Attribute (+2 if Trained) + situational modifier vs. Opposition
```

Higher total wins. Ties preserve the status quo. Margin determines how much progress, harm, pressure, or resolution occurs.

## Design Shape

Ortocorda is built around five major goals:

1. **One mechanic for everything.** Combat, social scenes, and exploration all use the same roll-and-track procedure.
2. **Small numbers.** Modifiers stay narrow so the 3d6 curve matters.
3. **Three attributes.** Characters are defined by Vigor, Wits, and Presence.
4. **Horizontal advancement.** Characters grow by gaining options, abilities, tags, and approaches rather than climbing a stat treadmill.
5. **Setting-agnostic play.** The rules do not assume fantasy, sci-fi, modern, horror, or any other single genre. Settings change the skin, not the engine.

## Pillars of Play

The three pillars use different fictional stakes but the same mechanical frame:

| Pillar | Track | Default Attribute | At 0 |
|---|---|---|---|
| Combat | Body | Vigor | Downed |
| Social | Composure | Presence | Yields |
| Exploration | Hazard | Wits | Overcome |

A swordfight, hostile negotiation, dangerous mountain pass, locked vault, blizzard, beast, or rival noble can all be modeled as a contested thing with a value to beat and a track to drain.

## Playtest Focus

The current Version B rules are aimed at fast table testing. A serious conflict should generally resolve in about **3-5 exchanges**, with the main tuning dials being:

- track size,
- passive opposition,
- margin-to-hit bands,
- Push economy,
- condition severity,
- and whether all three pillars feel equally playable under the same engine.

Use the playtest packet when testing the system at the table. Use the core rules when adjudication questions come up.

## Repository Layout

```text
Version B/
  DesignDoc.md
  Ortocorda_Core_v1.md
  Ortocorda_Playtest_Packet.md

Version A/
  Archived earlier ruleset material.
```

## Development Notes

Version B supersedes Version A for all current design and playtest work. When adding new rules, examples, tuning notes, or playtest revisions, place them under Version B unless intentionally preserving historical material.

The guiding principle is simple: **one engine, three pillars, small numbers, broad characters, fast conflicts.**
