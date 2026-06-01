# Ortocorda Engine Playtest Packet

## Purpose

This packet exists to validate the current `BaseRuleset2.md` implementation at the table or through solo simulation. It is not a rewrite, errata document, or redesign proposal. It uses the current rule text and the pacing/control concerns identified in `AuditV2.md` as test targets. Use it to gather repeatable evidence about pacing, durability, criticals, focus fire, Defend, Social Duels, Influence scenes, Exploration Hazards, and Domain conflicts.

Main target:

> A serious conflict should usually resolve in 4–5 meaningful turns.

For this packet, **resolve** can mean any of the following:

- One side is defeated.
- One side yields.
- The objective is achieved.
- The scene changes decisively.
- Continued rolling would no longer be interesting.

The goal is not for every scene to end on exactly turn 4 or 5. The goal is for serious conflicts to feel fast, controlled, and decisive without collapsing into one-round deletions or dragging past their dramatic peak.

## How to Use This Packet

1. Pick one test scenario and run it using `BaseRuleset2.md` as written.
2. Use the listed characters unless you are deliberately testing custom builds.
3. Record every meaningful turn, not every small table exchange.
4. Track the metrics in the test log immediately after the scene.
5. Run the same test more than once if the result hinges on unusual dice.
6. Only use optional stress-test variants when a test explicitly asks for comparison.
7. Do not treat stress-test variants as official rules; they are temporary probes.
8. After all tests, fill out the results summary and design questions.

A **meaningful turn** is a round, exchange, scene beat, or Domain Turn where at least one side can substantially change the outcome. If a scene is technically ongoing but the result is obvious, mark the turn when continued rolling stopped being interesting.

## Core Metrics to Track

Use this block for every combat, social, exploration, or domain test.

### Test Log

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

### Compact Test Log

| Scenario | Turns | Winner | PC Wounds Lost | Enemy Wounds Lost | PC Resolve Lost | NPC Resolve Lost | Crit Successes | Crit Failures | Costs | Defends | Focus Fire | Abilities / Strain | Confusion / Suggested Fix |
|----------|-------|--------|----------------|-------------------|-----------------|------------------|----------------|---------------|-------|---------|------------|--------------------|---------------------------|
|          |       |        |                |                   |                 |                  |                |               |       |         |            |                    |                           |

## Playtest Characters

These are minimal test stat blocks, not fully built characters. They include only the numbers needed to run the scenarios below.

### Combat PC Archetypes

#### Balanced Fighter

- Might +3
- Cunning +1
- Presence +1
- Swordsmanship +2
- Tactics +2
- Wounds 5
- Resolve 11
- Standard weapon, Medium armor, shield optional

#### Glass-Cannon Striker

- Might +3
- Cunning +2
- Presence +0
- Assassination +2
- Infiltration +2
- Wounds 5
- Resolve 10
- Light weapon or Standard weapon, Light armor

#### Defensive Veteran

- Might +2
- Cunning +1
- Presence +2
- Brawl +2
- Command +2
- Wounds 5
- Resolve 12
- Standard weapon, Heavy armor or shield

### Social PC Archetypes

#### Diplomat

- Presence +3
- Cunning +1
- Might +1
- Negotiation +2
- Rhetoric +2
- Resolve 13

#### Firebrand

- Presence +3
- Might +1
- Cunning +1
- Intimidation +2
- Command +2
- Resolve 13

### Exploration PC Archetypes

#### Scout

- Cunning +3
- Might +1
- Presence +1
- Fieldcraft +2
- Infiltration +2

#### Engineer

- Cunning +3
- Might +1
- Presence +1
- Engineering +2
- Lore +2

### Enemy / NPC Baselines

```text
Mook: +2 main Attribute, +1 or +2 Skill, 2–3 Wounds, Light armor.
Rival: +3 main Attribute, +2 Skill, 5 Wounds, Medium armor.
Tough Rival: +3 main Attribute, +2 Skill, 6–7 Wounds, Medium or Heavy armor.
Boss: +4 main Attribute, +2 Skill, 8–10 Wounds, usually 1–2 abilities.
```

## Combat Tests

### Combat Test 1: 1v1 Duel

**Purpose:** Test baseline 4–5 turn combat pacing without focus fire.

**Setup:**

```text
Balanced Fighter vs Rival Duelist
3 Zones: courtyard center, fountain side, stair side
Both begin in the same Zone.
```

**Characters:**

Use the Balanced Fighter from the playtest characters.

Rival Duelist:

```text
Might +3
Cunning +1
Presence +1
Swordsmanship +2
Wounds 5
Resolve 11
Standard weapon
Medium armor
```

**Terrain / Zones:**

- Courtyard center: open melee space.
- Fountain side: cover, slippery footing if relevant.
- Stair side: elevation, escape route, or objective access.

**Special rule being tested:** Baseline opposed melee, armor, Wound conversion, and natural-only criticals.

**Expected outcome:** The duel should usually become decisive in about 4–5 meaningful turns. Either combatant may win, but neither should be erased by one ordinary hit.

**Things to watch:**

- Average Wounds per successful hit.
- Whether 5 Wounds lasts about 4–5 turns.
- Whether armor feels meaningful.
- Whether Critical Successes create drama without ending the fight instantly.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

### Combat Test 2: 3 PCs vs 3 Rivals

**Purpose:** Test standard party combat.

**Setup:**

```text
Balanced Fighter, Glass-Cannon Striker, Defensive Veteran
vs
2 Rival Soldiers and 1 Rival Archer
```

**Characters:**

Use all three Combat PC Archetypes.

Enemy stats:

```text
Rival Soldier:
Might +2
Swordsmanship +2
Wounds 5
Medium armor
Standard weapon

Rival Archer:
Might +2
Marksmanship +2
Wounds 5
Light armor
Ranged weapon
```

**Terrain / Zones:**

```text
Gate
Courtyard
Balcony
Supply Cart
```

Suggested start: PCs at the Gate, soldiers in the Courtyard, archer on the Balcony, Supply Cart between Gate and Courtyard as cover or objective.

**Special rule being tested:** Multi-combatant simultaneous resolution, ranged positioning, Defend, and ordinary party damage output.

**Expected outcome:** The fight should usually resolve in 4–5 meaningful turns, with at least one side forced to retreat, surrender, or lose combat capacity.

**Things to watch:**

- Whether combat resolves in 4–5 meaningful turns.
- Whether simultaneous resolution is clear.
- Whether ranged Zones are easy to manage.
- Whether Defend feels useful.
- Whether a PC gets deleted too quickly.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

### Combat Test 3: Focus Fire Stress Test

**Purpose:** Specifically test the revised focus-fire rule.

**Setup:**

```text
Defensive Veteran is attacked by 3 Mooks in the same round.
Run the test twice:
1. Using default rule: defender rolls separately against each attacker.
2. Using fast variant: defender rolls once; highest-damage hit deals full Wounds, extra hits deal 1 Wound maximum.
```

**Characters:**

Use the Defensive Veteran from the playtest characters.

Mooks:

```text
Might +2
Swordsmanship +1
Wounds 2
Light armor
Light weapon
```

**Terrain / Zones:**

Use one cramped melee Zone, such as an alley mouth, shield wall gap, or tavern doorway. Optional adjacent Zone allows the defender to withdraw if they survive.

**Special rule being tested:** Default focus fire procedure compared to the listed fast variant.

**Expected outcome:** Three attackers should be frightening, especially if the defender does not Defend, but should not guarantee an immediate one-round down against a defensive character.

**Things to watch:**

- Whether default focus fire feels fair.
- Whether fast variant is faster without being too lethal.
- Whether Defend changes survivability meaningfully.
- Whether three attackers can threaten without guaranteeing a one-round down.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

### Combat Test 4: Boss Durability Test

**Purpose:** Test 8–10 Wound Boss pacing.

**Setup:**

```text
3 PCs vs 1 Boss and 2 Mooks
```

**Characters:**

Use the Balanced Fighter, Glass-Cannon Striker, and Defensive Veteran.

Boss:

```text
Might +4
Cunning +1
Presence +2
Swordsmanship +2
Tactics +2
Wounds 9
Resolve 12
Heavy weapon
Heavy armor
Abilities:
- Deathstroke
- Steel Curtain
```

Mooks:

```text
Might +2
Swordsmanship +1
Wounds 2
Light armor
Light weapon
```

**Terrain / Zones:**

Use a central throne dais or command platform, two side Zones with cover, and one entry Zone. Start the Boss central, Mooks screening the approach, and PCs at the entry.

**Special rule being tested:** Boss Wound budget, heavy armor, +Wound abilities, and action pressure from Mooks.

**Expected outcome:** The Boss should survive longer than a Rival and force tactical decisions, but the scene should not become a long attrition grind.

**Things to watch:**

- Whether boss survives longer than a Rival but not forever.
- Whether 8–10 Wounds feels right.
- Whether Deathstroke and other +Wound abilities remain under control.
- Whether Mooks meaningfully alter action pressure.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

## Social Tests

### Social Test 1: Social Duel

**Purpose:** Test `MoS + 1` Resolve damage.

**Setup:**

```text
Diplomat vs Magistrate
Private negotiation over whether prisoners will be released.
```

**Characters:**

Use the Diplomat from the playtest characters.

Magistrate:

```text
Presence +3
Cunning +2
Might +0
Negotiation +2
Rhetoric +2
Resolve 13
Composure 1 optional for second run
```

**Terrain / Zones:**

Use conversational positioning rather than physical Zones: private office, visible prisoner documents, guard presence outside the door, and a time limit before sentencing.

**Special rule being tested:** Social Duel Resolve damage, Leverage, Composure, and Shattered pacing.

**Expected outcome:** The duel should apply enough Resolve pressure to reach a decision in roughly 4–5 meaningful exchanges without making one lucky roll decide the whole negotiation.

**Run twice:**

1. Without Composure.
2. With Composure 1.

**Things to watch:**

- Whether Resolve damage is fast enough.
- Whether Composure slows the scene too much.
- Whether Leverage feels like a useful social weapon.
- Whether Shattered happens too quickly or too slowly.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

### Social Test 2: 30-Point Influence Scene

**Purpose:** Test new Influence Tracker.

**Setup:**

```text
A city council is deciding whether to fund emergency defenses.
Factions:
- Reformers
- Traditionalists
- Undecided
Starting track: Reformers 6 / Traditionalists 6 / Undecided 18
Majority: 16
```

**Characters:**

```text
Diplomat supports Reformers.
Firebrand supports Reformers.
Traditionalist Speaker opposes them.
```

Traditionalist Speaker:

```text
Presence +3
Rhetoric +2
Command +2
Resolve 13
```

**Terrain / Zones:**

Use public debate positions: council floor, gallery, faction benches, and private side conversations during recess.

**Special rule being tested:** 30-point Influence Tracker, Undecided movement, point stealing after Undecided reaches 0, and Critical Movement +3.

**Expected outcome:** The council should reach majority or decisive deadlock in about 4–5 rounds of speeches, bargains, or procedural maneuvers.

**Things to watch:**

- Number of rounds to majority.
- Whether two PCs overwhelm the opposition too quickly.
- Whether Undecided points run out at the right time.
- Whether stealing points after Undecided reaches 0 is clear.
- Whether Critical Movement +3 is too strong.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

## Exploration Tests

### Exploration Test 1: Standard Hazard

**Purpose:** Test Standard Hazard pacing.

**Setup:**

```text
The party must cross a flooded river.
Standard Hazard: DC 11, Integrity 12.
Expected pacing: 3–4 turns.
```

**Characters:**

Use the Scout, Engineer, Balanced Fighter, and either Diplomat or Firebrand if testing coordination.

**Useful approaches:**

```text
Scout: Cunning + Fieldcraft to find a safe crossing.
Engineer: Cunning + Engineering to rig a rope line.
Fighter: Might + Brawl or Athletics-equivalent approach to secure the rope physically.
Diplomat / Leader: Presence + Command to coordinate frightened hirelings or porters.
```

**Terrain / Zones:**

Use near bank, midstream rocks, flooded channel, and far bank. Mark one Zone as hazardous each turn if the current worsens.

**Special rule being tested:** Hazard Integrity, party contribution, Aid, and non-combat consequences.

**Expected outcome:** The river should be overcome in about 3–4 turns if the party uses varied approaches, with failures creating pressure rather than a separate combat.

**Things to watch:**

- Whether distinct useful approaches are clear.
- Whether Aid is useful for characters without a distinct approach.
- Whether Integrity 12 lasts 3–4 turns.
- Whether failure consequences feel meaningful without becoming combat.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

### Exploration Test 2: Major Hazard

**Purpose:** Test Major Hazard pacing.

**Setup:**

```text
The party must escape a collapsing bridge during a storm.
Major Hazard: DC 14, Integrity 18.
Expected pacing: 4–5 turns.
```

**Characters:**

Use the Scout, Engineer, Balanced Fighter, and Defensive Veteran or Firebrand.

**Complications:**

```text
On a failed roll, the acting character takes 1 Wound or becomes Prone/Exposed.
On a Critical Failure, the bridge collapse worsens: all future rolls suffer -1 or one Zone becomes unavailable.
```

**Terrain / Zones:**

Use approach span, cracked center span, swaying support, and far ledge. Remove or endanger one Zone when the bridge collapse worsens.

**Special rule being tested:** Major Hazard DC, Integrity 18, environmental harm, and separation between Hazard Integrity and personal Wounds.

**Expected outcome:** The party should escape or fail decisively in about 4–5 turns. Failure consequences should matter, but the Hazard should not turn into an invisible monster with Wounds.

**Things to watch:**

- Whether DC 14 feels demanding but not impossible.
- Whether Integrity 18 hits the 4–5 turn target.
- Whether environmental damage is too punishing.
- Whether players understand that Hazard Integrity and personal Wounds are separate.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

## Domain Tests

### Domain Test 1: Four-Turn Coup Pressure

**Purpose:** Test Sovereignty, Stability, Treasury, and opposed Domain play.

**Setup:**

```text
A merchant guild faces an internal coup attempt.
Run 4 Domain Turns unless one side collapses earlier.
```

**Player Domain:**

```text
War +1
State +3
Unity +2
Sovereignty 12
Stability 5
Treasury d8
```

**Rival Faction:**

```text
War +2
State +2
Unity +2
Sovereignty 12
Stability 5
Treasury d8
```

**Events:**

```text
Turn 1: Rumors of corruption.
Turn 2: Armed strike at a warehouse.
Turn 3: Council vote challenge.
Turn 4: Public legitimacy crisis.
```

**Actions to test:**

```text
Espionage
Administer
Decree
Inspire
Campaign
Negotiate
```

**Terrain / Zones:**

Use institutional fronts instead of physical Zones: counting house, warehouse district, council chamber, guildhall steps, and rumor networks.

**Special rule being tested:** Opposed Domain Turns, Sovereignty pressure, Stability, Treasury shrink risk, and hostile actions over a fixed four-turn arc.

**Expected outcome:** Four Domain Turns should be enough to reveal whether one side collapses, yields, preserves control, or enters a new phase of conflict.

**Things to watch:**

- Whether Sovereignty damage creates real pressure.
- Whether `ceil(MoS / 2)` Espionage damage matters.
- Whether Inspire healing is too strong.
- Whether Treasury shrinks too often.
- Whether 4 Domain Turns is enough to produce a decisive result.

**Test log:**

```text
Scenario:
Date:
Players / Testers:
Rules Version:
Characters Used:

Turns to Resolution:
Winner:
PC Wounds Lost:
Enemy Wounds Lost:
PC Resolve Lost:
NPC Resolve Lost:
Critical Successes Rolled:
Critical Failures Rolled:
Successes with Cost:
Defend Actions Used:
Focus Fire Moments:
Abilities Used:
Strain Costs Paid:
Backlash / Catastrophe Events:

Did the scene resolve in 4–5 meaningful turns?
Did the scene feel too fast?
Did the scene feel too slow?
Did Defend matter?
Did focus fire feel fair?
Did armor matter?
Did criticals feel exciting or disruptive?
Did any ability dominate the scene?
Rules confusion:
Suggested fix:
```

## Optional Stress Tests

These tests probe known risk areas. They are not official rule changes. Use them only to compare feel, pacing, and clarity against `BaseRuleset2.md` as written.

### Stress Test A: Critical Failure Volatility

Run any combat or social test twice:

1. Natural 3–5 is always Critical Failure, as written.
2. House-rule comparison: natural 3–5 only becomes Critical Failure if the roller also loses.

Track which version feels better.

Do **not** change `BaseRuleset2.md`; this is only a test.

### Stress Test B: Armor Feel

Run a combat twice:

1. Current armor: subtract Armor from damage before Wound conversion.
2. Test armor variant: armor reduces final Wounds by 1 once per hit, minimum 1 unless a Critical Benefit says otherwise.

Track whether armor feels too weak, too strong, or right.

Do **not** change `BaseRuleset2.md`; this is only a test.

### Stress Test C: Resolve Economy

Run a social scene after PCs have already spent 2–3 Resolve on Tier 2 abilities.

Track whether shared Resolve as social HP and ability fuel feels tense or punitive.

## Results Summary Template

| Test | Turns | Too Fast? | Too Slow? | Felt Fair? | Main Issue | Suggested Change |
|------|-------|-----------|-----------|------------|------------|------------------|
| Combat 1 | | | | | | |
| Combat 2 | | | | | | |
| Combat 3 | | | | | | |
| Combat 4 | | | | | | |
| Social 1 | | | | | | |
| Social 2 | | | | | | |
| Exploration 1 | | | | | | |
| Exploration 2 | | | | | | |
| Domain 1 | | | | | | |

## Design Questions After Testing

1. Did serious conflicts usually resolve in 4–5 meaningful turns?
2. Did any pillar consistently run too long?
3. Did any pillar consistently resolve too abruptly?
4. Did natural-only Critical Successes feel exciting enough?
5. Did natural 3–5 Critical Failures feel too punitive?
6. Did armor meaningfully affect combat outcomes?
7. Did Defend feel useful but not mandatory?
8. Did focus fire feel dangerous but fair?
9. Did Social Duel damage produce good pressure?
10. Did the 30-point Influence Tracker move fast enough?
11. Did Hazard Integrity feel clearer than Hazard Resolve?
12. Did Domain Sovereignty and Stability both matter?
13. Did any Tier 2 ability dominate a scene?
14. Did Strain create meaningful risk?
15. What is the smallest rules change suggested by the results?
