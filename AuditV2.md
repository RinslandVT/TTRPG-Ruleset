# Ortocorda Engine — Audit V2

**Scope:** `BaseRuleset.md`, reviewed against the original `Audit.md` and re-evaluated with a stated design target: serious conflicts should usually resolve in an average of **4–5 turns**.

**Verdict:** The original audit is mostly accurate. Its probability math checks out, and several of its warnings are structurally important. However, if the intended pacing is 4–5 turns, the treatment changes. The system does not need to become broadly safer or slower. It needs to become **more controlled**: fast, dangerous, legible, and resistant to uncontrolled spike deaths.

The design should preserve the small pools, fast attrition, and compressed math. The fixes should target variance, focus fire, inconsistent crit rates, unclear procedures, and pillar pacing mismatches.

---

## 1. Design Target

The revised balancing target is:

> A serious combat, social duel, exploration hazard, influence scene, or domain conflict should usually resolve in about **4–5 meaningful turns**, assuming competent opposition and no extreme tactical mismatch.

This changes the reading of the original audit.

A 4–5 turn target means:

- Combat is allowed to be dangerous.
- A normal hit should matter.
- A character should not need a large health pool.
- Mooks should fall fast.
- Bosses should last through focused pressure, but not become sacks of arithmetic.
- Defensive play should be possible, but should not stall the encounter indefinitely.
- Social, exploration, and domain scenes should have comparable pacing targets where appropriate.

The issue is not that the current draft is lethal. The issue is that its lethality is too often **unsteerable**.

---

## 2. Original Audit Accuracy Check

The original audit is fundamentally correct.

Its core claims are accurate:

- Opposed 3d6 margins are much wider than fixed-DC margins.
- MoS 5+ happens too often in opposed rolls to function as a routine critical threshold.
- Criticals are much more common against rolling opponents than against fixed DCs.
- Focus fire is structurally dangerous because multiple attackers roll against one shared defense roll.
- Combat damage is high enough that 1v1 fights are already near the 4-turn range.
- Social, hazard, and domain economies do not share a consistent pacing model.
- Several abilities are overbroad, contradictory, or too absolute.
- The rules need worked examples and missing baseline procedures.

The original audit is rhetorically severe, but it is not off-base.

### Important correction to the original audit

The original audit slightly **undercounts** the crit issue because it mostly discusses MoS 5+ crits. `BaseRuleset.md` also treats natural 16–18 as Critical Success and natural 3–5 as Critical Failure. That makes true critical frequency in opposed rolls even higher than the audit's MoS-only framing.

In an even opposed 3d6 contest:

- Tie rate is about **9.28%**.
- Each side wins about **45.36%** of contests.
- Among wins:
  - MoS 1–2: about **38.40%** of wins.
  - MoS 3–4: about **29.71%** of wins.
  - MoS 5+: about **31.89%** of wins.
- MoS 5+ alone gives one side an absolute critical rate of about **14.46%** per contest.
- Including natural 16–18 and opposing natural 3–5 effects, a given side's critical-win frequency is about **17.10%** per contest.
- As a share of that side's wins, critical wins are about **37.71%**.

So the original audit is not exaggerating the crit problem. It is slightly conservative.

---

## 3. What Changes Under a 4–5 Turn Target

The main change is this:

> Do not broadly de-lethalize the game. Preserve fast resolution, but remove uncontrolled spikes.

The original audit's instinct to reduce lethality is understandable. But if 4–5 turns is the goal, current 1v1 combat is already close to the desired range.

A normal even 1v1 fight with Standard weapons and no armor currently trends toward roughly 4 rounds before one character is Downed, especially once Wound penalties enter the picture.

Therefore:

- Do **not** raise normal Wounds to 8–10.
- Do **not** remove MoS from damage entirely unless the whole damage model is being redesigned.
- Do **not** make armor so strong that fights drag.
- Do **not** make Full Defense a permanent stall button.

Instead:

- Remove margin-based criticals.
- Cap normal hit spikes.
- Fix focus fire.
- Add a real defensive action.
- Tune social, influence, hazard, and domain tracks toward the same pacing target.

---

## 4. Core Roll and Criticals

### Finding

The current critical system is the largest mathematical problem.

Current rule:

- Critical Success: natural 16–18 or MoS 5+.
- Critical Failure: natural 3–5, treated as opponent's Critical Success.

This makes opposed contests much more explosive than fixed-DC contests. The same nominal engine behaves differently depending on whether the opposition rolls dice.

### Recommendation

Remove margin-based criticals.

```text
Critical Success: natural 16–18 only.
Critical Failure: natural 3–5 only.
Success with Cost: MoS 1–2.
Standard Success: MoS 3+.
```

High MoS should still matter through damage, point movement, progress, or fictional positioning. It should not also produce frequent critical benefits.

### Why this fits the 4–5 turn target

Natural crits remain dramatic, memorable, and consistent across opposed and fixed-DC resolution. Damage remains fast because MoS still contributes to ordinary effect. The system keeps danger without turning every third victory into a critical event.

---

## 5. Combat Pacing

### Finding

Current combat is close to the desired 4–5 round pacing in 1v1 fights, but it is too swingy and too vulnerable to focus-fire collapse.

With a Standard weapon, no armor, and even opposed rolls, a successful hit commonly deals 2–3 Wounds against a 5-Wound character. That is not automatically bad if fast combat is intended. It becomes bad when stacked with frequent criticals, death-spiral penalties, and shared-defense focus fire.

### Recommendation: keep the small Wound scale

Preserve the current basic Wound structure:

- Mooks: 2–3 Wounds.
- Normal characters / Rivals: 5 Wounds.
- Tough characters: 6–7 Wounds.
- Bosses: 8–10 Wounds.

Do not raise all normal characters to 8–10 Wounds. That would fight the intended pacing.

### Recommendation: cap normal hit spikes

Use the existing damage structure, but cap ordinary hit outcomes.

```text
Damage = Weapon Base + MoS - Armor
Minimum 1 damage on a successful hit.
Wounds = ceil(Damage / 3)
Maximum Wounds from a normal hit: 3.
Critical Lethal may raise this to 4.
```

Extend the table:

| Total Damage | Wounds |
|---:|---:|
| 1–3 | 1 |
| 4–6 | 2 |
| 7–9 | 3 |
| 10–12 | 4 only if a Critical Benefit permits it |

This keeps hits meaningful but prevents uncontrolled one-hit deletion from ordinary margins.

### Recommendation: reconsider armor after playtest

The current armor model is somewhat weak because armor is subtracted before Wound conversion and every hit still deals at least 1 damage.

For the next draft, keep the current armor model initially, but test one alternative:

```text
Armor reduces post-conversion Wounds instead of pre-conversion damage.
Light Armor: reduce 1 Wound once per round.
Medium Armor: reduce 1 Wound from every hit.
Heavy Armor: reduce 2 Wounds from every hit.
Minimum final damage: 0, unless a Critical Benefit or specific ability says otherwise.
```

This is a larger change and should not be adopted blindly. It will make armor much more important and may slow combat if combined with other defensive buffs.

---

## 6. Focus Fire

### Finding

The original audit is correct: the shared-defense rule is the biggest combat failure.

Current structure:

- Multiple attackers each roll separately.
- The defender rolls once.
- The defender's single result is used against all attackers.

This means one bad defensive roll can allow several attackers to land full damage in the same round. That is not a pacing knob. That is an instant-collapse mechanism.

### Recommendation

Use one of these fixes.

#### Preferred for fairness

```text
When multiple attackers target one defender, the defender rolls separately against each attacker.
```

This is clean and intuitive, but it adds more rolls.

#### Preferred for speed

```text
When multiple attackers target one defender and the defender uses a single defense roll, only the highest-damage successful hit deals full Wounds. Each additional successful hit deals 1 Wound maximum.
```

This preserves fast table handling and keeps ganging up dangerous without making it an automatic blender.

### Design note

If combat is supposed to average 4–5 turns, focus fire should be scary. It should not be a guaranteed one-round execution unless the fiction clearly supports that outcome.

---

## 7. Defensive Action

### Finding

The system needs a defensive option. Currently, targeted characters are best served by attacking back. Non-combat actions are punished by passive DC 11 defense, and there is no way to sacrifice offense for survival.

### Recommendation

Add:

```text
Defend
Spend your Action. Until the next Declare Intent phase, gain +3 to opposed rolls when attacked. If you win these opposed rolls, you avoid the attack but deal no damage unless an ability says otherwise.
```

This gives the system a brake pedal without breaking the 4–5 turn target. A defending character survives longer but stops contributing offensive pressure.

---

## 8. Social Conflict

### Finding

Social Duels currently use Resolve as social HP, with the winner dealing raw MoS damage. Resolve is also the fuel for Strain abilities.

This creates interesting pressure, but it creates two issues:

1. Characters can enter social scenes pre-damaged because they used powers elsewhere.
2. Social Duel pacing may run longer than the desired 4–5 turns unless Leverage or critical benefits are frequent.

With equal opponents, expected Resolve damage per side per round is roughly 1.68 before Leverage or abilities. A 10–15 Resolve pool can therefore last around 6–9 rounds.

### Recommendation

Keep Resolve at `10 + Presence`, but increase baseline social pressure slightly.

```text
Social Duel damage = MoS + 1.
Leverage adds +2 Resolve damage as written.
Critical Success may add +2 Resolve damage or inflict a Social Condition.
```

This preserves Resolve as a meaningful pool while pushing social duels closer to 4–5 turns.

### Optional alternative

If the shared pool of social HP and ability fuel feels too punishing in play, split it:

- Resolve: social HP.
- Focus: ability fuel.

However, the shared pool is thematically strong. Keep it for now, but explain the budget clearly.

---

## 9. Influence Tracker

### Finding

The current 100-point Influence Tracker is too large for a 4–5 turn target.

A 20/20/60 starting split can require many rounds just to empty the Undecided pool, then more rounds to reach majority.

### Recommendation

Replace the 100-point tracker with a 30-point tracker.

```text
Influence Pool: 30 points.
Majority: 16 points.
Typical contested start: 6 / 6 / 18 Undecided.
Winner moves MoS points from Undecided to their faction.
Once Undecided reaches 0, winner steals MoS points from a rival faction.
Critical Success moves +3 additional points or inflicts a Social Condition.
```

This should move most influence scenes toward 4–5 rounds without needing to multiply all point movement.

---

## 10. Exploration Hazards

### Finding

Hazards currently use a Resolve pool. This is a terminology problem because Resolve already means personal social HP and ability fuel.

Hazard pacing also depends heavily on party size. If every character can damage the Hazard every round, Minor and Standard Hazards can collapse quickly.

### Recommendation: rename the pool

Rename Hazard Resolve to **Integrity**.

Suggested table:

| Hazard Tier | DC | Integrity | Expected Pacing |
|---|---:|---:|---|
| Minor | 8 | 6 | 1–2 turns |
| Standard | 11 | 12 | 3–4 turns |
| Major | 14 | 18 | 4–5 turns |
| Epic | 17+ | 24+ | Set-piece challenge |

### Recommendation: limit duplicate contribution

Add:

```text
Only characters with a distinct useful approach may damage a Hazard in the same round. Other characters may Aid, protect the party, scout, stabilize, manage supplies, reduce Heat, or handle consequences.
```

This keeps Hazards from becoming four identical rolls against the same pool.

---

## 11. Domains

### Finding

Domain play currently has two mismatched collapse tracks:

- Stability is usually 5 boxes and can be damaged by Campaign actions using Wound Conversion.
- Sovereignty is 20 + Presence and is often damaged only 1 point at a time.

That makes military defeat much faster than political, institutional, or legitimacy collapse.

That may be desirable in some campaigns, but it is not currently framed as intentional, and it does not match a 4–5 Domain Turn target.

### Recommendation

Retune Sovereignty.

```text
Sovereignty = 10 + Unity.
```

Then increase Sovereignty damage from hostile domain actions:

```text
Espionage success: learn strategic information or deal ceil(MoS / 2) Sovereignty damage.
Failed controversial Decree: take 2 Sovereignty damage.
Success with Cost in Domain conflict: roll Treasury an additional time or take 1 Sovereignty damage.
Critical Success against Sovereignty: deal +2 Sovereignty damage or inflict a Domain Condition.
```

This allows coups, legitimacy crises, and faction collapses to resolve in roughly the same number of Domain Turns as military campaigns.

---

## 12. Abilities

### Findings

Several ability findings from the original audit remain valid.

#### Last Stand

Problem: Listed as Command Tier 2 but says Passive, no Strain cost. This contradicts the general Tier 2 Strain rule.

Fix options:

```text
Option A: Move Last Stand to Tier 1.
Option B: Keep it Tier 2 and make it cost 1 Resolve when triggered.
Option C: Mark it as an explicit exception: Tier 2 Passive, no Strain. This should be rare and clearly labeled.
```

Recommended: **Option B**.

#### Riposte

Problem: No-cost, no-cap reciprocal Wound against every opponent who beats you.

Fix:

```text
Riposte triggers once per round.
```

#### Trailblazer

Problem: Automatically succeeding any Simple Exploration Leg can erase too much of the exploration pillar.

Fix:

```text
Trailblazer may automatically succeed one Simple Exploration Leg per session, or one Simple Leg matching your established terrain expertise per scene.
```

#### Dismantle / Bypass

Problem: Auto-clearing Minor Hazards may be too absolute, especially if Hazard pools are small.

Fix:

```text
Dismantle / Bypass reduce a relevant Hazard's Integrity by 5 + Cunning. If this reduces the Hazard to 0, it is overcome.
```

This still makes the ability powerful without deleting a whole tier by category.

#### Resuscitate

Problem: Reviving the dead once per session becomes near-mandatory if combat remains extremely lethal.

Fix: Do not adjust until after the combat pass. If spike lethality is fixed, Resuscitate may be acceptable as a rare high-tier miracle.

---

## 13. Missing Procedures and Examples

The original audit is right that the system needs more procedure.

Add these before wider playtest:

1. **Declaration order.**
   - Best: secret intent, simultaneous reveal.
   - Simpler: GM declares NPC intents first, then players declare.

2. **Movement timing.**
   - Recommended: range is checked at declaration unless the mover successfully Disengages.

3. **Stealth and perception.**
   - Define baseline sneaking, spotting, hiding, and ambush entry.

4. **Surprise.**
   - Define what happens at the start of conflict when one side is unaware.

5. **Environmental damage.**
   - Add falling, fire, traps, poison, improvised weapons, and dangerous terrain anchors.

6. **Zone guidance.**
   - Give examples for small, medium, and large encounters.

7. **Vessel actions.**
   - Define what pilot, crew, passengers, and attackers do during vessel scenes.

8. **Worked examples.**
   - One combat round.
   - One social duel.
   - One influence scene.
   - One exploration Hazard.
   - One Domain Turn.

Examples will reveal remaining design flaws faster than another abstract audit.

---

## 14. Prioritized Revision List

### P0 — Required before serious playtest

1. Remove MoS-based Critical Success.
2. Keep natural 16–18 Critical Success and natural 3–5 Critical Failure.
3. Cap normal combat hits at 3 Wounds, with Critical Lethal able to reach 4.
4. Fix focus fire.
5. Add Defend.
6. Rename Hazard Resolve to Integrity.
7. Replace the 100-point Influence Tracker with a 30-point tracker.

### P1 — Required before wider playtest

1. Retune Social Duel damage to `MoS + 1`.
2. Retune Domain Sovereignty to `10 + Unity` or otherwise increase Sovereignty damage.
3. Fix Last Stand, Riposte, Trailblazer, Dismantle, and Bypass.
4. Add declaration-order and movement-timing procedures.
5. Add stealth, surprise, and environmental damage baselines.

### P2 — Polish and validation

1. Add worked examples for every pillar.
2. Add Zone-count guidance.
3. Flesh out Vessels.
4. Playtest armor as pre-conversion reduction first, then test post-conversion armor if armor still feels cosmetic.
5. Check whether shared Resolve remains fun or becomes a hidden tax on ability users.

---

## 15. Final Verdict

The original audit findings are accurate enough to act on, but the design target changes the prescription.

The Ortocorda Engine should not be softened into a slow attrition system. It wants to be quick. It wants conflict to move like a blade through silk: decisive, legible, and costly.

The current draft already has the right broad pacing for 1v1 combat. What it lacks is control. Criticals are too common in opposed rolls. Focus fire is too explosive. Social and domain tracks drift away from the 4–5 turn target. Exploration Hazards need clearer scaling by party contribution.

Preserve the fast engine. Remove the uncontrolled spikes. Bring every pillar onto the same pacing philosophy.
