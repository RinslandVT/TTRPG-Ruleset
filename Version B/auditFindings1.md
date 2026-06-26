# Audit Findings — Ortocorda Core v1

**Auditor stance:** hostile systems designer. Goal is to break the system, not praise it.
**Source:** `Ortocorda_Core_v1.md` (Version 1).
**Method:** read every rule, cross-check sections against each other, run the core combat math, and stress-test the economy and edge cases.

Findings are grouped and rated **[CRIT] / [HIGH] / [MED] / [LOW]**. Each has the evidence, why it breaks, and a concrete fix.

---

## A. Headline math problem: combat is far slower than the stated target

### A1. [CRIT — ✅ REFRAME APPLIED] An even fight takes ~8 exchanges, not the promised "3–5"
> **Applied:** `Core §4` now distinguishes party-scale (~3–5) from an even duel (~6–7, expected) — restoring the §8 DesignDoc nuance. Numeric tuning (Body/ladder) remains deferred, by design (Body 5 + bands are locked/sim-validated).

**Claim in text:** §4 "A serious conflict should resolve in about **3–5 exchanges**."

**Reality (computed).** Combat defense is always an opposed roll (§4.6), so an even attack is `3d6+X` vs `3d6+X`; the bonuses cancel and only the dice differ. For two equally-matched combatants:

| Result | Probability |
|---|---|
| Tie / lose (no effect) | **54.6%** |
| Win, 1 hit (margin 1–4) | 30.9% |
| Win, 2 hits (margin 5–9) | 13.5% |
| Win, 3 hits (margin 10+) | **0.99%** |

Expected output ≈ **0.61 hits per attack**. Against Body 5 that is **≈ 8.2 attacks to drop a peer** — and that is *before* anyone uses **Defend** (+2), armor, or healing, every one of which makes it longer. A 1v1 runs ~8 rounds; the text promises 3–5. The design target and the engine disagree by ~2x.

**Why it matters:** every pacing claim in the doc ("3–5 exchanges," Hazard "≈ Exchanges" sizing in §9.5, "cut to the result" advice) is calibrated to a hit rate the dice do not produce in balanced fights.

**Fix — reframe first, then tune (in this order):**
1. **Fix the language, not just the numbers.** The playtest packet's own sim is "a 4-PC party drops a Body-8 boss in ~3.8 rounds" — i.e. the 3–5 target was always calibrated to *party-scale focus-fire*, never a duel. Say so in the core: *"A party-scale conflict usually resolves in 3–5 rounds. An even duel between peers runs longer unless abilities, conditions, hazards, or stakes accelerate it."* This is the honest, cheap fix and it makes the rest optional.
2. **Then, if you want duels themselves shorter, tune Body or the ladder** — but know that *no ladder change alone gets a duel to 3–5*; the ladder is a minor lever and Body is the real one:

   | Ladder | Body 5 | Body 4 | Body 3 |
   |---|---|---|---|
   | Current (0–4 / 5–9 / 10+) | 8.2 | 6.6 | 4.9 |
   | Compressed (1–3 / 4–7 / 8+) | 7.2 | 5.8 | 4.3 |
   | Steep (1–2 / 3–6 / 7+) | 6.3 | 5.0 | 3.8 |

   (rounds-to-down an even peer). A compressed ladder shaves only ~1 round; reaching a 4–5-round *duel* needs **Body 3**, or **Body 4 + a steep ladder**. Note the ladder must start at **win-by-1** (a tie holds the status quo per §1.1, so "win by 0" cannot deal a hit — do not write a "0–N" bottom row).
3. Whatever you pick, **re-derive the §9.5 Hazard Track sizes from the resulting hit rate** rather than by feel.

### A2. [HIGH] The "3 hits / margin 10+" tier is dead content in balanced play
Margin 10+ occurs **<1%** of even exchanges. The top row of your signature table (§1.3) almost never fires unless one side has a large attribute/situational edge or is attacking a flat Passive 10. The ladder *looks* like a meaningful spread of outcomes but is effectively binary (miss / 1 hit) in real fights.

**Fix:** compress the ladder (see A1) so the third tier is reachable, or explicitly reframe the 3-hit tier as "only vs. the outmatched / surprised," and stop using it to justify swinginess.

### A3. [HIGH — ⏳ DEFERRED TO PLAYTEST] In-combat healing turns the slow clock into a stalemate
> **Decision (designer):** don't pre-nerf — test it. The playtest packet now flags healing as a watch-item (run once as-written, once with capped healing: heal 1 / once-per-scene / no over-max) with a dedicated feedback question (Q11). Tune from data, not theory.

**Second Wind** (+2 Body), **Mend** (+2), **Rally** (+2 Composure) each undo ~3 attacks' worth of expected damage (0.61 hits/atk) for one action/Push. With ~0.61 hits dealt per attack and 2 healing restored per heal-action, a side with one healer can out-heal an attacker net-positive. Combined with A1, fights with healers do not converge.

**Fix:** cap mid-scene healing hard (once/scene per target, or heal **1** not 2), and/or forbid healing a Track above its starting value, and/or make healing cost the action *and* a Push so it competes with offense.

---

## B. Core-economy definitions that everything keys off — and aren't defined

### B1. [CRIT — ✅ RESOLVED & APPLIED] "Scene" and "Rest" are undefined, GM-fiat, and exploitable
> **Decision (designer, locked):** **Scene** = a single continuous situation in one location; zones are *within* a scene; an unresolved conflict stays one scene across rooms (closes the step-through-a-door refresh exploit); the scene boundary is the reset line for Push/Armor/once-per-scene/Conditions. **Rest** = light & GM-gated — a genuine beat of safety, no active threat, no time/resource cost by default (grittier cost is a §10.2 dial). Crucially, **Tracks restore only on a Rest, not at scene-end**, so attrition still bites across a delve. Applied to `Core §4.1`, `§4.8`, and a new `§10.2` Rest dial.

The following all reset/trigger on "scene" or "Rest": Push refresh (§4.9/§6.2), **[Armor N]** (§8), **[Brutal]** (§8), every *once/scene* ability, Condition clear (§4.8), full Body/Composure restore on Rest (§4.8), `reduce first hit each scene` (Composed), `ignore first Bite each scene` (Sure-Footed).

But "scene" is never defined, and a **Rest** is "a safe break in the fiction" (§4.8) — pure GM call. Consequences:
- If scenes are short/frequent, *once-per-scene* powers, Armor, and Brutal recharge constantly → cheap.
- If players can declare a "Rest" at will, **full heal is always available** and your promised attrition (§4.8 "each conflict starts you fresh," §9.6 Journeys "attrition is the real pressure") evaporates. The 5-minute-rest exploit from other systems applies directly.

**Fix:** define the unit precisely. e.g. *"A **scene** is one continuous situation in one place with one dramatic question; the GM declares its start/end."* and *"A **Rest** requires X (an hour of safety / spending a Supply / a fictional cost) and cannot be taken while a threat is present or twice without an intervening conflict."* Tie Journey attrition (§9.6) to a Rest cost so resting between Legs isn't free.

### B2. [LOW / not-a-bug] Push refresh-per-scene is a deliberate tone dial, not a defect
*(Downgraded from MED after second-pass review.)* Per-scene refresh does encourage "dump all Push every scene," so cross-scene resource management is shallow. **But this is a stated design choice:** the design doc frames per-scene Push as the anti-spam lever and §10.2 already offers "refresh on Rest" as the gritty alternative. It's a tone setting (punchy, scene-based play) — not an error.

**Fix:** none required. If you *want* attrition, make the §10.2 "refresh on Rest" dial the default; otherwise leave it and note the trade-off in GM guidance.

---

## C. Direct contradictions

### C1. [HIGH — ✅ APPLIED] "Passive = target that does NOT actively resist" vs. "+2 if actively guarding"
> **Applied:** removed "or is actively guarding" from the `Core §1.2` Passive formula; guarding is the Defend action (§4.6), which already grants +2 on the active roll. Contradiction closed.

§1.2 defines Passive as the value used "when the target **can't or doesn't actively resist** (surprised, unaware, inanimate)…" then in the same formula grants "+2 if the target is Trained in a fitting defense, **or is actively guarding**." A target cannot simultaneously be "not actively resisting" (the precondition for using Passive at all) and "actively guarding." This is internally contradictory and will cause table arguments about when the +2 applies.

**Fix:** drop "or is actively guarding" from the Passive formula. Guarding = the **Defend** action = you roll, so you're never on Passive. Keep only "+2 if Trained in a fitting defense."

### C2. [MED — ✅ APPLIED] When is the derived "Passive (physical/mental/awareness)" ever used in combat?
> **Applied:** `Core §1.2` now adds a callout — you use a Passive only when unaware/helpless/not in a position to roll; in an active conflict you always roll your free defense, and the three sheet Passives are for those moments, not turn-by-turn combat defense.

§3 has every PC derive three Passives, but §4.6 says you **always** get a free defense roll when targeted in combat. So in combat you never use a Passive — only opposed rolls. The derived Passives only matter for surprise/unaware/out-of-combat. New GMs will not know this; the sheet implies Passives are your combat defense.

**Fix:** add one line: *"Use your Passive only when you are unaware, helpless, or not in a position to roll; in an active conflict you always roll your free defense instead."*

### C3. [MED — ✅ APPLIED] Trained-skill → "fitting defense" mapping is undefined, and collides with the surprise premise
> **Applied:** `Core §1.2` now maps fitting defense per Passive type (physical→Fight/Athletics, mental→Resolve/Composure, awareness→Notice/Survival) and rules that an unaware/surprised target does **not** add the +2 — it covers only a deliberate, prepared defense.

Passive gets +2 "if Trained in a fitting defense." Skills are things like Fight, Stealth, Lore (§3.4). Which skill is a "fitting defense" for physical Passive — Fight? Stealth? It's never mapped. Worse, a *surprised* target (the main reason to use Passive) arguably shouldn't get a competence bonus at all.

**Fix:** state the mapping (e.g. physical→Fight or Athletics, mental→a Resolve/Composure skill, awareness→Survival/Notice), and rule that an *unaware* target does **not** add the Trained +2 (it only applies to inanimate/static defenses or deliberately fortified positions).

---

### C4. [HIGH — ✅ RESOLVED & APPLIED] "Deadly by default" (§10.2) contradicted §4.7 and the packet
> **Decision (designer, locked):** keep the **deadly *tone*, defeat *mechanic*.** Applied to `Core §10.2`, `DesignDoc §6`, and the `DesignDoc §8` locked line; `Core §4.7` already encoded it correctly. The contradiction is closed.

§10.2 opens the Lethality dial with "**Deadly by default**." But §4.7 says the opposite: "By default they are incapacitated… and **recover afterward**," and the Version B playtest packet states flatly "**lethality is OFF by default** (Downed = out, not dead)" and "Stakes (default, non-lethal)." Three places, two answers. A GM reading only §10.2 will run a lethal game the rest of the system assumes is opt-in.

**Fix (separate *tone* from *mechanic* — the DesignDoc conflates them).** The DesignDoc intends the system to *lean deadly in tone* ("leans deadly by default," §6/§8) **while** the default *mechanic* is non-lethal (its own §6 says the **[Lethal]** tag "makes Body-0 mean death rather than defeat" — i.e. without the tag, Body 0 = defeat). §4.7 and the packet encode the mechanic correctly; §10.2 mis-states it as the rule. Reconcile by keeping the tone and pinning the mechanic: *"Lethality is the headline dial, and Ortocorda leans dangerous — stakes are real. **Mechanically, Body 0 means defeat by default** (Downed: captured, unconscious, or driven off); a **[Lethal]** source or declared **deadly stakes** escalates that same 0 to death. Dial lethality up for gritty/gunfight play; in cinematic games reserve [Lethal] for villains, assassinations, and climaxes."* This keeps the design's deadly *lean* without contradicting §4.7, the packet, or §6's own tag mechanic.

---

## D. Attribute & build balance

### D1. [HIGH — ✅ APPLIED] Wits is the god-stat; Vigor and Presence are narrow
> **Applied:** `Core §4.2` initiative is now **approach-based** (roll 3d6 + the Attribute fitting how you enter the danger), so Wits no longer owns every fight's initiative. Resolves L6 too.

Map what each attribute touches:
- **Wits:** initiative **every tense scene** (§4.2), awareness Passive, Exploration default, **ranged** combat approach, social deceive/read approach.
- **Vigor:** melee default, intimidate, force/endure exploration, physical Passive.
- **Presence:** social default, command combat, parley exploration, mental Passive.

Wits buys **initiative in every fight** *plus* a viable approach in all three pillars. Initiative-every-scene alone is a structural advantage nothing else gets. Optimal builds put the peak in Wits; the "Sharp +3" array makes a Wits specialist dominant.

**Fix (preferred — keeps the three-attribute philosophy):** make initiative **approach-based**: *"At the start of a tense scene, roll `3d6 +` the Attribute describing how you enter the danger — **Vigor** for force/speed/physical readiness, **Wits** for alertness/tactics/perception, **Presence** for command/intimidation/seizing attention."* This removes Wits' automatic crown without flattening to a plain `3d6`. Pair with D2's GM note to actually pressure Sharp builds' weak attribute.

### D2. [LOW — ✅ APPLIED] "Sharp" array is strictly better for any specialist
> **Applied:** `Core §3` step 2 now tells the GM to press a Sharp build's −1 (make the weakness matter), turning it into drama instead of a dead stat.

`+3/+1/−1` gives a `+3` peak → `3d6+5` (with Trained) vs an ordinary Passive 10 succeeds ~95%+. Since most rolls let you choose your approach (and thus your best attribute), the −1 rarely bites. Sharp is the default optimal pick.

**Fix:** intended-ish, but consider a third "balanced" array or a small cost for the −1 (e.g. it must sit on your concept's relevant attribute), or note that Standard is for generalists who switch approaches often.

---

## E. Death-spiral & uncapped-penalty risks

### E1. [HIGH — ✅ APPLIED] Uncapped penalties + Shaken-on-defense create a death spiral
> **Applied:** `Core §5` now states Conditions don't stack with themselves (refresh, not deepen) and that Shaken applies to your free defense roll — a sharp single −2, never a runaway. Penalty cap stays off (design intent).

§1.5: "Penalties are never capped." §5: **Shaken** = −2 on **your own rolls** — and your free defense is your own roll. So a Shaken, Exposed target defends at effectively **−4** (−2 self, +2 to attacker), gets hit more, and (per Cutting Remark etc.) can be Shaken again. Compounded penalties with no floor snowball a loser into a corpse — the opposite of your stated "no automatic failure, severity comes from the winner's margin" philosophy (§1.4).

**Design-intent caveat:** uncapped penalties are a *deliberate, locked* choice — DesignDoc §11.4: "Penalties… are **never** capped — vulnerability stays dangerous." So the fix **must stay a clarification, not become a cap** (a global penalty floor would violate intent and is only a last resort).

**Fix (clarification-only, design-safe):** (1) State that Conditions are **non-stacking** — *"the same Condition does not stack with itself; reapplying it refreshes its duration"* — which the six-condition list (§11.2) already implies (Shaken is a −2 *state*, not a counter). (2) Explicitly answer the open question: **Shaken does apply to your free defense roll** (danger is the point). With non-stacking, Shaken + Exposed is a sharp one-time swing, not a runaway — fully consistent with "vulnerability stays dangerous" while removing the literal infinite snowball.

### E2. [MED — ✅ APPLIED (documented, not nerfed)] One-shot-from-full is possible and undefined as intended-or-not
> **Applied:** `Core §1.3` now documents the stacked ceiling (margin + crit + Brutal + Marked can drop Body 5) as a rare, deliberate part of the deadly tone, and points to **Ward/Unbreakable** as the answers. No universal floor added — that would step on Unbreakable's niche. Folds in **L2**.

Max single attack: margin 10+ (3) + high-triple crit (+1) + **[Brutal]** (+1) + **Marked** (+1) = **6 hits** ≥ Body 5. Against a **surprised** target on Passive 10 a high roll can clear full Body in one attack; if the source is **[Lethal]**, that's dead-from-full. Whether assassination one-shots are a feature or a bug is never stated.

**Fix:** if intended (assassination), say so and gate it (e.g. only vs. unaware targets, or "a single attack deals at most Body−1 unless the target is helpless"). If not intended, cap total hits from one attack.

---

## F. Action-economy / cap accounting

### F1. [HIGH → transcription gap — ✅ APPLIED] The "+4 cap" *is* fully specified — in the DesignDoc, just not carried into the core
> **Applied:** `Core §1.5` now enumerates what counts as situational (gear, positioning, Help, Condition bonuses like Exposed), states the cap applies to their sum with a drop rule (largest sources up to +4), and notes the one-ally-bonus limit counts before the cap — restoring DesignDoc §11.4.

§1.5 of the core abbreviates the rule and loses the detail, so multiple sources (**Help**, **Coordinate**, **Steady Aim**, **Exposed** +2, **[Concealable]**…) appear to overflow +4 with no stated accounting. But **the DesignDoc already answers this completely** in §11.4: *"All situational bonuses come in +2 steps and **cap at +4 total** on any single roll (Attribute and Trained are intrinsic, don't count). Penalties are never capped. **Only one Boost from an ally** may apply."* Since Exposed is defined as a "Boost (+2)" (§11.2), it counts toward the +4. So the cap, the exemptions, and the one-ally-Boost limiter are all defined — the core rulebook simply dropped them.

**Fix:** this is a **transcription gap, not a design hole** — restore §11.4's exact language into core §1.5 (the sum of all situational Boosts caps at +4; only one ally-Boost counts; apply largest sources first). No new rule needed.

### F2. [LOW] "Defending well" (Riposte build) is efficient — watch in playtest, don't pre-nerf
*(Downgraded from MED after second-pass review.)* **Riposte** (Knack): when a foe misses you in Close, deal 1 hit back. With defense winning ~55% of exchanges, a turtle build accrues free damage. **But Riposte is a Reaction**, and you get only one Reaction per round — it already competes with Bodyguard/Ward/Foresight, so it is self-limiting. The valid residual concern is that in a *slow* combat engine (A1), free counter-damage is disproportionately good; that's a playtest watch-item, not a confirmed defect.

**Fix:** no nerf yet — just **state explicitly that Riposte spends your one Reaction** (currently only implied). Revisit only if turtle builds dominate; if so, gate it to a *clean* miss (defender beats by 5+).

### F3. [LOW] "Press the Advantage" is a Reaction used on your own attack
It triggers "React vs an Exposed foe → re-roll your melee attack." Using your one **Reaction** on your **own** turn to reroll your own action is an odd categorization and quietly competes with genuine off-turn reactions. Confirm whether spending your Reaction on your own turn is allowed and intended.

---

## G. Ranged vs. melee & movement

### G1. [HIGH — ✅ APPLIED] Ranged can kite indefinitely — no Dash/double-move exists
> **Applied:** `Core §4.4` — a foe in your zone can **contest your Move** to stop you breaking away, and 2–5 zones means a back wall; optional Charge noted. Used the design's existing lever, no new subsystem.

Movement is **1 Move = 1 adjacent zone** per turn (§4.3); **Far = 2+ zones** (§4.4). A ranged attacker with **[Long]** sits at Far and steps back each turn; a melee PC closes one zone per turn and can never catch up, while eating ranged attacks and **Suppress/Pinning Shot**. There is no "Dash," "Charge," or double-move action.

**Fix (use the lever the design already has — don't add a subsystem).** DesignDoc §12.4 already states "Closing on a hostile or crossing dangerous ground can itself require a roll (the *Move* meets opposition)," and zones are deliberately capped at 2–5 (§12.1). The Pillar-2-aligned fix is to **make that explicit and give it teeth**, not to bolt on new movement actions: *"A fleeing/withdrawing target that wants to open distance makes its Move an opposed roll vs. a pursuer in the same zone; lose and you don't break away. With only 2–5 zones, there is a back wall — a kiter eventually runs out of map."* Only if playtest shows that's insufficient, add an optional **Charge** (move into Close + attack at −2). Avoid a free "Dash = move twice" action — it's the heavier, less design-native option.

### G2. [MED] Ranged toolkit is strictly stronger than melee's
Marksman gets **Steady Aim** (+2, the only easy self-buff to hit), **Suppress** (zone-wide Exposed, no opposed roll), **Pinning Shot** (control). Melee's equivalents require the foe to already be Exposed (Press the Advantage) or are situational. Combined with G1, ranged is the default optimal pillar.

**Fix:** rebalance per G1, and gate **Suppress**/**Pinning Shot** behind an opposed roll or a save (see H2).

---

## H. Abilities with undefined or missing opposition

### H1. [HIGH — ✅ APPLIED] "Blast" — AoE with no defense roll and an ambiguous margin
> **Applied:** `Core §6.5` Blast now reads "compare your one roll to **each target's Passive**; apply hits by that target's margin" — resolves the ambiguity, no flurry of defense rolls (Pillar 2).

§6.5 Adept **Blast**: "One attack roll vs a whole zone/group; each target takes hits by your margin." But margin against *what*? Each target may have a different Passive/defense. Does each target roll a free defense (your §4.6 rule), or none? As written it's **one roll, no defense, hits everyone** — strictly better than any single-target attack and bypassing the core "free defense" contract.

**Fix (design-aligned, Pillar-2-friendly):** rather than triggering a flurry of free defense rolls (slow), compare the single attack roll against **each target's Passive** (`10 + Attr`) — treating the AoE as sweeping the zone — and apply hits by the per-target margin. This honors both the core "you're acted against by a value" model and the simplicity pillar, and matches how the design already treats multi-target effects. (If you prefer symmetry with single-target combat, the alternative is "each target rolls a free defense" — but state which; the design leaves it ambiguous too.)

### H2. [MED — (a) playtest watch-item · (b) ✅ APPLIED]
> **Applied (b):** "group Passive" is now defined once in `Core §10.1` (= 10 + the highest relevant Attribute in the group, +2 if prepared/Trained/entrenched), reused by Blast and Address the Room. **(a) Suppress** left as a §8 catalog-balance watch-item by design (Inflict is a no-roll verb).

**(a) Suppress auto-applies Exposed with no roll — this is *intended*, and is a tuning item, not a contradiction.** Suppress uses the **Inflict** verb, which the DesignDoc §11.1 *defines* as "apply a Condition **without dealing a hit**" — i.e. no-roll application is the verb working as designed (Feint and Disarming Strike use it too). So adding a roll would fight the engine. The legitimate concern is only *power level* (zone-wide Exposed for 1 Push is strong), and the design **already flags this**: §8 still-open item 2 is "catalog balance… needs a play pass to catch outliers." **Fix:** treat as a playtest watch-item; if it overperforms, tighten *scope/duration* (one zone, until your next turn — already true) or cost, **not** by bolting on a contest.

**(b) "Address the Room" attacks an undefined "group Passive" — this is a real gap.** Neither the core nor the DesignDoc defines a group Passive. **Fix:** define it once, reusably: *"Group Passive = 10 + the highest relevant Attribute in the group (+2 if the group is prepared/Trained/entrenched)."* This also serves Blast (H1) and mob adjudication (J1).

### H3. [MED — ✅ APPLIED] "Misdirection" can redirect a hostile action onto an ally (griefing/unclear)
> **Applied:** `Core §6.5` Misdirection now redirects only to "another **enemy or neutral** within its original range/line (never an ally)."

"React when targeted → redirect the hostile action to **another valid target you can point to**." No restriction prevents pointing at an ally — or back at the attacker for a feedback loop. Intent is probably "another enemy," but it isn't stated.

**Fix:** constrain the target ("another enemy within range/line of the original attack," and resolve as if the attacker rolled against the new target).

### H4. [LOW — ✅ APPLIED] "Second Wind"/"Mend"/"Rally" don't state the max-Track cap
> **Applied:** `Core §4.8` now states once, governing all three heals: no heal can lift a Track above its starting maximum — restore up to full, never past it. (The A3 playtest variant tightens this further; this is the baseline.)

Heals "restore 2 Body/Composure" with no "up to starting maximum." Strictly should not exceed 5. State it (and see A3 for the balance angle).

---

## I. Hazard / exploration system

### I1. [HIGH — ✅ APPLIED] Dynamic Hazards double-dip damage; solo/low-headcount play is brutal
> **Applied:** `Core §9.4` — a dynamic Hazard acts on its own turn and does **not** also Bite on a PC's failed roll (Major/Epic may, if declared). `§9.5` footnote now gives the "Track ≈ 2–3 × distinct approaches" scaling so solo/small-party scenes don't grind.

In exploration a **failed** roll triggers the Hazard's **Bite** (§9.2) — i.e. the obstacle hurts you on **your** turn when you miss. A **dynamic** Hazard *also* takes its own turn and applies its Bite (§9.4). So a dynamic Hazard can hurt the same PC twice per round (their failed attempt + its turn), making it harsher than a living combatant (who only acts on its own turn). Meanwhile the **distinct-approaches** rule (§9.3) caps how many PCs can damage the Track per round, so a **solo** PC or small party grinds a Track-8 Hazard over ~8+ rounds, **eating a Bite on every miss**. Exploration attrition is far spikier than combat for small groups.

**Fix (the design's own logic already implies it).** DesignDoc §14.2 explains the Bite exists *because* "a static obstacle has no turn of its own, so we bake its retaliation into the Bite." By that rationale a **dynamic** Hazard — which *does* take a turn — should not also Bite on PC-failures; doing so double-counts the retaliation the Bite was invented to substitute for. So rule: *"A static Hazard Bites on failed PC rolls; a dynamic Hazard instead acts on its own turn and does **not** also Bite on a PC's failed roll (unless it's deliberately built as Major/Epic, and labeled so)."* Then make §9.5's parenthetical scaling mechanical: *"Track ≈ 2–3 × expected distinct approaches per round,"* so solo/small-party scenes aren't accidental grinders — consistent with the §8 sim assumption of "2–3 distinct approaches per round."

### I2. [MED — ✅ APPLIED] Combat and exploration treat failure asymmetrically — by design, but unflagged
> **Applied:** `Core §9.2` now explains *why* a lost Hazard roll costs a Bite when a missed attack doesn't (a Hazard has no defense roll, so the Bite is its only way to hit back — same risk, resolved on your roll).

In combat, a *missed attack* costs the attacker nothing (the defender doesn't counter without Riposte). In exploration, a *missed roll* costs you a Bite. So the same "I rolled and lost" outcome is free in one pillar and damaging in another. This is defensible (the hazard is the danger) but is never explained and surprises players who expect the "one mechanic" promise (§intro) to behave identically.

**Fix:** state the principle explicitly: "Unlike a defended attack, a Hazard always hits back when you fail — that is its only way to threaten you." Reconcile with the "everything resolves the same way" pitch.

### I3. [MED — ✅ APPLIED] "Distinct, fictionally-justified approaches" is unadjudicable as written
> **Applied:** `Core §9.3` adds a quick test — distinct = different Attribute, different Trait/phase, or a genuinely new change to the situation; same-Attribute-on-same-Trait means the second PC Helps instead.

§9.3 gates Track damage on approaches being "distinct" — pure GM judgment with no test. Players will argue whether "I also stab it" counts. It's the load-bearing rule for Hazard pacing and party scaling, yet it's the softest.

**Fix:** give a concrete test (e.g. "a distinct approach uses a **different Attribute** *or* targets a different Trait/phase; two PCs using the same Attribute on the same Trait can't both contribute — the second must Help"). That makes it countable and ties cleanly to the §9.5 scaling footnote.

---

## J. NPC / adversary gaps

### J1. [MED — ✅ APPLIED] How a Mook group *attacks* (and how hits apply to it) is undefined
> **Applied:** `Core §10.1` — a mook group makes one attack at its Attribute +1 per extra mook (cap +4), one shared defense; hits beyond a mook's Body 2–3 block carry to the next, so a strong blow drops several.

§10.1: mooks "often resolved with **one shared defense roll** per group." That covers the group *defending*. It does not say how a group **attacks** (one roll? one per mook? a scaled bonus?), nor how your hits **distribute** when you beat the group (down one mook of Body 2–3? carry leftover hits to the next? all of them?).

**Fix:** add: "A mook group makes one attack at its Attribute, +1 per extra mook beyond the first (cap +4). When you damage a group, each Body 2–3 'block' downed is one mook; excess hits carry to the next mook."

### J2. [MED — ✅ APPLIED] A dynamic Hazard / NPC's *attack bonus* is unspecified
> **Applied:** `Core §10.1` — NPC/dynamic Hazard attacks & defends with `3d6 + key Attribute (+2 specialty)`; an Attribute-less Hazard uses its difficulty step +0/+2/+4.

§9.4 says a dynamic non-creature Hazard "rolls like a combatant," and §10.1 sets NPC Passive at 10+Attr — but never states the **bonus an NPC/Hazard adds to its own attack roll**. Is it `3d6 + its Attribute`? `+ Trained`? For a non-creature Hazard with no Attribute listed, what does it roll?

**Fix:** "An NPC or dynamic Hazard attacks with `3d6 + its key Attribute (+2 if it has a fitting specialty)`. A Hazard with no Attribute uses its difficulty step (0/+2/+4) as that bonus."

---

## K. Social-pillar specific

### K1. [HIGH — ✅ RESOLVED & APPLIED] Can a PC be forced to **Yield** by social hits? PC agency
> **Decision (designer, locked):** a PC at Composure 0 yields the *contest*, but the **player authors how** (concede / withdraw / take a cost) and is **never told what to believe**. Applied to `Core §4.7` and `DesignDoc §12.9`. Preserves agency while keeping social a real pillar.

§4.7: "Composure 0 → **Yields**. The character concedes — agrees, breaks, withdraws, or is talked down." Applied to a **PC**, this is mechanical mind-control: an NPC reduces a player's Composure to 0 and the *player must* concede. The system never says whether social conflict can compel PC decisions — the single most contentious question in any social-combat system.

**Fix:** state it. Common resolution: "Against a PC, reaching Composure 0 means they must either concede **or** accept a Condition/cost to hold out — the *player* chooses how yielding looks; the table never dictates a PC's belief." Or restrict full social combat to NPCs.

### K2. [MED — ✅ APPLIED] The line between "roll social conflict" and "just talk" is fuzzy
> **Applied:** `Core §4.2` now defines the trigger — roll a Composure contest only when a participant actively resists *and* there's a real stake in shifting their position; otherwise talk it out.

§4.2 says conversational scenes "skip dice." §4.7 has a Composure track that empties via social hits. When does a conversation become a Composure-draining contest vs. freeform talk? Undefined → either everything becomes social combat or nothing does.

**Fix:** define the trigger (e.g. "roll only when a participant actively resists and there's a real stake in changing their position; otherwise talk it out").

---

## L. Smaller issues / polish

- **L1 [LOW → mostly WITHDRAWN] Crit "GM's call" is a *locked* design decision, not an oversight.** DesignDoc §2 locks "Triple 6 (and other high triples — 5s, 4s — **at GM call**)." The variability is deliberate (a tone/Setting-Dial knob), so "standardize it" would override a locked call. **Revised fix:** leave the GM-call latitude; only add a one-line *default* so a table that wants consistency has one — *"unless the GM sets otherwise, only triple 6s are high triples."* Don't remove the discretion.
- **L2 [LOW] High-triple stacks on an already-large margin.** A natural 18 is both a likely 3-hit and a +1-hit crit (and may add a rider). The best roll is doubly rewarded, amplifying swing. Consider "+1 hit *or* a rider, not a result that was already 3 hits."
- **L3 [LOW] [Armor N] timing ambiguous.** "Ignore the first **N** hits you would take **each scene**" — does N apply within a single multi-hit attack (a 3-hit blow reduced to 3−N) or only across separate attacks? **Fix:** "reduce incoming hits by up to N total per scene, applied as they arrive."
- **L4 [LOW] §3 step 8 implies everyone has Lend Strength** ("the natural use for *Lend Strength*"), but it's a Command Knack you must purchase. Reword to "if you take *Lend Strength*."
- **L5 [LOW] "Coordinate" is a free +2 to an ally every round at any range.** Since only one ally-bonus applies per roll (§1.5), it mostly saves the Captain's action — fine — but verify it can't combine with Hold the Line / Battle Plan to exceed the +4 cap (ties to F1).
- **L6 [LOW] Initiative order is fixed for the scene off one Wits roll;** a low-Wits PC acts last every round of every fight, compounding D1.

---

## Priority order to fix
0. **Re-sync `Core_v1.md` to `DesignDoc.md`. ✅ DONE.** The transcription-loss cluster is applied: **F1** (§11.4 cap rule restored to Core §1.5), **C4** (§6 lethality tone+mechanic), **A1** (§8 party-scale-vs-duel pacing nuance), **C1** (Passive "actively guarding" redundancy removed). All zero-design-cost, now in the rulebook.
1. **B1** (define scene/Rest) — the one true economy gap the DesignDoc never closed; everything downstream keys off it.
2. **C1, H1, H2b** — the remaining real contradictions/undefined interactions (Passive wording, AoE defense, group Passive).
3. **K1, E1, I1** — ✅ DONE (agency + death-spiral + Hazard double-dip).
4. **J1–J2, H1, H2b, H3, I2–I3** — ✅ DONE (adversary/Hazard/AoE subsystems now runnable). **A3** ⏳ deferred to playtest.
5. **D1/D2, E2, G1** — ✅ DONE (approach-based initiative; Sharp-array GM note; single-attack ceiling documented; contested-Move break-away for kiting).
6. **[LOW]** — ✅ DONE: **L3** ([Armor N] timing), **L4** (Lend Strength wording), **L5** (Coordinate one-ally clarifier restored); **L2** folded into the E2 ceiling note; **L6** resolved by D1; **L1** withdrawn (locked GM-call crits).

**Everything actionable is now applied.** Open only by deliberate choice: **A3** & **H2a** (→ playtest). The rulebook is internally consistent and in sync with the DesignDoc.

---

## Second-pass review — what changed and what held
A friendly re-audit (auditFindings2) cross-checked these findings against the Version B playtest packet. Net result:
- **Confirmed and sharpened:** A1's reframe is now backed by the packet's own sim ("4-PC party drops a Body-8 boss in ~3.8 rounds") — the 3–5 target was always party-scale. Added **C4** (the packet says "lethality is OFF by default," directly contradicting §10.2's "Deadly by default").
- **Corrected in this doc:** A1's fix no longer suggests a "win by 0 → hit" ladder (ties hold the status quo). The ladder table now shows a compressed ladder shaves only ~1 round — Body is the real lever, the reframe is the honest fix.
- **Downgraded:** **F2** (Riposte) and **B2** (per-scene Push) — Riposte is already Reaction-capped; per-scene Push is a stated tone dial, not a defect.
- **Better fix text adopted:** **E1** (non-stacking Conditions over a global penalty floor), **D1** (approach-based initiative).
- **Still open / unchanged in severity:** B1, C1, F1, H1, K1, I1 — the second pass agreed with all of these.

---

## Third-pass review — alignment against DesignDoc.md (do the fixes break the intended design?)
Every fix above was re-checked against the five **non-negotiable Pillars**, the **anti-goals**, and the **locked decisions** in `DesignDoc.md`. The headline: **most findings are not design flaws at all — they are fidelity losses where `Ortocorda_Core_v1.md` abbreviated a rule the DesignDoc had already specified.** A few of my *fixes* were over-engineered and have been pulled back so they stop fighting the design. Verdicts:

| Finding | Design verdict | What changed in the fix |
|---|---|---|
| **A1** pacing | **Not a flaw — already accepted.** §8: "a symmetric 1v1 duel runs ~6–7 rounds… **Accepted by design**"; party sim ~4.6 rds, on target. | Lead fix = **reframe the core's language** to party-scale (the DesignDoc nuance the rulebook dropped). Tuning Body/ladder demoted to last resort — **Body 5 and the 0–4/5–9/10+ bands are locked/sim-validated** (§8), so don't casually move them. |
| **F1** +4 cap | **Not a hole — fully defined in §11.4**, just not transcribed. | Reframed to "restore §11.4 verbatim into core." No invented accounting. |
| **E1** death-spiral | **Penalties uncapped is *deliberate*** (§11.4 "vulnerability stays dangerous"). | Fix held to a **clarification** (non-stacking + Shaken-applies-to-defense). A global penalty cap is explicitly *off the table* unless playtest forces it. |
| **C4** lethality | **"Leans deadly" is the intended tone** (§6/§8). | Rewrote to **keep the deadly lean while pinning the mechanic** (Body 0 = defeat; [Lethal]/deadly stakes = death) — no longer says "OFF by default." |
| **L1** crits | **GM-call triples are LOCKED** (§2). | Largely **withdrawn** — now just offers an *optional* default, preserving GM discretion. |
| **G1** kiting | Design already provides the lever: **"the Move meets opposition"** (§12.4) + capped 2–5 zones. | Dropped the bolt-on **Dash/Charge** subsystem in favor of the existing contested-Move lever (Pillar 2). |
| **H1** Blast | Real ambiguity (design leaves it open too). | Fix steered to **"vs each target's Passive"** (one roll, no flurry) to respect Pillar 2. |
| **H2a** Suppress | **Not a contradiction — "Inflict" is a no-roll verb by design** (§11.1). | Reframed as a **catalog-balance watch-item** under the *already-open* §8 play-pass; don't add a contest. |
| **D1** Wits | Design tolerates imbalance ("**no perfect balance**" anti-goal) but the fix is *pro-design*. | Approach-based initiative **echoes** §3's "approach sets the Attribute" — kept, but noted as polish, not a structural defect. |
| **I1** dynamic Hazard | **Design's own §14.2 rationale implies the fix** (Bite substitutes for *not* having a turn). | Strengthened by citing §14.2; scaling tied to the §8 sim assumption. |
| **B1, C1, H2b, J1–J2, K1, A3, E2** | Genuine gaps/contradictions **the DesignDoc does not resolve** (or resolves the way the fix proposes). | Fixes stand; all are clarifications that pass the §10 Design Checklist. |

**Net:** no fix, as now written, breaks a Pillar. The ones that *would have* (lower Body 5, standardize crits, add movement actions, add a roll to an Inflict, cap penalties) have been pulled back to the design-native option. The single most useful reframing for the designer: **treat `Core_v1.md` as an out-of-sync compile of `DesignDoc.md`.** A large share of CRIT/HIGH items (A1, F1, C4, and the C1 redundancy) are fixed simply by **re-syncing the core text to the DesignDoc** — no new design required.

**One-line summary:** the *framework* (3d6, three pillars, one resolution verb) is clean, setting-agnostic, and the DesignDoc already anticipated most of this audit. The real work is (1) **re-sync the core rulebook to the DesignDoc** (recovers F1, C4, A1's nuance, the cap rules), and (2) fill the few true gaps the DesignDoc never closed — **define "scene"/"Rest" (B1), PC social agency (K1), mob/Hazard procedures (J1–J2, I1), and the AoE defense question (H1/H2b)** — all as clarifications that honor the five Pillars.
