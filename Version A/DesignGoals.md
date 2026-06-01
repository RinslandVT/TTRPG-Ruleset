# Ortocorda Engine Design Goals

## Purpose of This Document

This document preserves the design intent behind the Ortocorda Engine, especially the current `BaseRuleset2.md` direction. It is a reference for future edits, Codex tasks, GM review, and playtest interpretation.

This document does not override the rules. It explains why the rules are shaped the way they are.

When future revisions conflict with this document, the correct response is not automatic rejection. The correct response is to make the design tradeoff explicit.

## Core Identity

- Ortocorda Engine is a setting-agnostic 3d6 tabletop roleplaying system.
- It uses the Rule of Three as a core identity marker.
- It has three Attributes:
  - Might
  - Cunning
  - Presence
- It uses one unified roll structure across pillars:

```text
3d6 + Attribute + Skill vs. Opposition
```

- Every pillar should feel like part of the same game.
- Combat, Social, Exploration, and Domain play should use compatible logic, but not be identical in texture.
- The game should remain easy to teach at the table.
- The system should favor compact procedures over subsystem sprawl.

## Primary Design Target

A serious conflict should usually resolve in 4–5 meaningful turns.

A serious conflict includes:

- major combat encounters,
- social duels,
- influence scenes,
- major exploration hazards,
- domain conflicts.

Resolve does not always mean total defeat. It can mean:

- defeat,
- surrender,
- withdrawal,
- objective achieved,
- social concession,
- hazard overcome,
- domain collapse,
- decisive change in the situation,
- the point where further rolling would no longer be interesting.

The goal is not that every scene must last exactly 4 or 5 turns. The goal is that the system’s default pressure curve points toward decisive resolution instead of slow attrition.

## What the System Should Feel Like

The intended feel is:

- Fast.
- Dangerous.
- Legible.
- Dramatic.
- Controlled rather than chaotic.
- Tactical without becoming crunchy.
- Fiction-forward without becoming vague.
- Swingy enough to create surprise, but not so swingy that player choices stop mattering.

The engine should feel dangerous, but not arbitrary.

The engine should reward decisive action, preparation, leverage, and positioning more than passive optimization.

## Core Mechanical Commitments

### 3d6 Curve

The system uses 3d6 because it creates a bell curve:

- average outcomes are common,
- extremes are meaningful,
- small modifiers matter,
- predictable competence exists without removing risk.

### Unified Roll Logic

The core roll should remain:

```text
3d6 + Attribute + Skill vs. Opposition
```

Opposition may be:

- another character’s roll,
- a fixed DC,
- a domain’s roll,
- a hazard DC,
- passive resistance.

### Margin of Success

MoS should matter, especially for:

- damage,
- Resolve damage,
- Hazard Integrity damage,
- Influence movement,
- Domain pressure,
- fictional positioning.

But MoS should **not** create Critical Success by itself.

### Natural Criticals

Critical Success and Critical Failure should remain natural-dice events, not margin events.

## Combat Design Goals

Combat should be:

- fast,
- dangerous,
- readable,
- tactically meaningful,
- not built around long HP attrition.

Normal characters should remain fragile enough that combat choices matter.

Current durability assumptions:

```text
Normal characters: 5 Wounds.
Mooks: 2–3 Wounds.
Rivals: 5 Wounds.
Tough characters / advanced PCs: 6–7 Wounds.
Bosses: 8–10 Wounds.
```

Raising ordinary Wounds too high pushes the game toward slow attrition and undermines the intended 4–5 turn conflict target.

Damage should scale with MoS, but ordinary hits should not produce uncontrolled one-shot spikes.

Current cap philosophy:

```text
Normal hits cap at 3 Wounds.
Critical Lethal or specific abilities may raise this to 4 Wounds.
```

Focus fire should be dangerous, but it should not turn one defender roll into instant deletion.

Defend exists to give players a clear survival choice. It should matter, but it should not become mandatory every round.

## Social Design Goals

Social should not be “one persuasion roll and done.” It should support:

- argument,
- pressure,
- concessions,
- reputation,
- leverage,
- emotional fatigue,
- public influence.

Preserve the current social pressure assumptions:

```text
Resolve = 10 + Presence.
Social Duel damage = MoS + 1.
Leverage adds +2 Resolve damage when relevant and spent.
```

Resolve is both social staying power and the fuel for extraordinary abilities.

Spending Resolve on power makes later social defeat more likely. This is intentional.

This tension should feel meaningful, not punitive. If playtesting shows that players avoid abilities because Resolve loss is too costly, the economy may need revision.

Influence uses a 30-point pool because the previous 100-point version was too slow for the intended pacing target.

Preserve the current Influence assumptions:

```text
Influence Pool: 30 points.
Majority: 16 points.
Typical contested start: 6 / 6 / 18 Undecided.
```

## Exploration Design Goals

Exploration should be more than isolated skill checks, but lighter than a separate minigame.

It should support:

- travel pressure,
- resource attrition,
- hazards,
- stealth,
- discovery,
- environmental danger,
- group contribution.

Preserve the distinction:

```text
Resolve belongs to characters.
Integrity belongs to Hazards.
```

Hazard Integrity avoids overloading Resolve and makes environmental challenges feel structurally distinct.

Size Integrity from pacing, not from a fixed scale. The governing formula is:

```text
Integrity ≈ (damage per contributor per round) × (number of contributors) × (target rounds).
```

The per-contributor term falls as the DC rises (a higher DC yields smaller, rarer Margins), so a tougher Hazard needs a *smaller* pool to run the same number of rounds. For a party of four engaging with relevant approaches (~+5/+4/+3/+2), the calibrated values are:

```text
Minor Hazard:    DC 8,   Integrity 12,            expected 1–2 rounds.
Standard Hazard: DC 11,  Integrity 24,            expected 3–4 rounds.
Major Hazard:    DC 14,  Integrity 14,            expected 4–5 rounds  (lower than Standard by design — higher DC throttles throughput).
Epic Hazard:     DC 17+, phase-based (no flat pool), set-piece challenge.
```

Epic Hazards must not use a single flat pool: at DC 17+ a whole party deals under ~1 Integrity per round, so build them as 2–3 gated phases (~10–14 each) behind fictional unlocks. Dangerous/worsening Hazards can use even less Integrity, since their failures cost Wounds and stack penalties that extend the scene on their own. (These numbers supersede the earlier 6/12/18/24+ scale, which a throughput model showed did not produce its stated pacing.)

Only distinct useful approaches should damage a Hazard in the same round.

This prevents every player from making the same roll into the same pool and keeps exploration scenes fictional rather than purely arithmetic.

## Domain Design Goals

Domain play should:

- scale the core engine upward,
- make factions feel like characters,
- create adventure hooks,
- not replace personal play,
- resolve pressure in a few meaningful turns rather than endless bookkeeping.

Preserve the current domain vitality assumptions:

```text
Sovereignty = 10 + Unity.
Stability = usually 5 Boxes.
```

Sovereignty measures legitimacy, cohesion, and political survival.
Stability measures material damage, infrastructure strain, and large-scale harm.

Domain play should create personal missions. Personal missions should affect domain outcomes.

Current pressure tools include:

- Espionage can damage Sovereignty.
- Campaigns can damage Stability.
- Decrees can create backlash.
- Treasury creates economic pressure.
- Inspire can recover Sovereignty.

Domain turns should not become a detached board game. If domain mechanics stop generating character-level consequences, they are failing their purpose.

## Ability Design Goals

Abilities should be:

- horizontal progression,
- expressions of expertise,
- strong but bounded,
- easy to resolve,
- fictionally clear,
- not mandatory to participate.

Tier 1 abilities should enhance competence without Resolve cost.

Tier 2 abilities should feel extraordinary and usually cost Resolve.

Specialization should broaden or deepen a character’s toolkit without creating numerical escalation that breaks the 3d6 curve.

Abilities should open options more often than they simply add larger numbers.

Any ability that ends a scene outright should have clear limits, clear fictional requirements, or clear GM telegraphing.

Specific ability watchpoint categories:

- extra actions,
- bonus Wounds,
- automatic success,
- scene-ending control,
- broad invisibility or bypass effects,
- large Influence movement.

## Strain and Resolve Design Goals

Strain is the cost of exceeding ordinary limits.

Tier 2 and Specialization abilities usually cost 1 Resolve.

The intended play feel is:

- Strain should make power tempting but risky.
- Strain should not make players afraid to use their defining abilities.
- Resolve loss should create pressure across scenes.
- Backlash and Catastrophe should add drama, not random punishment.

Non-rolling Tier 2 abilities still cost Resolve but should not require artificial rolls only to check for Backlash or Catastrophe.

## Criticals and Failure Design Goals

```text
Critical Success = natural 16–18 only.
Critical Failure = natural 3–5 only.
```

MoS-based criticals made opposed rolls produce critical outcomes too often and made fixed DCs behave differently from opposed contests.

Criticals should be dramatic punctuation, not the default engine of resolution.

Natural 3–5 Critical Failure is intentionally dangerous and may remain a major playtest watchpoint.

Possible future variant: a natural 3–5 only becomes a Critical Failure if the roller also loses the contest.

Do not adopt this variant without playtest evidence.

## Pacing Philosophy

The core pacing model is:

- Minor obstacles resolve quickly.
- Serious conflicts last long enough for choices to matter.
- Bosses and Epic Hazards last longer, but should not become grinds.
- Most scenes should reach a decision before repetition sets in.

If players repeat the same best action for multiple rounds without new information, danger, cost, or change in positioning, the scene has probably outlasted its useful length.

The system should create decision pressure by turn 2 or 3.

By turn 4 or 5, a serious scene should usually be approaching resolution, reversal, retreat, or transformation.

## What Not to Optimize For

The system should **not** optimize for:

- long attrition fights,
- highly granular tactical simulation,
- perfect mathematical balance,
- exhaustive equipment lists,
- character build complexity,
- every edge case having a unique subsystem,
- making every scene safe,
- making every character equally good in every pillar,
- avoiding all swinginess.

The goal is not maximum fairness in the abstract. The goal is meaningful danger with clear procedures and enough control for player choices to matter.

## Known Watchpoints

Current areas that need playtesting before further revision:

1. Natural 3–5 Critical Failure may be too punitive.
2. Armor may still feel too weak or too strong depending on damage distribution.
3. Shared Resolve as social HP and ability fuel may feel tense or punitive.
4. Tier 2 extra-action abilities may dominate action economy.
5. Bonus Wound abilities may strain the 4-Wound cap.
6. Influence Tracker may move too quickly with multiple PCs.
7. Inspire may heal Sovereignty too efficiently.
8. Domain Treasury may be too swingy or too light.
9. Hazard Integrity may collapse too quickly with many distinct approaches.
10. Defend may become mandatory if incoming damage feels too high.

## Future Revision Guardrails

Before changing a core number, identify which design goal is failing.

Do not increase durability by default unless playtest data shows that conflicts consistently end too quickly.

Do not reduce danger merely because the system produces hard consequences. Determine whether the consequence was unfair, unclear, or simply severe.

Prefer small targeted changes over broad rewrites.

Do not add a new subsystem when a clarified use of the core roll would solve the problem.

If a change improves one pillar but breaks the unified engine, reconsider the change.

## Revision Checklist

1. Does this change preserve the 3d6 + Attribute + Skill vs. Opposition core?
2. Does this change preserve the 4–5 meaningful turn target for serious conflicts?
3. Does this change make the game clearer at the table?
4. Does this change reduce uncontrolled swing without removing danger?
5. Does this change preserve meaningful player choice?
6. Does this change avoid increasing ordinary character durability without evidence?
7. Does this change avoid turning the system into slow attrition?
8. Does this change keep Combat, Social, Exploration, and Domain play mechanically compatible?
9. Does this change make abilities more interesting rather than merely more numerically powerful?
10. Does this change respect Resolve as both pressure track and power fuel?
11. Does this change preserve Hazard Integrity as distinct from Resolve?
12. Does this change preserve Sovereignty and Stability as distinct domain tracks?
13. Is this change based on playtest evidence or a clear design need?
14. What is the smallest version of this change that would solve the problem?
15. What new failure mode could this change introduce?
