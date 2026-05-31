# BaseRulesetV3 — Recommendations & Work Tracker

Working list derived from `BaseRulesetV3_Hostile_Audit.md`, validated against `BaseRulesetV3.md` and `DesignGoals.md`. Each item notes the validity assessment, the concrete defect, and the proposed fix. Check items off as we resolve them.

**Status legend:** `[ ]` todo · `[~]` in progress · `[x]` done · `[-]` won't fix / rejected

---

## P0 — Must fix before serious playtest

### [x] 1. Critical Failure contradicts the winner/loser model
- **DONE (V4):** Resolved by **removing Critical Failure entirely** (simpler than a priority stack; also makes the "Three Tiers" heading literally true and pre-empts edge cases in items 7/8). A bad roll simply loses; severity is set by the *winner's* margin. The natural 16–18 Critical Success and the Strain backlash (double/triple 1s on abilities) are the only remaining "swing" mechanics. Replaced the old "Roll Priority" block with a short "Resolving a Roll" section. Downstream rewrites: Fixed DC Outcomes (dropped nat 3–5 row, folded hard consequence into "lose by 3+"), Saves (nat 16–18 auto-success kept, auto-fail dropped), Hazards Fight Back + Dangerous Hazards (scaled to margin), Treasury Phase (shrink on failure by 3+), Quick Reference tier table (removed crit-fail row). **Death Saves keep both their own naturals** (nat 16–18 revive, nat 3–5 = two failures) as a contained subsystem exception.
- **Validity:** Confirmed. Genuine logical contradiction, the single most important finding.
- **Defect:** Line 69 defines the winner as "whoever rolled higher," but line 93 says a natural 3–5 is a Critical Failure "even if your modifiers would give you a high total or a winning margin." A character with the higher total is therefore both the winner and the loser. The "both sides roll natural 3–5" case is undefined; tie-vs-crit-fail interaction is undefined; fixed-DC crit-fail benefit chooser is undefined.
- **Fix:** Add a "Roll Priority and Edge Cases" subsection with an explicit priority stack:
  1. If either side rolls a natural 3–5, that side loses regardless of total.
  2. If both sides roll a natural 3–5, result is a tie with a GM complication (or reciprocal complications).
  3. If no Critical Failure occurs, compare totals.
  4. Natural 16–18 grants Critical Success only if that side wins after the above.
  5. For fixed DCs, a player Critical Failure lets the GM choose from an obstacle-critical menu.
- **Decision needed:** Keep "nat 3–5 always loses" OR adopt the softer "nat 3–5 is a crit fail only if you also fail to beat the opposition" (a `DesignGoals` watchpoint). Affects outcome frequency for high-skill characters (~4.63% catastrophic-failure rate even on tasks they mathematically beat).

### [x] 2. Fixed DCs are called opposed rolls but lack a complete tier procedure
- **DONE (V4):** Added "Fixed DC Outcomes" table to Core Rules and rewrote the lock example in "Winning and Losing" so the milder loss is the softer consequence (removes the inversion).
- **Validity:** Confirmed. Real underdefinition; also produces an inversion where losing by a little is worse than losing by a lot.
- **Defect:** DCs don't roll naturals, don't generate MoS except by subtraction, and the lock example (line 75) makes "success with cost" (lose by 1–2 = jam picks) worse than "standard success" (lose by 3+ = hold firm, no progress). Same ambiguity in hazards, Treasury, stabilization, DC 11 attacks.
- **Fix:** Add a dedicated "Fixed DC Outcomes" table:
  - Win by 3+: full success.
  - Win by 1–2: success with cost.
  - Tie: no progress / status quo.
  - Lose by 1–2: failure with soft complication.
  - Lose by 3+: failure with hard stop / lost opportunity.
  - Natural 3–5: critical complication.
  - Natural 16–18 and win: critical benefit.

### [x] 3. Saves are used but never defined
- **DONE (V4):** Added a "Saves" subsection to Core Rules (3d6 + Attribute vs DC, no Skill, wound penalties apply, meet-or-beat, naturals = auto success/fail with Death Saves excepted, reaction with no action cost). Note: chose meet-or-beat + auto naturals over the audit's literal "Critical Benefit on saves" wording, since a save has no opposition to apply a tier against.
- **Validity:** Confirmed. "Might Save / Presence Save / Death Save" appear (lines 169, 379, 796) with no procedure.
- **Defect:** Unstated whether skill applies, whether wound penalties apply, whether naturals trigger, whether ties go to status quo, and whether a Save is an action/reaction/passive.
- **Fix:** Add a "Saves" paragraph to Core Rules: `3d6 + Attribute vs DC`, no Skill unless a rule says otherwise; wound penalties apply; natural 16–18 and 3–5 apply normally, except Death Saves use their own listed natural results.

### [x] 4. Hazard pacing is numerically and textually inconsistent
- **DONE (V4):** Fresh recalibration from `Integrity = (dmg/contributor/round) × contributors × target rounds`, modeling a realistic party of 4 at modifiers {+5,+4,+3,+2} (party of 4, routine lasts 3–4 rounds). Computed per-round party throughput: DC 8 ≈ 13, DC 11 ≈ 7.4, DC 14 ≈ 3.0, DC 17 ≈ 0.75. Result: **Minor 12 (was 8), Standard 24 (confirmed), Major 14 (confirmed), Epic = 2–3 gated phases of ~10–14 each (was flat 20+)**. The derivation showed the audit's "broken" claim was an artifact of assuming an all-+5 party; the real defects were Minor being too low, Epic's flat pool being an unplayable grind (~0.75/round), and the table lacking a rationale. Rewrote the table, the "Sizing Integrity" section (now shows the formula + throughput-by-DC table + why Major < Standard), and the QR hazard line. Changed "turns" → "rounds" throughout. Worked Example 5 (Standard 24) still consistent.
- **Validity:** Confirmed defect, though the specific fix diverged from the audit: a derived model *validated* Standard 24 / Major 14 rather than replacing them, and `DesignGoals` 216–219 (6/12/18/24+) was rejected as canonical because its monotonic scale doesn't match the throughput math. Math independently verified.

### [x] 5. Action economy is universal, but exploration says it is not round-based
- **DONE (V4):** Tweaked the exploration intro to carve out the exception (Complex Hazards run in rounds; Simple Legs and travel don't). Added a "**Hazard Rounds and Actions**" paragraph to the Hazards section: during a hazard round each character gets one Action + one Minor Action (so they can roll against the Hazard *and* recover a condition same round); outside hazards, Minor-Action condition recovery instead needs a meaningful pause at the GM's call.
- **Validity:** Confirmed (minor/adjudicable but real).
- **Defect:** Core says one Action + one Minor Action per round (line 142); exploration says it doesn't use rigid rounds (line 491), yet hazards use "each round" and condition recovery needs a Minor Action. Whether hazard rounds grant a Minor Action, and what "Minor Action" means outside rounds, is unstated.
- **Fix:** Define "Exploration Rounds" for Complex Hazards and covert/action scenes: each character gets one Action + one Minor Action per hazard round. Outside rounds, Minor-Action recovery requires a meaningful moment of safety.

---

## P1 — High-priority design / procedure failures

### [x] 6. Bonus stacking breaks the 3d6 curve
- **DONE (V4):** Added a "Modifiers & Stacking" subsection to Core Rules (after Actions & Economy) plus a QR entry. Two limits: (1) **+5 cap** on situational bonuses per roll; (2) **one coordination bonus per roll** (largest of Aid/Tactical Directive, Exploit Weakness, Coordinated Assault, Inspiring Charge, Battle Plan, Rousing Speech). Attribute, Skill, and equipment Quality are intrinsic and excluded from the cap; penalties (wounds, conditions, enemy's own condition) are never capped so vulnerability stays dangerous. Self-buffs (Momentum, Ambush, Steady Aim) stack up to the cap. Worked example included. This collapses the audit's +15–18 nova to roughly Attribute+Skill+5.
- **Validity:** Confirmed. Every modifier in the audit's stack exists at the cited values; no global cap. `DesignGoals` independently flags the small-modifiers-matter goal.
- **Caveat:** The full +15–18 stack requires multiple allies focusing one roll (a "nova" setup), but nothing in the rules prevents it.
- **Fix:** Add a "Modifier Stacking" rule: cap situational bonuses at +5 total (excluding Attribute, Skill, armor, wound penalties); only one "coordination" bonus per roll; conditions remain penalties.

### [x] 7. Focus Fire Fast Variant is not a complete procedure
- **DONE (V4):** Added a 6-step Fast Variant procedure to Combat + a "Mixed conditions" rule. Resolves every audit question: (1) one shared defense roll with broadly-applicable modifiers (Defend/shield/wounds/conditions); (2) attackers roll separately, capped per item 6; (3) single highest Wound result lands full with its riders; (4) every other hit = exactly 1 Wound, no bonus Wounds, but a **natural 16–18 secondary hit may apply one non-damage Critical Benefit (a condition)**; (5) Reciprocal Cost applies only to the full-damage exchange; (6) a defender natural 16–18 cleanly avoids and may apply one non-damage benefit. Mixed melee/ranged/cover handled by grouping attackers who share the defender's situation. The "defender nat 3–5 crits every attacker?" question is moot (crit-fail removed, item 1). Also fixed the Steel Curtain QR line ("roll separately vs. each" → "resolve with Focus Fire") — part of item 20. Worked Example 2 verified still consistent.
- **Validity:** Confirmed.
- **Defect:** Unspecified: does a defender nat 3–5 upgrade every attacker; do non-highest nat 16–18 hits matter; can extra hits carry riders (conditions, poison, Deathstroke, Lethal); are reciprocal costs applied to all successful attackers; how do shields/Prone/Grappled/Exposed/Momentum interact; how are mixed melee/ranged attackers handled.
- **Fix:** Write a numbered step procedure (defense roll → each attacker rolls → determine hits → apply highest full → others 1 Wound, rider only on natural crit → defender crit-fail upgrades only the highest → cost applies to full-damage exchange).

### [x] 8. Asymmetric intents create passive-defense exploits
- **DONE (V4):** Replaced flat DC 11 with **Passive Defense = 11 + target's Attribute** (Might, or Cunning vs ranged), minus wound/condition penalties, no Skill. Framed as *generalizing* the old 11 (unremarkable target still 11; Legendary warrior = 16), so it never weakens existing balance and only removes the "blindside a master as easily as a peasant" exploit. Updated the Pair Off step, rewrote the Asymmetric Intents paragraph (defines Passive Defense, notes focus-firing a distracted target just rolls vs the static value, adds a defensive/evasive-action exception that grants an active defense roll), and added a QR bullet. Other DC 11 uses (saves, social unopposed, hazard/domain DCs, concealment) left intact — not passive defense.
- **Validity:** Confirmed. Flat DC 11 vs a competent (+5) defender's opposed roll is a large swing; attacking non-attackers becomes the dominant move and movement/power-use becomes dangerous.
- **Fix:** Use passive defense = `11 + relevant defensive modifiers` or `10 + Attribute + Skill` instead of flat DC 11; OR let every attacked target roll defense, but only targets who attacked the same opponent deal damage back.

### [x] 9. Influence Tracker lacks multi-faction targeting rules
- **DONE (V4):** Added a "Declare a target, then resolve" paragraph: each lead declares Undecided / a specific rival's bloc / or a direct rebuttal. **Draws roll vs DC 11** (multiple factions may court the same source — proportional division if overclaimed, so a speaker is "unopposed" whenever no one rebuts them); **rebuttal is the opposed-roll case** ("a rival's roll") — winner blocks the rival's movement that round. Reaffirmed all pools (incl. "most points" for steals) read from the **start-of-round snapshot**, so an emptied pool never depends on speaking order. Updated the Victory bullet: check victory only **after all movement (rolls + guaranteed shifts like Broker) is applied**; simultaneous threshold → highest final total wins, exact tie → one final head-to-head exchange. Updated QR. Worked Example 4 still consistent.
- **Validity:** Mostly confirmed; audit slightly undersells V3 (proportional overclaim division at line 466 and start-of-round snapshot already exist).
- **Defect:** Open questions: who rolls against whom in 3–4 faction debates; when is a speaker "unopposed"; simultaneous threshold crossings; whether Broker can win before rolled arguments resolve.
- **Fix:** Add a declaration step (each faction names lead speaker + target pool; mutual/shared targets contest, else vs DC 11; gains from start-of-round pools; simultaneous threshold → highest total wins, ties trigger one final exchange; Broker resolves in the movement step, no victory declaration until all movement applied).

### [x] 10. Several abilities are too broad / automatic for the stated design
- **DONE (V4):** Moderate rebalance (user-chosen). **Changed 6 abilities:** Legendary Oration (now requires a roll, lasts 3 rounds, only opponents who hear); Aura of Dread (only enemies who see/hear you); Irrefusable Offer (major/opposed NPCs get a Presence Save DC 11+Presence, ordinary NPCs still fold); Trailblazer (specialty terrain narrowed to one declared environment); Ancient Secrets ("solution" → concrete lead/advantage, party still acts); Phantom (unseen, but overt acts still raise Heat — no longer a Heat-subsystem off-switch). Synced all six QR ability-table rows. **Added a "Vetting automatic and scene-wide effects" checklist** to Custom Abilities (institutionalizes the audit's shared template). **Deliberately left as-is, with reasons:** Inspiring Charge (defused by item 6 coordination cap), Broker (timing fixed by item 9; 2/16 pts modest), Terror (already save + Boss immunity + telegraph + Strain + single target), Dismantle/Bypass (softened by item 4's Minor 12; Strain-limited specialist niche), Turn the Room (single speaker, Resolve drain self-limits), Suppressing Fire (built-in choice = counterplay; one Zone, costs Action).
- **Validity:** Direction confirmed and corroborated by `DesignGoals` 358–361; some specifics overstated (Terror/Nerve Strike have Boss immunity + telegraph; Binding Terms/Irrefusable Offer have override clauses; Trailblazer excludes Hazards; Broker moves only 2/16 points).
- **Watchlist:** Suppressing Fire, Inspiring Charge, Legendary Oration, Aura of Dread, Terror, Irrefusable Offer, Turn the Room, Broker, Dismantle, Bypass, Trailblazer, Phantom, Ancient Secrets.
- **Fix:** Run every automatic/scene-wide ability through a shared template (requires a roll? once per scene/session? can it end a scene? bypass a subsystem? stack with large modifiers? fictional requirements/immunities?). Where it fails, require a roll, narrow target, shorten duration, or make it create an opening rather than solve the obstacle.

### [x] 11. Damage cap and bonus-Wound language is inconsistent
- **DONE (V4):** Added a "Bonus Wounds vs. separate Wound instances" definition to Damage & Wounds: **bonus Wounds** (Lethal/Deathstroke/Killshot) are part of the triggering hit and respect its cap (max 4); **separate instances** (delayed poison, Riposte/reciprocal, Cleave's second target, environmental) are their own events that don't count against the hit's cap (so Deathstroke 4 + poison 1 = two instances, not a 5-Wound hit). Added a "Flat-Wound effects ignore armor" rule (stated-Wound effects skip the damage formula, so armor has nothing to subtract). Reworded **Thick Skin** ("reduce the Wounds from one incoming hit or effect by 1") and **Preventive Care** ("next hit or effect deals 1 fewer Wound") + synced both QR rows. **Left Miracle Worker unchanged** — its 2×2 in-scene healing is a healing-balance question, not a cap inconsistency; flagged for playtest, not a correctness defect.
- **Validity:** Confirmed; corroborated by `DesignGoals` 359.
- **Defect:** Unclear whether Riposte (1 Wound reciprocal) is capped/armored; whether Poison Craft's delayed +1 Wound can push one attack above 4; Preventive Care "ignore next 1 Wound" wording (prevent 1 of a 3-Wound hit, or only trigger on a 1-Wound hit?); Thick Skin wording; Miracle Worker + First Aid in-scene healing total.
- **Fix:** Define "bonus Wounds" vs "separate Wound instances." State whether delayed poison and reciprocal wounds are part of the triggering hit or separate uncapped harm. Reword Thick Skin and Preventive Care as "reduce the Wounds from one incoming hit/effect by 1."

---

## P2 — Medium-priority gaps and contradictions

### [x] 12. Conditions are unevenly specified
- **DONE (V4):** Added **Grappled** to the Combat Conditions table (was only in QR + grappling section). Added a "Reading the conditions" block to Core Conditions resolving the cross-cutting ambiguities once (rather than a duplicate glossary that would drift): how "-3" penalties apply to attacks/defenses/checks **and to Passive Defense** (ties to items 6 & 8), conditions-on-enemies reduce *their* roll, Prone/grapples-count-as-attacks, Depleted's "task type" defined, Disarmed weapon location/retrieval, Discredited's mechanical meaning (can't deal Resolve damage with the holed line until reframed). Tightened the Exposed/Prone/Disarmed table rows to match.
- **Validity:** Confirmed. Grappled appears in the QR conditions table (line 1045) and grappling section but not the Combat Conditions table (301–306). Exposed "next contested roll" may not apply to non-contested DC 11 attacks. Depleted "same task type" undefined.
- **Fix:** Add a condition glossary with mechanical examples; specify for each whether it affects attacks, defenses, saves, fixed-DC rolls, and non-combat actions.

### [x] 13. Death, stabilization, and healing have missing state transitions
- **DONE (V4):** Added a 4-step "Downed — the state sequence": (1) Downed at damage resolution, first Death Save next round; (2) stabilizing clears **successes but not failures** (re-damage resumes with old failures); (3) **healing above 0 restores consciousness and fully clears the track** (both successes and failures), heal-while-Downed allowed, *unless an ability says otherwise*; (4) death reversal requires **access to the body**. Tweaked **Resuscitate** (needs an accessible body; its "two failures marked" is the explicit exception to step 3) and **Unbreakable** (usable while you still have the Resolve to pay; spending your last point leaves you Shattered but alive).
- **Validity:** Confirmed. On re-damage after stabilization, failures persist (line 178) but successes are unaddressed.
- **Defect:** Open: Downed-at-simultaneous-resolution timing; whether stabilization clears successes; First Aid on Downed-but-unstabilized; whether healing from 0 restores consciousness; Resuscitate with inaccessible/destroyed body; Unbreakable at exactly 1 Resolve.
- **Fix:** Add a Downed state sequence (downed at resolution → death saves next round → stabilization clears successes not failures → any healing from 0 stabilizes + wakes unless stated → death-reversal requires body access).

### [x] 14. Domains are not playable without GM invention
- **DONE (V4):** Added a **"Creating a Domain"** section: attribute points by scale (Minor 4 / Standard 6 / Major 8, max +3 at creation), Sovereignty 10+Unity, Stability 5, Treasury start d8 (d6/d10 by wealth), plus **maximums and recovery caps** (Sovereignty ≤ 10+Unity, Stability ≤ 5, Treasury ≤ d12). Added **"Two actions, and pairing rivals"** (every active Domain incl. rivals takes 2 actions; declare-then-pair opposing actions as opposed rolls, unopposed vs DC; **no domain armor**). Added a **personal-skills-per-action table** (Campaign→Tactics/Command/Swordsmanship, etc.). Added the **Bankrupt+Broken terminal-collapse rule** (1d6 Sovereignty/Season, no actions). Added **condition duration** (persist across Seasons until the listed recovery action clears them).
- **Validity:** Confirmed. Actions exist; creation/limits do not.
- **Defect:** Missing: domain creation, starting Treasury, Sovereignty/Stability recovery caps, whether rivals get two actions, simultaneous opposed-action pairing, domain damage mitigation, valid personal skills per action, Bankrupt+Broken simultaneity, condition duration if ignored.
- **Fix:** Add a one-page Domain procedure (create → distribute points, set Stability 5 / Sovereignty 10+Unity / Treasury d8; each active domain takes two actions; declare → pair conflicts → resolve unopposed vs DC; valid skills per action; recovery caps).

### [x] 15. Vessels are an overlay, not a usable rule
- **DONE (V4):** Chose to flesh out (not cut), framed explicitly as an **optional module**. Added Movement & Mounted Weapons, Ramming & Collision (Ram value → Wounds + Crew Hit, rammer takes half), Repair (Cunning + Engineering DC 11 = 1 Wound; Long Rest = 3), and the key gap — **Disabled at 0 Wounds** (vessel stops/founders/crashes; everyone aboard Might Save DC 11 or 1 Wound, more via Environmental Damage table). Added a 5-row **Example Vessels** table (mount, war-horse, cart, sailing ship, war galley) with Attributes/Wounds/Ram.
- **Validity:** Confirmed.
- **Defect:** No example vessel attributes, repair, movement/range, collision/ram, mounted-weapon damage, crew-size effects, or 0-Wound passenger consequences.
- **Fix:** Either cut to a short optional sidebar OR add three example vessels + a 0-Wound consequence rule.

### [x] 16. Advancement has no long-term containment
- **DONE (V4):** Set **Specialization III as the default ceiling** per skill (beyond requires GM/campaign-tier permission) in both the progression table and QR. Changed abandoning training to **bank the milestone** (resuming needs a fresh training arc) instead of losing the pick.
- **Validity:** Confirmed. Line 259 explicitly states no cap on Specialization tiers.
- **Defect:** A long campaign lets a character buy every ability in a skill (vertical power via accumulation, against the horizontal-progression goal). "Abandoning loses the milestone pick" (line 263) is harsh.
- **Fix:** Cap Specialization at III per skill in base rules (or require campaign-tier permission beyond III). Let abandoned training bank the milestone but require a new training arc.

### [x] 17. Attribute substitution is too permissive
- **DONE (V4):** Added an "Off-attribute rolls have a cost" paragraph to Skills: allowed only when the approach *genuinely changes the method*; GM rejects relabels; substitutions may change the consequence profile, limit Critical Benefits, or take longer. Test: "a different way of doing it, or the same thing wearing a different number?"
- **Validity:** Valid design concern; adjudicable.
- **Defect:** With only three Attributes, players push their best Attribute into many rolls; line 115 permits this broadly.
- **Fix:** Add: off-attribute rolls allowed when the approach genuinely changes the method, but may change the consequence profile, limit Critical Benefits, or require a different skill; GM rejects substitutions that merely re-label the same action.

### [x] 18. Equipment has terminology and scaling problems
- **DONE (V4):** Fixed Masterwork to use the correct ladders (weapon Light → Standard → Heavy; armor Light → **Medium** → Heavy), capped at Heavy, and clarified stacking: stacks with a permanent Quality modifier, but two temporary upgrades don't stack. Synced the QR row.
- **Validity:** Confirmed, concrete bug. Masterwork (line 861) says "Light → Standard, Standard → Heavy" but armor tiers are Light/Medium/Heavy.
- **Defect:** Also: Fine Heavy Armor = Armor 4, Unbreakable Formation can push to Armor 5; interaction of temporary upgrades with Quality unspecified.
- **Fix:** Correct terminology to Light → Medium → Heavy. Clarify whether Masterwork can create Heavy+/Quality-equivalent gear and whether temporary armor upgrades stack with Quality and Formation.

---

## P3 — Editorial / usability

### [x] 19. The V3 preface claims "three small changes" but lists more
- **DONE (V4):** Changed "three small changes" → "four small changes" (movement, one voice, snapshot, victory threshold), plus the two ability re-tunes.
- **Validity:** Valid nitpick. Four substantive changes listed (movement, one-voice, snapshot, victory threshold) before the abilities bullet.
- **Fix:** Reconcile the count in the preface (lines 11–20).

### [x] 20. The Quick Reference omits or compresses precision-sensitive rules
- **DONE (V4):** Reconciled throughout as we went, plus a final pass. Steel Curtain QR fixed (item 7); hazard values + derivation updated (item 4); crit-fail row removed (item 1); Influence/Modifiers/Passive Defense/condition rows synced (items 6/8/9/12); ability rows synced for every ability we changed (items 10/16/18/21). This pass **added the two genuinely missing pieces**: a QR **Saves** note and a **Downed sequence** note (after Death Saves), and **Domain setup/turn + Domain Critical Benefits** to the Domains QR bullet. QR conditions table keeps Grappled; edge cases live in Core (correct summary/detail split).
- **Validity:** Confirmed. Steel Curtain QR (line 1169) says "roll separately vs. each" while full text (line 734) says use the Focus Fire procedure. Domain critical benefits absent from the benefit table (985). Saves still undefined. Hazard values repeat the questionable table.
- **Fix:** Align QR phrasing with full text for sensitive procedures; add Domain critical benefits; add Saves; update Hazard values after item 4.

### [x] 21. Several abilities use setting-force language that can hijack GM authority
- **DONE (V4):** Added "ordinary opposition" dials to the four not already handled in item 10. **Binding Terms:** ordinary parties bound; major NPCs can break it by accepting Exposed + fallout. **Predator's Sense:** auto-detects ordinary concealment; rolls +3 vs supernatural/expert (DC 14+). **Forbidden Knowledge:** protected mysteries yield a true *lead*, not the whole solution. **Perfect Disguise:** fools ordinary scrutiny; a suspicious associate may contest (Cunning vs Infiltration). (Irrefusable Offer, Ancient Secrets, Phantom were already softened in item 10.) Synced all four QR rows.
- **Validity:** Mostly valid; some flagged abilities already have escape clauses.
- **Watchlist:** Binding Terms, Irrefusable Offer, Predator's Sense, Forbidden Knowledge, Ancient Secrets, Phantom, Perfect Disguise.
- **Fix:** Use "against ordinary opposition" language; add stronger contest procedures for major NPCs, supernatural protections, or scene-defining mysteries.

---

## Suggested execution order (from the audit's revision plan)

1. Rewrite critical / tie / fixed-DC / save procedures. *(items 1, 2, 3)*
2. Add a global modifier stacking rule. *(item 6)*
3. Rebuild the Hazard table from expected contributors and rounds. *(item 4)*
4. Add complete Focus Fire and Influence step procedures. *(items 7, 9)*
5. Run the ability audit for automatic / scene-wide / subsystem-bypass effects. *(items 10, 11, 21)*
6. Add missing state transitions for Downed, conditions, exploration rounds, Domains, Vessels. *(items 5, 12, 13, 14, 15)*
7. Clean up advancement, attribute substitution, equipment terminology, QR drift, preface count. *(items 16, 17, 18, 19, 20)*

## New sections to add or rewrite
- Core Rules: "Roll Priority and Edge Cases"
- Core Rules: "Fixed DC Outcomes"
- Core Rules: "Saves"
- Core Rules: "Modifier Stacking"
- Conditions: expanded glossary
- Combat: Focus Fire step procedure
- Social: Influence declaration + simultaneous-threshold procedure
- Exploration: Complex Hazard rounds + recalibrated Integrity table
- Domains: creation + turn pairing
- Abilities: automatic-effect audit + stacking cleanup
