# Hostile Audit of BaseRulesetV3.md

Scope: `C:\Users\rinsl\Desktop\AI\TTRPG Ruleset\BaseRulesetV3.md`

Lens: hostile rules editor plus professional TTRPG designer. This pass looks for contradictions, broken procedures, exploitable math, unclear table operations, and places where the design goals are undercut by the actual text.

## Executive Verdict

V3 is a coherent draft with a strong core instinct: 3d6, few attributes, MoS-driven consequences, and unified pillar language. The system wants fast, dangerous, readable play. The biggest problems are not concept-level; they are procedural. The text frequently announces a clean universal rule and then leaves unresolved exceptions that a table must adjudicate under pressure.

The serious failures are:

- Critical Failure is internally contradictory and can erase the meaning of totals.
- Fixed DC opposition is philosophically "opposed" but mechanically underdefined.
- Hazards were revised, but the new integrity table and pacing math are inconsistent.
- Influence scenes still lack enough procedure for multi-faction play.
- Focus Fire, asymmetric intents, and several abilities need timing and stacking rules.
- The ability list contains multiple effects that break the stated bounded-progression and small-modifier commitments.

Nothing here requires tearing out the core engine. But the rules need a stabilization pass before playtest data will be clean, because too many failures currently depend on GM interpretation rather than the system.

## P0: Must Fix Before Serious Playtest

### 1. Critical Failure contradicts the winner/loser model

Relevant text: lines 69, 73-77, 81-95, 979-981.

The rules first define the winner as the higher total and say tiers apply to whoever wins. Then Critical Failure says "the loser rolled a natural 3-5." Then the edge case says a natural 3-5 is a Critical Failure "even if your modifiers would give you a high total or a winning margin."

That creates an unresolved rules collision:

- If I roll natural 5 + 12 = 17 against your 14, did I win by total or lose by critical failure?
- If Critical Failure overrides the total, what is the MoS?
- If both sides roll natural 3-5, do both fail, does the higher total win, or does the exchange become a tie?
- If a natural 3-5 ties the DC after modifiers, does the tie rule or the Critical Failure rule apply?
- Against a fixed DC, who chooses a Critical Benefit if the "opposition" is a lock, river, poison, or abstract clock?

This is not just editorial. It changes outcome frequency. A master with large modifiers still suffers a catastrophic failure on 4.63% of all rolls, even on tasks they mathematically beat. That may be intended, but the procedure must say so cleanly.

Smallest fix:

Replace the current edge case with an explicit priority stack:

1. If either side rolls natural 3-5, that side loses regardless of total.
2. If both sides roll natural 3-5, the result is a tie with a GM complication, or both suffer a reciprocal complication.
3. If no Critical Failure occurs, compare totals.
4. Natural 16-18 grants Critical Success only if that side wins after the above.
5. For fixed DCs, a player Critical Failure lets the GM choose from a short obstacle-critical menu.

Alternative if you want competence to matter more: natural 3-5 is a Critical Failure only if the roller also fails to beat the opposition. DesignGoals already lists this as a watchpoint.

### 2. Fixed DCs are called opposed rolls but do not have a complete tier procedure

Relevant text: lines 65-75, 81-89, 282, 500, 539, 554, 648.

The core claim is that every roll is opposed and the obstacle's DC is its "roll." But DCs do not roll natural criticals, do not generate their own MoS except by subtraction, and do not have clear success-with-cost behavior when they "win."

The lock example says a lock that wins might jam picks, hold firm, or trigger an alarm. But tier logic makes the least severe failure ambiguous. If the player loses by 1-2, the obstacle has a Success with Cost. Cost to whom? The lock? The player? The fiction? If the player loses by 3+, the obstacle has a Standard Success, which the example frames as "hold firm with no progress." That means losing by a little can be worse than losing by a lot.

This same ambiguity appears in hazards, Treasury rolls, stabilization, and asymmetric attacks against DC 11.

Smallest fix:

Create a dedicated "Fixed DC Outcomes" table:

- Player wins by 3+: full success.
- Player wins by 1-2: success with cost.
- Tie: no progress/status quo.
- Player loses by 1-2: failure with soft complication.
- Player loses by 3+: failure with hard stop or lost opportunity.
- Player rolls natural 3-5: critical complication.
- Player rolls natural 16-18 and wins: critical benefit.

This preserves the unified roll while giving fixed opposition language that actually works at the table.

### 3. Saves are used but never defined

Relevant text: lines 169, 379, 796, 817, 1060, 1183.

The rules use "Might Save," "Presence Save," and "Death Save," but there is no save procedure. A reader can infer `3d6 + Attribute vs DC`, but the document never says:

- whether skills ever apply,
- whether wound penalties apply,
- whether natural 16-18 and 3-5 apply,
- whether ties go to the status quo,
- whether a "Save" is an action, reaction, or passive roll.

This matters because Terror uses a Presence Save against `DC 11 + your Presence`, vessel crew hits use Might Save DC 11, and death saves use DC 11 Might. If saves ignore skill but include wound penalties and natural failures, their probabilities are very different from the rest of the engine.

Smallest fix:

Add a "Saves" paragraph in Core Rules: "A Save is `3d6 + Attribute vs DC`, with no Skill unless a rule says otherwise. Wound penalties apply. Natural 16-18 and natural 3-5 apply as normal, except Death Saves use their own listed natural results."

### 4. Hazard pacing is numerically and textually inconsistent

Relevant text: lines 22-30, 491-500, 541-552, 912, 1139. Compare DesignGoals lines 213-224.

V3 says the new Hazard math fixes too-fast collapse. It also says routine Integrity is about 6 per contributing character. But the table gives:

- Minor: DC 8, Integrity 8
- Standard: DC 11, Integrity 24
- Major: DC 14, Integrity 14
- Epic: DC 17+, Integrity 20+

This conflicts with DesignGoals, which says to preserve Minor 6 / Standard 12 / Major 18 / Epic 24+. It also creates strange pacing. Approximate expected half-MoS Integrity damage:

- `+5` character vs DC 11: 2.52 per roll.
- Four such characters vs Standard 24: about 10.1 per round, so about 2.4 rounds, not 3-4.
- `+5` character vs DC 14: 1.21 per roll.
- Four such characters vs Major 14: about 4.85 per round, so about 2.9 rounds, not 4-5.
- `+5` character vs DC 17: 0.37 per roll.
- Four such characters vs Epic 20: about 1.48 per round, so about 13.5 rounds unless special abilities are used.

So the table does not actually produce the listed pacing. It also makes Major lower Integrity than Standard, which the text defends, but the resulting DC/Integrity pairing is not calibrated.

Smallest fix:

Separate two knobs:

- Routine hazards: Integrity scales by party size and expected contributors.
- Dangerous/worsening hazards: use lower Integrity but add explicit worsening clocks or damage.

Then replace the table with calibrated values for a baseline party assumption. Example:

| Tier | DC | Routine Integrity per contributor | Dangerous Integrity per contributor |
|---|---:|---:|---:|
| Minor | 8 | 2 | 1 |
| Standard | 11 | 5-6 | 3-4 |
| Major | 14 | 6-7 | 4-5 |
| Epic | 17+ | do not use raw HP only; require phases, weak points, or special approaches |

The Epic tier especially needs phase design rather than "big DC plus pool."

### 5. Action economy is universal, but exploration says it is not round-based

Relevant text: lines 140-156, 196, 491-505, 524-525, 548-550, 855, 879, 881.

The core rules say every character gets one Action and one Minor Action each round. Exploration then says it does not use the rigid round structure of combat/social, but hazards immediately use "each round," conditions require Minor Actions, and abilities refer to observing for one round or recovering as a Free Action.

This creates a table failure:

- During a Hazard, does every character also get a Minor Action?
- Can a character recover Depleted or Disoriented while also rolling against the Hazard?
- Outside a Hazard, what does "Minor Action" mean in exploration?
- How long is "one round observing" for Case the Joint outside combat?
- Can a character Aid and recover a condition in the same exploration beat?

Smallest fix:

Define "Exploration Rounds" only for Complex Hazards and covert/action scenes. State that during a Complex Hazard, each character has one Action and one Minor Action per hazard round. Outside rounds, Minor Action recovery requires a meaningful moment of safety and attention.

## P1: High Priority Design/Procedure Failures

### 6. Bonus stacking breaks the 3d6 curve

Relevant text: lines 81-82 of DesignGoals; BaseRules lines 154, 293, 340, 347-350, 414, 513, 751-758, 780, 820, 856.

The system claims small modifiers matter, but it does not cap situational bonuses. A plausible combat stack:

- Aid / Tactical Directive: +3
- Exploit Weakness: +3
- Coordinated Assault: +2
- Inspiring Charge: +3
- Superior or Legendary weapon: +1
- Momentum: +3
- Target Exposed or Prone: effective +3 swing

That is a +15 to +18 swing before Attribute and Skill. On 3d6, this turns the bell curve into theater. The roll is no longer uncertain; it is a crit-fishing formality with a 4.63% self-detonation chance.

Smallest fix:

Add a global modifier rule:

- No roll can gain more than +5 total from situational bonuses, excluding Attribute, Skill, armor, and wound penalties.
- Only one "coordination" bonus can apply to a roll.
- Conditions remain penalties and can stack with the cap only if you explicitly want vulnerability to be lethal.

### 7. Focus Fire Fast Variant is not a complete procedure

Relevant text: lines 278, 284, 286, 898-900, 1132.

Fast Variant says the defender rolls once against all attackers, highest-damage successful hit deals full Wounds, additional successful hits deal 1 Wound max. Missing:

- Does a defender natural 3-5 create a Critical Success for every attacker?
- Does an attacker natural 16-18 matter if they are not the highest-damage hit?
- Can additional hits inflict conditions, poison, Deathstroke, Lethal, or other riders?
- Are Success with Cost reciprocal costs applied to every successful attacker or only the full-damage attacker?
- Does Defend's +3 apply once to the shared roll, presumably yes, but what about shields, Prone, Grappled, Exposed, and Momentum against only one attacker?
- If some attackers are ranged and some melee, how are range, cover, shields, and engagement handled?

Smallest fix:

Write a step procedure:

1. Defender makes one defense roll with modifiers that apply against all attackers.
2. Each attacker rolls separately with their own modifiers.
3. Determine which attackers beat the defense.
4. Apply the single highest final Wound result in full.
5. Each other successful hit deals 1 Wound and cannot add bonus Wounds; it may apply one non-damage rider only on a natural Critical Success.
6. A defender Critical Failure upgrades only the highest-damage hit, not every hit.
7. Success-with-Cost applies only to the full-damage exchange unless the GM wants extra chaos.

### 8. Asymmetric intents create passive-defense exploits

Relevant text: lines 278, 282, 356-361, 740, 746.

If a target is attacking someone else, moving, using a power, or aiding, attacks against them roll against DC 11. That is a huge difference from opposed defense. Against a competent combatant with +5, DC 11 is much easier than an opposed roll, and there is no defensive skill expression unless the target declared Defend.

This creates odd incentives:

- Attacking anyone who is not attacking you is often the best move.
- A duelist is safer trading blows with you than attacking your ally.
- Movement becomes extremely dangerous if any enemy can convert you into DC 11.
- "Using a power" gets no defensive roll even if the power is defensive or evasive.
- Focus Fire against a non-defending, non-attacking target is unclear: do all attackers roll versus DC 11?

Smallest fix:

Use passive defense equal to `11 + relevant defensive modifiers` or `10 + Attribute + Skill`, not flat DC 11. Or let every attacked target roll defense, but only targets who attacked that same opponent can deal damage back. That preserves simultaneous intent without making non-attacks suicidal.

### 9. Influence Tracker still lacks multi-faction targeting rules

Relevant text: lines 402-406, 458-476, 785, 809, 908, 1138.

The V3 changes fix speaker count and order, but multi-faction scenes still need targeting and victory rules.

Unanswered questions:

- In a three- or four-faction debate, who rolls against whom?
- Does each lead speaker name a target faction before rolling?
- If unopposed speakers roll against DC 11, when is a speaker "unopposed"?
- Can multiple factions all claim from Undecided in the same round?
- If Undecided empties mid-round by start-of-round snapshot, can later claims still target it?
- When stealing from "the faction with the most points," is that determined at start of round or after Undecided claims?
- If two factions cross the victory threshold simultaneously, who wins?
- Can Broker's guaranteed movement win a scene before rolled arguments resolve?

Smallest fix:

Add a declaration step:

1. Each faction names a lead speaker and a target pool/faction.
2. If two or more leads target each other or the same audience, compare their rolls as a contest; otherwise roll against DC 11.
3. All gains are calculated from start-of-round pools.
4. If multiple factions cross threshold, the highest final total wins; ties trigger one final exchange between tied factions.
5. Broker resolves in the same movement step and cannot declare victory until all round movement is applied.

### 10. Several abilities are too broad or too automatic for the stated design

Relevant text: DesignGoals lines 258-286; BaseRules lines 740, 785-786, 796-809, 820, 848-849, 860-862, 872-874, 879-886.

The ability design goals warn against extra actions, automatic success, scene-ending control, broad invisibility/bypass, and large Influence movement. V3 includes many of those exact effects.

Most concerning:

- **Suppressing Fire** forces every enemy in a Zone to either lose their action or become Exposed, with no roll.
- **Inspiring Charge** gives all allies +3 to all rolls for a round; this is a massive stack enabler.
- **Legendary Oration** and **Aura of Dread** impose scene-wide penalties every round or encounter-long.
- **Terror** and **Irrefusable Offer** are scene-ending control with only broad GM immunity language.
- **Turn the Room** reverses V3's core Influence fix by restoring full Margin movement.
- **Broker** moves points automatically and may decide a scene without a roll.
- **Dismantle** and **Bypass** deal `5 + Cunning` Integrity automatically, which can delete Minor hazards and heavily chunk Standard hazards.
- **Trailblazer** auto-succeeds once per scene in favored terrain, which may erase exploration pressure if terrain expertise is broad.
- **Phantom** gives scene-long invisibility, ignores Heat, and ignores Engagement.
- **Ancient Secrets** declares a solution to the current problem once per session, extremely broad for a system trying to preserve challenge procedures.

Smallest fix:

Audit every automatic or scene-wide ability against a shared template:

- Does it require a roll?
- Is it once per scene/session?
- Can it end a scene outright?
- Does it bypass a whole subsystem?
- Does it stack with other large modifiers?
- What are its fictional requirements and immunities?

For most of the above, either require a roll, narrow the target, shorten the duration, or make the effect create an opening rather than solve the obstacle.

### 11. Damage cap and bonus-Wound language is inconsistent

Relevant text: lines 290-297, 307-321, 717, 727, 733, 744, 764, 832, 836-837, 1010.

The core damage rule caps normal hits at 3 Wounds and allows Critical Lethal or specific abilities to raise max to 4. But many abilities use "bonus Wound" language in ways that may bypass or collide with the cap:

- Riposte deals 1 Wound as a Reciprocal Cost. Is it capped? Does armor apply?
- Poison Craft adds 1 Wound at the end of the following round. Can this push total damage from one attack above 4?
- Deathstroke adds +2 bonus Wounds "to a maximum of 4," clear.
- Killshot adds +2 but still max 4, clear.
- Preventive Care ignores "next 1 Wound"; if the next hit deals 3 Wounds, does it prevent 1 or only trigger on a 1-Wound hit?
- Thick Skin says "reduce one incoming Wound by 1," which probably means reduce one incoming hit's Wounds by 1.
- Miracle Worker plus First Aid twice per scene can restore 4 Wounds, almost a full starting character, in-scene if Combat Medic also applies.

Smallest fix:

Define "bonus Wounds" and "separate Wound instances." State whether delayed poison and reciprocal wounds are part of the triggering hit or separate uncapped harm. Rewrite Thick Skin and Preventive Care as "reduce the Wounds from one incoming hit/effect by 1."

## P2: Medium Priority Gaps and Contradictions

### 12. Conditions are unevenly specified

Relevant text: lines 192-198, 299-305, 363-371, 422-428, 519-525, 1038-1049.

Problems:

- Grappled is a condition in Quick Reference but not in the Combat Conditions table.
- Exposed says "next contested roll," so it may not apply against asymmetric DC 11 attacks.
- Prone applies when "targeted by an attack," but not necessarily to grapples, shove-like actions, or disengage rolls.
- Disarmed says weapon lost, but does not define where it goes, whether retrieval provokes risk, or how it works with shields/foci/tools.
- Discredited "can't press your current argument" is too fictional without examples of mechanical impact.
- Depleted says "can't attempt same task type," but task type is undefined.
- Minor Action recovery is unclear outside round-based scenes.

Smallest fix:

Add a condition glossary with mechanical examples and specify whether each condition affects attacks, defenses, saves, fixed DC rolls, and non-combat actions.

### 13. Death, stabilization, and healing have missing state transitions

Relevant text: lines 169-178, 188-190, 722, 831-837, 1051-1060.

Unanswered:

- If a character is Downed during simultaneous resolution, do they make a Death Save at the start of the next round or immediately?
- When stabilized, are success counts cleared? Failure count explicitly persists after further damage, but successes are not mentioned.
- Can First Aid heal a Downed but not stabilized character, or must stabilization happen first?
- Does healing from 0 Wounds restore consciousness immediately?
- Can Resuscitate revive someone whose body is inaccessible or destroyed?
- Can Unbreakable be used if the user has exactly 1 Resolve and spending it would Shatter them?

Smallest fix:

Create a Downed state sequence: downed at resolution, death saves start next round, stabilization clears successes but not failures, any Wound healing from 0 stabilizes and wakes the target unless stated otherwise, and death-reversal requires access to the body.

### 14. Domains are not playable without GM invention

Relevant text: lines 607-690, 914-916, 1136-1140.

Domain play has an attractive skeleton, but it is not a complete subsystem.

Missing:

- Domain creation rules.
- Domain starting Treasury.
- Sovereignty maximum and recovery limits.
- Stability recovery limits.
- Whether rival Domains also get two actions.
- How simultaneous opposing Domain actions pair off.
- Whether Domain damage uses armor or any mitigation.
- What "Domain's Attribute + rolling player's personal Skill" means for each action.
- What personal skills are valid for Campaign, Fortify, Espionage, Develop, Inspire, etc.
- What happens when Bankrupt and Broken occur at the same time.
- How long Domain Conditions last if ignored.

The "held status quo" paragraph is a good design note, but it also masks the lack of decisive procedures.

Smallest fix:

Add a one-page Domain procedure:

- Create Domain: distribute X points among War/State/Unity, set Stability 5, Sovereignty 10 + Unity, Treasury d8.
- Each active Domain takes two actions.
- Declare all actions, pair direct conflicts, resolve unopposed actions vs DC.
- Define valid personal skills per action.
- Add recovery caps and maximums.

### 15. Vessels are an overlay, not a usable rule

Relevant text: lines 373-381, 590-592.

Vessels replace attributes and have Wounds, but the rules do not give:

- example vessel attributes,
- repair rules,
- movement/range rules,
- collision/ram damage,
- mounted weapon damage,
- crew size effects,
- what happens to passengers when a vessel hits 0 Wounds.

That is acceptable if Vessels are intentionally optional, but the text presents them as a working module.

Smallest fix:

Either cut to a short optional sidebar or add three example vessels and a 0-Wound consequence rule.

### 16. Advancement has no long-term containment

Relevant text: lines 239-265, 1110-1120.

There is no cap on Specialization tiers. That means a long campaign eventually lets a character buy every ability in a skill and continue indefinitely. Since many abilities are broad automatic effects, this becomes vertical power through option accumulation even though the design goal says horizontal progression.

Also, "abandoning loses the milestone pick" is harsh bookkeeping. A player can make a bad training declaration and lose advancement entirely.

Smallest fix:

Cap Specialization at III per skill in the base rules, or require custom campaign-tier permission beyond III. If abandoning training matters, let the player bank the milestone but require a new training arc.

### 17. Attribute substitution is too permissive

Relevant text: lines 115, 434, 468, 653.

The text lets players argue for different Attributes if fiction supports it. With only three Attributes, this is dangerous: players will naturally push their best Attribute into many rolls. "Cunning + Assassination" is named as valid, and Might + Intimidation is named as valid. That is good fiction, but the rule needs a cost or limit.

Smallest fix:

Add: "Off-attribute rolls are allowed when the approach genuinely changes the method, but they may change the consequence profile, limit available Critical Benefits, or require a different skill. The GM should reject substitutions that merely re-label the same action."

### 18. Equipment has terminology and scaling problems

Relevant text: lines 324-350, 861, 1019-1036, 1214.

Masterwork says upgrade armor one tier "Light -> Standard, Standard -> Heavy," but armor uses Light/Medium/Heavy, not Standard. Weapon and armor quality also stack with base tier, so Fine Heavy Armor gives Armor 4 and Unbreakable Formation can push allies to Armor 5. With minimum 1 damage, armor cannot create invulnerability, but it sharply changes Wound breakpoints.

Smallest fix:

Fix terminology to Light -> Medium -> Heavy. Clarify whether Masterwork can create Heavy+ or Quality-equivalent gear, and whether temporary armor upgrades stack with Quality and Formation.

## P3: Editorial/Usability Issues

### 19. The V3 preface claims "three small changes" but lists more than three

Relevant text: lines 11-20.

It says Influence Tracker gets "three small changes, plus matching updates to two abilities," then lists five bullets. This is minor but sloppy in a version note that asks the reader to trust the revision history.

### 20. The quick reference omits or compresses rules that need precision

Relevant text: lines 966-1239.

The Quick Reference is useful but sometimes changes meaning:

- Steel Curtain quick ref says "roll separately vs. each," while full text says resolve with Focus Fire procedure.
- Domain critical benefits are not included in the critical benefit table.
- Saves are still not defined.
- Hazard values repeat the questionable table.
- Conditions omit edge cases.

Quick references should not introduce alternate phrasing for sensitive procedures.

### 21. Several abilities use setting-force language that can hijack GM authority

Relevant text: lines 805, 808, 849, 872-874, 884-885.

Binding Terms, Irrefusable Offer, Predator's Sense, Forbidden Knowledge, Ancient Secrets, Phantom, and Perfect Disguise all contain absolute language. Absolute language is sometimes fine for high-power games, but this ruleset is setting-agnostic and says abilities should be bounded. These need dials for genre and target importance.

Smallest fix:

Use "against ordinary opposition" language and include stronger contest procedures for major NPCs, supernatural protections, or scene-defining mysteries.

## Highest-Value Revision Plan

Do not start by rebalancing every number. First stabilize procedure.

1. Rewrite critical/tie/fixed-DC/save procedures.
2. Add a global modifier stacking rule.
3. Rebuild Hazard table from expected contributors and expected rounds.
4. Add complete Focus Fire and Influence step procedures.
5. Run an ability audit for automatic, scene-wide, and subsystem-bypass effects.
6. Add missing state transitions for Downed, conditions, exploration rounds, Domains, and Vessels.

## Suggested Patch Targets

Minimal sections to add or rewrite:

- Core Rules: "Roll Priority and Edge Cases"
- Core Rules: "Fixed DC Outcomes"
- Core Rules: "Saves"
- Core Rules: "Modifier Stacking"
- Conditions: expanded condition glossary
- Combat: Focus Fire step procedure
- Social: Influence declaration and simultaneous threshold procedure
- Exploration: Complex Hazard rounds and recalibrated Integrity table
- Domains: Domain creation and turn pairing
- Abilities: automatic-effect audit and stacking cleanup

## Bottom Line

V3's core is worth preserving, but it is currently overconfident about being unified. The draft says "one mechanic everywhere," while many of the most important situations require unwritten local rulings. That is the main hostile-editor verdict: not that the engine is bad, but that it repeatedly spends clarity it has not yet earned.

The fastest path to a stronger V4 is not more content. It is procedural hardening: define the edge cases, cap the bonus economy, calibrate hazards, and cut or constrain the abilities that bypass the very subsystems the game is trying to showcase.
