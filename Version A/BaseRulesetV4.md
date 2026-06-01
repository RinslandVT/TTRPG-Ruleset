# Ortocorda Engine
*A setting agnostic 3D6 based tabletop roleplaying system*

**Version 3.** Identical to V2 except for two group-resolution systems that solo simulation
showed collapsing far faster than intended — the **Influence Tracker** (Part Four) and the
**Hazard** rules (Part Five). Both broke the same way: many contributors each dealt their
*full* Margin to one shared pool, so a serious obstacle or debate ended in one or two rounds.

**Influence Tracker.** Group arguments ended in about two rounds whenever two or more
characters pushed the same side, and speaking *order* quietly decided close three-way scenes.
V3 fixes both with four small changes, plus matching updates to two abilities:

- **Movement is halved.** A win moves *half* your Margin of Success (rounded up), not the full
  Margin — so the meter fills at a sustainable pace.
- **One voice per faction.** Only a faction's lead speaker moves the meter each round; allies
  Assist instead of stacking. Numbers of speakers no longer set the pace.
- **The round resolves all at once,** measured against the standings at the start of the round,
  so who speaks first never matters (this is what the Social round structure already intends).
- **Victory threshold** is 16 for a two-faction debate, lowered by 2 per added faction (14 for three, 12 for four).
- **Turn the Room** (Rhetoric) and **Broker** (Negotiation) are re-tuned to the new movement.

**Hazards.** A full party overcame a Standard Hazard in a single round. V3 fixes the pacing
*without* benching anyone — exploration should engage the whole party each round, like combat:

- **Integrity damage is halved.** A success deals *half* your Margin (rounded up), so a strong
  party can't delete the pool in one round — but everyone still rolls, and the specialist still
  leads (a bigger Margin deals more). **No cap on contributors.**
- **Integrity is sized to last,** about 6 per contributing character for a routine obstacle,
  scaling with party size. Dangerous/worsening Hazards need less (their difficulty extends the
  scene on its own), so the higher tiers list lower Integrity than Standard — this is by design.

Every other rule is mechanically unchanged from V2; two sections gain clarifying guidance with
no new mechanics. **Combat:** the Focus Fire *Fast Variant* (already in the rules) is now
**recommended as the default once three or more attackers gang up on one target** — it resolves
swarm fights in the same number of rounds but stops a focused character from being deleted in a
single round. **Domains:** a held status quo (a conflict that ends with neither Domain collapsed)
is called out as a legitimate, intended outcome, not a failure to resolve. The Social Duel is
untouched.

---

## Table of Contents

1. [Part One: Core Rules](#part-one-core-rules) — The universal mechanics
2. [Part Two: Character Creation & Advancement](#part-two-character-creation--advancement) — Building characters and the Skill Progression system
3. [Part Three: Combat](#part-three-combat) — Physical conflict: flow, damage, equipment, zones, grappling, enemies
4. [Part Four: Social](#part-four-social) — Arguments, negotiations, and influence: duels, Leverage, Influence Tracker
5. [Part Five: Exploration](#part-five-exploration) — Travel, survival, and discovery: Supply Die, Hazards, Heat
6. [Part Six: Domains](#part-six-domains) — Kingdoms, factions, and large-scale play: Domain Turns, Treasury, conflict
7. [Abilities Compendium](#abilities-compendium) — Full descriptions of all template Abilities, organized by skill
8. [Appendix: Quick Reference](#appendix-quick-reference) — Every table, formula, and number you need at the table

---

## Part One: Core Rules

*These rules apply everywhere — Combat, Social, and Exploration alike.*

### The Core Mechanic

**The Rule of Three** governs every action.

When an outcome is uncertain, roll three six-sided dice (3d6).

**The Resolution Formula:** `3d6 + Attribute + Skill vs. Opposition`

Every roll is an opposed roll. When you act against another character, both sides roll and the higher total wins. When you act against the environment — be it picking a lock, crossing a river, treating a wound — the obstacle has a fixed **Difficulty Class (DC)** that represents its "roll." The DC doesn't change; it is the obstacle's permanent, passive resistance.

- **Margin of Success (MoS):** The difference between the winner's total and the loser's total. The winner is whoever rolled higher… whether that's you, your opponent, or the obstacle's DC.

### Winning and Losing

There is only one resolution mechanic: the winner applies their tier of success against the loser.

When you beat your opposition, you apply your tier of success. When your opposition beats you — whether that's an enemy combatant, a rival diplomat, or a locked door — they apply their tier of success against you. The milder the opposition's victory, the softer the consequence: a lock that beats you by 1–2 (its Success with Cost) holds firm but leaves you a slim opening to try again; a clean win by 3+ (Standard Success) holds firm and costs you the attempt, and on a decisive loss the GM may have it jam your picks and trip the alarm. The GM interprets the obstacle's "victory" in whatever way makes fictional sense — see **Fixed DC Outcomes** for the full table.

Ties go to the defender or the status quo. If you're trying to change the situation and you tie, nothing changes. If neither side is clearly the aggressor, both efforts stall and the moment resets. A tie produces no success tier and no tier benefit. The situation remains unchanged unless a specific ability says otherwise.

### Three Tiers of Success

Every contested roll that is not a tie produces a winner. The winner's margin determines the severity of their victory. These tiers apply to whoever wins — player or opposition, character or obstacle.

**Critical Success:** The winner rolled a natural 16–18 on the dice (before modifiers). A decisive, overwhelming victory. The winner chooses one Critical Benefit (see pillar-specific sections for options). High MoS still matters through damage, Resolve damage, Integrity damage, Influence movement, Domain effects, and fiction, but it does not create a Critical Success.

**Standard Success:** The winner beat the opposition by an MoS of 3 or more. A clean victory with no complications for either side.

**Success with Cost:** The winner beat the opposition by an MoS of only 1–2. The winner achieves their goal, but the exchange is messy and the GM introduces a Reciprocal Cost appropriate to the pillar (see pillar-specific sections).

### Resolving a Roll

Compare totals: the higher total wins and applies its tier of success against the loser. Ties go to the defender or the status quo — no tier, no benefit, nothing changes.

There is no "critical failure." A bad roll simply loses, and the severity of that loss is set by the *winner's* margin: lose by 1–2 and the winner scores a Success with Cost against you; lose by 3+ and they score a Standard Success; and if they rolled a natural 16–18, a Critical Success. The dice swing in your favor through the natural 16–18 Critical Success, but they never betray you with an automatic disaster — competence is never erased by a single low roll. (The one exception is the **Strain** on high-power abilities, which carries its own backlash; see The Strain.)

**Edge case — both sides roll a natural 16–18.** Only the winner (higher total) benefits; the loser's natural 16–18 has no mechanical effect. Sometimes legends clash and one still falls.

### Fixed DC Outcomes

When the opposition is a fixed DC rather than another roller, the unified tiers still apply — the obstacle simply can't roll its own naturals. Read the result from the acting character's side using this table. The milder the loss, the softer the consequence, so a near miss never punishes harder than a decisive one.

| Result | Outcome |
|--------|---------|
| Win by 3+ (Standard Success) | Full success, no complication. |
| Win by 1–2 (Success with Cost) | Success, but the GM applies a Reciprocal Cost. |
| Tie | No progress; the situation holds as it was. |
| Lose by 1–2 | Failure with a soft complication — no progress, but a slim opening remains (you may try again, at a cost or under pressure). |
| Lose by 3+ | Failure with a hard stop or lost opportunity — the approach is closed off for now. The GM may attach a hard consequence on a decisive loss (the lock jams and the alarm trips, the rope snaps, the poison surges). |
| Natural 16–18 and you win | Critical Success: choose a Critical Benefit as normal. |

A fixed DC never rolls naturals of its own; only the acting character's natural 16–18 can trigger a Critical Success.

### Saves

A **Save** is a defensive roll a character makes to resist an imposed effect — a blow that knocks the wind out (Might Save), a wave of terror (Presence Save), or the body's fight to survive (Death Save).

- **Formula:** `3d6 + Attribute vs. DC`. A Save adds **no Skill** unless a specific rule says otherwise.
- **Wound penalties apply** (Injured –1, Critical –2), as on any roll.
- **Success:** you succeed if your total **meets or beats** the DC. A Save is a defensive roll, so ties favor the saver.
- **Naturals:** a natural 16–18 is an automatic success. A low roll has no special effect — it simply fails if it doesn't meet the DC. **Death Saves use their own listed natural results instead** (see Vitality).
- **Timing:** a Save is a reaction to its trigger and does **not** cost an Action or Minor Action unless a rule says so.

Saves do not generate Critical Benefits or success tiers — they simply succeed or fail — because they measure endurance against a threshold, not a contest for advantage.

### Attributes

Three Attributes define every character. Range: **0 to +5**.

| Attribute | Governs | Pillar |
|-----------|---------|--------|
| Might | Physical power, melee combat, endurance | Combat |
| Cunning | Logic, stealth, perception, tech, investigation | Exploration |
| Presence | Willpower, leadership, persuasion, social standing | Social |

**Attribute Scale:** Untrained +0 | Novice +1 | Competent +2 | Professional +3 | Heroic +4 | Legendary +5

### Skills

If you are trained in a skill, you add **+2** to the roll. Apprentice-level skills (learned through advancement) add **+1** instead. If you do not have a Skill, you may still attempt appropriate actions at +0 unless the GM rules the task requires specialized training.

Skills represent deliberate, sustained training — a career, a discipline, or years of hard-won experience. Picking a skill is a statement about who your character has been.

Each skill has a default Attribute listed in parentheses. As a general rule, Combat skills default to Might, Social skills default to Presence, and Exploration skills default to Cunning. However, players may argue for a different Attribute if the fiction supports it. A character using Intimidation through sheer physical menace might roll Might + Intimidation instead of the default Presence. A character setting up an ambush using careful planning might roll Cunning + Assassination instead of Might. The GM always has final say.

**Off-attribute rolls have a cost.** An off-attribute roll is allowed when the approach *genuinely changes the method* — but the GM should reject a substitution that merely re-labels the same action to reach a better Attribute. When the method changes, so may the consequences: an off-attribute approach can carry a different risk profile, limit which Critical Benefits are available, or take longer. With only three Attributes, the test is always "is this a different way of doing it, or the same thing wearing a different number?"

#### Combat Skills (Might)

- **Brawl:** Unarmed fighting, grappling, improvised weapons. Tavern brawlers, pit fighters, street survivors.
- **Swordsmanship:** Bladed melee weapons — swords, axes, spears, polearms. Military service, fencing schools, martial traditions.
- **Marksmanship:** Ranged weapons — bows, crossbows, firearms, slings. Trained hunters, soldiers, sharpshooters.
- **Tactics:** Battlefield reading, ally coordination, positioning. Officers, mercenary captains, war scholars.
- **Assassination:** Striking from concealment, exploiting vulnerabilities, poison craft. Trained killers, intelligence operatives.

#### Social Skills (Presence)

- **Rhetoric:** Persuasive speech and writing. Lawyers, politicians, clergy, academics.
- **Intimidation:** Application of fear and pressure. Enforcers, interrogators, warlords.
- **Negotiation:** Finding leverage, structuring deals. Merchants, diplomats, guild brokers.
- **Command:** Getting people to follow orders under pressure. Military leaders, ship captains, foremen.

#### Exploration Skills (Cunning)

- **Medicine:** Treating wounds, diagnosing illness, preparing remedies. Field surgeons, apothecaries, healers.
- **Fieldcraft:** Navigating wilderness, tracking, foraging, survival. Scouts, rangers, trappers, nomads.
- **Engineering:** Building, breaking, and understanding structures and devices. Siege engineers, locksmiths, shipwrights.
- **Lore:** Accumulated knowledge — history, languages, religion, natural philosophy. Scholars, archivists, sages.
- **Infiltration:** Moving unseen, bypassing security, tailing marks, smuggling. Spies, thieves, smugglers.

### Actions & Economy

Each round, every character gets one **Action** and one **Minor Action**.

| Type | Cost | Examples |
|------|------|---------|
| Action | 1 per round | Attack, use an Ability, skill check, move a Zone, disengage, Defend, aid an ally |
| Minor Action | 1 per round | Draw/stow weapon, open a door, stand from Prone, recover from a Condition |
| Free Action | Unlimited | Brief speech (a sentence or two), drop an item, observe surroundings |

You may trade down: spend your Action as a second Minor Action. You may not trade up.

**Scenes:** A scene is one continuous encounter or situation — be it a single combat, a social encounter, one Leg of exploration, or any other discrete narrative unit. When the situation changes (combat ends, the party moves to a new Leg, a social encounter concludes), a new scene begins. Abilities and effects marked "once per scene" reset at each new scene.

**Aid:** Spend your Action to assist an ally's roll. Describe how you're helping — for example: holding the door while they pick the lock, creating a distraction while they sneak past, backing up their argument with supporting evidence. Your ally gains +2 to their roll. You must be in a position to plausibly help (same Zone in combat, present in the scene for social or exploration). Only one character may Aid a given roll; multiple helpers don't stack.

**Defend:** In combat, spend your Action during Declare Intent to focus on survival. Until the next Declare Intent phase, you gain +3 to opposed rolls when attacked. If you win these rolls, you avoid the attack but deal no damage unless an ability says otherwise.

### Modifiers & Stacking

3d6 produces a tight bell curve, and that curve only stays meaningful if bonuses don't pile up without limit. Three things always apply and are **never capped**: your **Attribute**, your **Skill**, and any **penalties** (wound penalties, a condition on you, or an enemy's own condition reducing *their* roll). Vulnerability should always be dangerous, so penalties are never absorbed by a cap.

Everything else — the temporary, in-the-moment bonuses that abilities, the Aid action, coordination, Momentum, and favorable positioning grant — is a **situational bonus**, governed by two limits:

- **The +5 cap.** A single roll can gain at most **+5 total** from situational bonuses. Attribute, Skill, and equipment Quality (a Superior or Legendary weapon's +1, a shield's +1) are intrinsic, not situational, and do not count against the cap.
- **One coordination bonus per roll.** Bonuses that represent allies helping or directing you — Aid (and upgrades like Tactical Directive), Exploit Weakness, Coordinated Assault, Inspiring Charge, Battle Plan, Rousing Speech — are **coordination bonuses**, and only the single largest one applies to a given roll. A character can be helped, not swarmed with help.

Self-generated bonuses (Momentum, Ambush, Steady Aim) and an enemy's condition penalty are not coordination and stack normally, up to the +5 cap.

> **Example:** an attacker under Inspiring Charge (+3), Coordinated Assault (+2), and an ally's Aid (+2) keeps only the largest *coordination* bonus — **+3**. Their own Momentum (+3) would bring situational to +6, so it caps at **+5**. Attribute, Skill, and a Legendary weapon's +1 apply on top, and an Exposed target still rolls its own defense at −3.

### Vitality

**Wounds (5 Boxes):** Represent physical integrity. Normal characters have 5 Wounds. Mooks have 2–3 Wounds, Rivals have 5 Wounds, tough characters or advanced PCs have 6–7 Wounds, and Bosses have 8–10 Wounds. For characters with more than 5 Wounds, Healthy lasts until they have 2 Wounds remaining; Injured begins at 2 Wounds, Critical at 1 Wound, and Downed at 0.

| Status | Boxes Left | Effect |
|--------|-----------|--------|
| Healthy | 3–5 | None |
| Injured | 2 | -1 to all rolls |
| Critical | 1 | -2 to all rolls |
| Downed | 0 | Unconscious and dying. Begin Death Saves. |

**Death Saves:** A Downed character makes a DC 11 Might Save at the start of each round. Track successes and failures separately.

- Three failures: You die.
- Three successes: You stabilize — unconscious but no longer dying. You remain at 0 Wounds until healed.
- Natural 16–18: You stabilize and regain 1 Wound immediately. You regain consciousness and may act next round. This is the dramatic "not yet" moment.
- Natural 3–5: Counts as two failures instead of one.

An ally can attempt to stabilize a Downed character by spending their Action on a Cunning + Medicine check (DC 14). On a success, the dying character stabilizes immediately. On a failure, the death save count is unchanged.

**Downed — the state sequence.** Resolve a dying character in this order:

1. **Going Downed.** A character reduced to 0 Wounds is Downed when the damage resolves. Because combat is simultaneous, they still complete any action already declared this round (see Combat Flow). Their first Death Save comes at the **start of the next round**.
2. **Stabilizing.** Reaching three successes, or an ally's stabilize check (above), ends the dying: the character is unconscious at 0 Wounds but no longer rolling. **Stabilizing clears accumulated successes but not failures** — a stabilized character who takes further damage goes Downed again with their previous failure count intact, so repeated brushes with death grow more dangerous.
3. **Healing above 0.** *Any* Wound healing applied to a Downed or stabilized character (First Aid, a Tier 2 heal, the natural 16–18 Death Save result) brings them above 0, which **restores consciousness and fully clears the Death Save track** — both successes and failures — unless an ability states otherwise (Resuscitate revives with two failures already marked). They act normally from their new Wound total. You may heal a Downed character directly; stabilizing first is not required.
4. **Death and its reversal.** Three failures means death. Reversing death (e.g., Resuscitate) requires **access to the body**; a body that has been destroyed, consumed, or rendered unreachable cannot be revived.

**Resolve (10 + Presence):** Mental fortitude and fuel for extraordinary Abilities.

- **Shattered (0 Resolve):** You must yield in social debates. You cannot use Tier 2 or Specialization Abilities. All Presence rolls are made at a -3 penalty.

### Health & Recovery

| Method | Effect | Supply Die Roll? |
|--------|--------|----------------|
| First Aid *(Cunning + Medicine, DC 14)* | Heal 1 Wound. Once per scene. | No |
| Short Rest *(1 Hour)* | Roll Supply Die; on 3+, heal 1 Wound. Recover 1d6 Resolve. | Yes (Shrink applies) |
| Long Rest *(8 Hours, safe location)* | Heal 3 Wounds. Restore Resolve to maximum. | Yes (Shrink applies) |

### Conditions

Conditions represent setbacks that hinder a character until they spend effort to recover. Each pillar has its own set of three conditions, detailed in its respective section.

**Duration:** Exposed clears automatically after it applies to one contested roll. All other conditions persist until the character spends a Minor Action to recover.

**Stacking:** A character can be affected by multiple different conditions simultaneously (e.g., Prone and Disarmed). The same condition does not stack with itself.

**Reading the conditions.** A few clarifications cover every pillar:

- **How "-3" penalties apply.** A condition that reads "-3 to your next contested roll" (or "-3 to your next [pillar] roll") applies to the next roll of that kind you make — an attack, a defense, a contested roll, or a check against a DC. Because penalties are never capped (see Modifiers & Stacking), the same penalty also lowers your **Passive Defense** if an attacker reaches you before you act. Exposed clears as soon as it applies once, to whichever roll or defense comes first.
- **Conditions on an enemy.** When you inflict a penalty condition on a foe, it reduces *their* roll (or Passive Defense) — it is never added to yours.
- **Prone and grapples.** A grapple, shove, or similar maneuver counts as an attack for conditions that trigger "when targeted by an attack."
- **"Same task type" (Depleted).** A task type is the approach whose gear broke — climbing, lockpicking, ranged fire, navigation, and so on. While Depleted you can't retry *that* approach until you improvise (a Minor Action) or find another angle; you may still act in other ways.
- **Disarmed.** Your weapon lands within reach (the GM says where, usually your Zone); retrieving it or drawing a backup is a Minor Action. If an enemy seizes it (see Bind), you must take it back by force. Shields, tools, and foci follow the same rule when an effect knocks them away.
- **Discredited.** You can't advance the specific argument that was holed — and so can't deal Resolve damage with that line — until you reframe (a Minor Action) onto a different angle. Other arguments remain open.

### The Strain

Some abilities — namely those gained at the Master tier and beyond — are extraordinary enough to demand a cost. These abilities are fueled by the **Strain**: the physical, mental, or spiritual toll of pushing beyond normal limits.

- **Cost:** 1 Resolve per use.
- **Double 1s (Backlash):** The ability fires but feedback hits you. Take 1 Wound. The nature of the backlash depends on the pillar (see pillar-specific Strain sections).
- **Triple 1s (Catastrophe):** Total failure. The ability does not work. Take 2 Wounds. Something goes badly wrong in the fiction, shaped by pillar context.

**Tier 1 Abilities** (gained at Expert) do not cost Resolve or risk Backlash. They represent enhanced competence — impressive but natural extensions of deep training.

**Tier 2 Abilities** (gained at Master) and all Specialization Abilities cost 1 Resolve and carry the full Strain risk. They represent extraordinary feats that push beyond normal human limits. Whether that manifests as magic, superhuman skill, advanced technology, or something else depends on the setting. In low-power settings, the GM may rule that Tier 2 Abilities are simply peak human performance and waive the Strain cost.

If a Tier 2 or Specialization Ability does not require a roll, it still costs 1 Resolve but does not trigger Backlash or Catastrophe unless the ability specifically says otherwise.

---

## Part Two: Character Creation & Advancement

*Read this section during Session Zero. Reference the Ability lists during advancement.*

### Creating a Character

**Step 1: Attributes**
- Distribute 5 points among Might, Cunning, and Presence.
- No Attribute may start above +3.

**Step 2: Skills**
- Choose 4 trained Skills from the Combat, Social, and Exploration skill lists (or setting-specific alternatives provided by the GM). You may distribute them across pillars however you wish. Each trained Skill starts at the Trained tier (+2 bonus).

**Step 3: Vitality and Resolve**
- Wounds: 5 Boxes (fixed for all starting characters).
- Resolve: 10 + Presence.

**Step 4: Equipment**
- Choose your starting gear based on your setting and character concept. As a default, a starting character gets one Standard Weapon or two Light Weapons, one set of Light or Medium Armor, and a basic adventuring kit.

**Step 5: Concept & Abilities**
- Work with your GM to define your character's background. In settings where characters begin with greater experience, the GM may allow one or more starting skills at Expert tier, granting access to a Tier 1 Ability from the start. This is a setting decision, not the default — standard starting characters have no Abilities.

### Advancement

After each significant arc or milestone (as determined by the GM), characters may choose one of the following:

- Increase one Attribute by +1 (maximum +5).
- **Skill development:** Either advance an existing Skill one tier, or begin learning a new Skill at Apprentice tier. Both options count as skill development and are governed by the one-at-a-time rule (see Skill Progression).
- Gain +1 Wound Box (maximum 7).

### Skill Progression

Skills grow through tiers. The numerical bonus caps at +2 (Trained), and advancement beyond that grants Abilities rather than higher numbers. Each tier beyond Apprentice requires a milestone pick and the completion of a significant in-fiction training arc. Tier 2 Abilities usually cost Strain.

| Tier | Bonus | Benefit |
|------|-------|---------|
| Apprentice | +1 | Basic competence. You can attempt tasks but you're unreliable. |
| Trained | +2 | Full professional skill. Bonus caps here. |
| Expert | +2 | Gain one Tier 1 Ability for this skill. No Strain cost. |
| Master | +2 | Gain one Tier 2 Ability for this skill. Costs 1 Resolve (Strain). |
| Specialization I | +2 | Gain one additional Ability (Tier 1 or Tier 2). |
| Specialization II | +2 | Gain one additional Ability (Tier 1 or Tier 2). |
| Specialization III | +2 | A further Ability. **III is the default ceiling per skill;** going beyond it requires GM or campaign-tier permission. |

**Training Arcs:** Every tier beyond Apprentice requires a significant in-fiction training arc — be it a quest, a period of study, a trial, or a meaningful experience. The GM decides when this requirement is met. Simply waiting for the next milestone is not enough; the training must happen in play.

**One at a Time:** A character may only have one skill in active training at any given time. You cannot begin advancing a second skill until you've completed or abandoned the current one. Abandoning training **banks the milestone** rather than losing it, but resuming (here or on a different skill) requires a fresh in-fiction training arc.

**Choosing Abilities:** When you reach Expert, Master, or a Specialization tier, choose one Ability from the template list for that skill (see the Abilities Compendium later in this document), an Ability from a Setting Document, or work with the GM to create a custom Ability. At Specialization tiers, you may choose from either the Tier 1 or Tier 2 list — filling out your toolkit with reliable options or adding more powerful Strain-costing abilities.

---

## Part Three: Combat

*Rules for physical conflict, from barroom brawls to pitched battles.*

### Combat Flow

Combat is simultaneous. Each round follows this sequence:

1. **Declare Intent:** All combatants choose or state intent before dice are rolled. For maximum fairness, players and GM may write or lock intents secretly, then reveal simultaneously. **Open Table Variant:** The GM declares NPC intents first, then players declare PC intents. Defend and Disengage are declared here.
2. **Pair Off:** The GM matches opposing intents. If two characters target each other, they make an opposed roll. If a character targets someone who is doing something else (attacking a different target, moving, using a power), the acting character rolls against the target's **Passive Defense** (see Asymmetric Intents) unless that target declared Defend. When multiple attackers target the same defender, resolve it with **Focus Fire** (see below).
3. **Roll:** All participants roll simultaneously.
4. **Resolve:** Apply all results at the same time. Damage, conditions, and movement all take effect together. A character who is Downed or killed this round still completes their declared action — their strike was already in motion. This is simultaneous combat; there are no "dead before they act" situations.

**Asymmetric Intents:** When one character attacks and their target has declared a non-combat action (moving, using a power, aiding an ally), the target isn't actively defending, so the attacker rolls against the target's **Passive Defense** rather than making an opposed roll.

**Passive Defense = 11 + the target's Attribute** (usually Might against a physical attack, or Cunning to evade a ranged shot where the fiction fits), minus any wound penalty and any condition penalties that would apply to a defense roll. No Skill is added — the target is distracted, not parrying. This generalizes the old flat DC 11: an unremarkable target is still 11, so catching a foe off-guard stays reliable, but a Legendary warrior (Passive Defense 16) is never as easy to blindside as a bystander.

If the attacker beats the Passive Defense, they apply their tier of success; if they don't, they whiff. The target deals no damage back — they were doing something else. When several attackers focus a distracted target, each simply rolls against the same Passive Defense value; no defense roll is made and Focus Fire isn't needed.

**Exception — defensive or evasive actions.** If the target's declared action is itself about avoiding harm (Defend, or a power whose purpose is dodging, warding, or evasion), they make a normal active defense roll instead of using Passive Defense.

**Focus Fire:** When multiple attackers target the same defender, use one of two procedures. **Per-Attacker (default for small fights):** the defender rolls a fresh defense against each attacker — the most granular procedure, fine when only one or two foes converge. **Fast Variant (recommended once three or more attackers gang up on one target):** the defender rolls *once* against all attackers. The Fast Variant is not merely less rolling — against a crowd it is also **gentler at no cost to pacing**: a focus-fired character can be ground down but not *deleted in a single round*, while big fights still resolve in the same number of rounds. Use it as the default for swarm fights; reserve the per-attacker rolls for small, dramatic exchanges.

**Fast Variant — step procedure:**

1. **One defense roll.** The defender makes a single roll using every modifier that applies to them broadly: Defend (+3 if declared), shield (+1), wound penalties, and any condition on them (Prone, Exposed, Grappled). This total stands against all attackers.
2. **Each attacker rolls separately** with their own modifiers (Attribute + Skill + situational bonuses, capped at +5; range penalties for ranged attackers). Compare each attacker's total to the defender's single total. An attacker **hits** only if their total beats it; a tie or lower misses. Each hit's MoS is its total minus the defender's total.
3. **One hit lands in full.** Of all hits, calculate Wounds normally (`Weapon Base + MoS − Armor`) and apply only the **single highest Wound result** in full, with its riders (Lethal, Deathstroke, Poison Craft, a chosen Critical Benefit, etc.).
4. **Every other hit deals exactly 1 Wound.** Additional hits cannot add bonus Wounds and do not scale with MoS. A secondary attacker who rolled a **natural 16–18** may instead apply **one non-damage Critical Benefit** (a single condition) on top of their 1 Wound — a brilliant blow still tells, but it can't pile on damage.
5. **Reciprocal Cost applies once.** If the full-damage hit was a Success with Cost (its MoS was 1–2), the GM applies one Reciprocal Cost for that exchange. Secondary 1-Wound hits don't each generate their own costs unless the GM wants extra chaos.
6. **A clean defense.** If the defender rolled a natural 16–18, they cleanly avoid every attacker they beat and may apply one non-damage Critical Benefit against a single attacker of their choice that they beat.

**Mixed conditions (melee + ranged, cover):** Group attackers who share the defender's relevant situation and run one defense roll per group. If a subset faces materially different conditions — say the defender has cover against ranged attackers but is in melee with the rest — resolve those as a separate Focus Fire group with their own comparison, rather than forcing one roll to mean different things.

**Defend:** Spend your Action. Until the next Declare Intent phase, gain +3 to opposed rolls when attacked. If you win these opposed rolls, you avoid the attack but deal no damage unless an ability says otherwise. Defend is declared during Declare Intent, applies against multiple attackers, and is meant to preserve life rather than stall encounters forever.

### Combat Tiers of Success

**Critical Success** *(natural 16–18 only)* — Choose one Critical Benefit:
- **Lethal:** Deal +1 bonus Wound after normal damage calculation. This may raise the hit above the normal 3-Wound cap, to a maximum of 4 Wounds.
- **Tactical:** Inflict a Condition on the target (Exposed, Disarmed, or Prone).
- **Momentum:** Gain +3 to your next roll against this target.

**Standard Success** *(MoS 3+)* — Clean hit, normal damage.

**Success with Cost** *(MoS 1–2)* — You deal damage, but the exchange is messy. Choose one Reciprocal Cost: take 1 Wound from a glancing blow, ricochet, or overextension, OR accept a Combat Condition (Exposed or Prone) as you overcommit or lose your footing.

### Combat Conditions

| Condition | Effect | Recovery |
|-----------|--------|----------|
| Exposed | -3 to your next contested roll (and to your Passive Defense if attacked first) | Auto-clears after 1 roll |
| Prone | -3 to your roll when targeted by an attack (grapples and shoves count); can't move | Minor Action to stand |
| Disarmed | Primary weapon knocked within reach (or seized via Bind) | Minor Action to retrieve or draw backup |
| Grappled | Can't move; can only target the grappler; -2 to all rolls | Action to break free (opposed Might + Brawl) |

### Damage & Wounds

**Damage Formula:** `Weapon Base + MoS - Armor = Total Damage` (minimum 1 on a hit)

Even if armor would reduce damage to 0 or below, a successful hit always deals at least 1 damage. No armor makes you truly invulnerable. This keeps combat moving. Convert Total Damage to Wounds by dividing by 3 and rounding up. A normal hit can deal a maximum of 3 Wounds; Critical Lethal or a specific ability can raise this maximum to 4 Wounds.

**Wound Conversion** (Total Damage ÷ 3, rounded up):

| Total Damage | Wounds Dealt |
|-------------|-------------|
| 1–3 | 1 |
| 4–6 | 2 |
| 7–9 | 3 |
| 10–12 | 4 only if a Critical Benefit or specific ability permits it |

**Bonus Wounds vs. separate Wound instances.** Two different things can add Wounds, and they interact with the cap differently:

- **Bonus Wounds** are added *to the triggering hit* before the cap — Lethal (+1), Deathstroke (+2), Killshot (+2). They are part of that one hit and respect its cap: a normal hit caps at 3 Wounds, and a Critical Lethal or an ability that says so raises the cap to **4**. Bonus Wounds never push a single hit past 4.
- **Separate Wound instances** are their own events, *not* part of the triggering hit, and do not count against its cap. Examples: a delayed poison (Poison Craft, at the end of the following round), reciprocal damage (Riposte, or a Success-with-Cost self-injury), a second target (Cleave), and environmental damage. Each resolves on its own — so a 4-Wound Deathstroke *and* a 1-Wound poison ticking next round are two instances (4, then 1), not a single 5-Wound hit.

**Flat-Wound effects ignore armor.** When an effect states a number of Wounds directly (Riposte's 1 Wound, Poison Craft's 1 Wound, environmental damage), it is applied as written and does **not** run through the damage formula — armor reduces the *Total Damage* of an attack before conversion, so it has nothing to subtract from a stated-Wound effect, unless an ability says otherwise. Likewise, a stated **Wound-reduction** effect (Thick Skin, Preventive Care) reduces the Wounds of one incoming hit or effect directly.

### Equipment

**Weapons**

| Type | Base Damage | Hands | Notes |
|------|------------|-------|-------|
| Light | 2 | One | Can dual-wield (+1 damage) or pair with shield |
| Standard | 3 | One | Can pair with shield |
| Heavy | 4 | Two | Cannot use with shield |

**Armor**

| Type | Armor Value | Examples |
|------|------------|---------|
| Light | 1 | Leather, thick clothing |
| Medium | 2 | Mail, reinforced plate |
| Heavy | 3 | Full plate, barriers |

**Shields:** +1 to your roll when you are the target of an opposed combat roll. Does not apply when you are the attacker. Requires a free hand and can be paired with Light or Standard weapons but not Heavy.

**Equipment Quality:** Most gear is standard issue — functional, unremarkable. Exceptional items found as treasure, commissioned from master craftsmen, or enhanced by setting-appropriate means (enchantment, advanced engineering, rare materials) may have a Quality modifier.

| Quality | Effect | Rarity |
|---------|--------|--------|
| Fine | +1 Base Damage (weapons) or +1 Armor Value (armor) | Uncommon. A master smith's work, a family heirloom. |
| Superior | +1 to the wielder's roll | Rare. The best a mortal craftsman can produce. |
| Legendary | +1 Base Damage AND +1 to the wielder's roll | Unique. Named weapons, artifacts, items of myth. |

Quality modifiers stack with the item's base tier. A Fine Heavy Sword has Base 5; a Legendary Light weapon has Base 3 and +1 to the roll. Quality applies to armor as well — Fine Heavy Armor provides Armor 4. The GM controls the availability of Quality items; starting characters should not have them unless the setting explicitly calls for it.

### Movement & Zones

The environment is divided into abstract Zones.

- **Movement:** Moving between adjacent Zones takes your Action for the round.
- **Range:** Melee occurs within the same Zone. Ranged weapons target adjacent Zones at no penalty, or 2 Zones away at -2. Beyond 2 Zones is out of range. Range and Engagement are checked at declaration. If someone attacks a target who was in range at declaration, the attack resolves even if movement also occurs, unless Disengage or an ability prevents it.
- **Engagement:** If you are in the same Zone as an enemy and fighting, you are Engaged. If you are Engaged and want to leave, you must Disengage; simply declaring movement does not avoid an attack from someone already in melee with you.
- **Zone Size:** Zones are functional spaces, not exact distances. A small encounter usually has 2–3 Zones, a standard encounter 3–5 Zones, and a large battlefield 6+ Zones.

**Disengaging:** To leave an Engaged Zone, you must win a contested roll vs. the enemy. Typically Might + Brawl (forcing your way out) or Cunning + Fieldcraft (slipping away). Success: you move freely. Failure: you remain Engaged and become Exposed.

### Grappling

A grapple is a special attack that restrains an opponent instead of dealing damage. Roll Might + Brawl vs. the target's Might + Brawl (or Might + Swordsmanship, if armed). If you win, the target is Grappled instead of taking damage.

**Grappled Condition:** The target cannot move, cannot attack anyone except you, and takes -2 to all rolls. The grappled character may spend their Action to attempt to break free by rolling Might + Brawl vs. your Might + Brawl. If they win, they escape and the grapple ends. If they lose, they remain Grappled.

You may release a Grappled opponent as a Free Action. While maintaining a grapple, you cannot move or attack other targets, but you may continue to make opposed rolls against the Grappled character each round (dealing normal unarmed damage if you win).

**Multiple Grapplers:** Only one character can grapple a target at a time. Additional allies may attack the Grappled target normally (the target rolls against them at -2).

### Vessels in Combat

Vessels (vehicles, mounts, ships) are an **optional module**. When a mount, vehicle, or ship matters to a scene, run it as an Attribute Overlay for its pilot or rider — not as a separate game.

- **Attribute Replacement:** Vessel Attributes replace your personal Attributes. You still add your own Skills.
- **Structural Wounds:** Vessels have their own Wound track (usually 5–10 boxes).
- **The Crew Hit:** If a vessel takes 3+ Wounds in a single hit, or is hit by a Critical Success, everyone on board must pass a Might Save (DC 11) or take 1 Wound.
- **Supply Capacity:** Larger vessels replace the party Supply Die with their own (e.g., a d20 Supply Die).
- **Crew Actions:** Pilots maneuver, evade, ram, or position the vessel. Gunners or attackers fire mounted or personal weapons. Engineers or medics repair, stabilize, or manage systems. Commanders Aid, coordinate, or rally. Passengers brace, assist, board, or repel boarders. Use the core action economy; this is not a separate vehicle game.
- **Movement & Mounted Weapons:** A vessel moves between Zones as the pilot's Action; the GM may rule a fast vessel covers two Zones or moves and still lets the pilot act. Mounted weapons fire on the normal range bands, using the gunner's Marksmanship with the vessel's listed base damage.
- **Ramming & Collision:** A pilot may ram as an attack — an opposed roll vs. the target's pilot, or its Passive Defense if it isn't evading. On a hit, deal the rammer's **Ram** value in Wounds to the target and trigger a Crew Hit on it; the rammer takes half (rounded up) to its own structure.
- **Repair:** A character aboard may spend an Action on Cunning + Engineering (DC 11) to heal 1 structural Wound; a Long Rest in a safe berth or dock restores 3, as for a character.
- **Disabled (0 Wounds):** A vessel at 0 structural Wounds is **disabled**, not automatically destroyed — it stops, founders, or crashes. Everyone aboard makes a Might Save (DC 11) or takes 1 Wound; a sinking, fall, or explosion raises this per the Environmental Damage table. A disabled vessel is out of the scene unless repaired above 0.

**Example Vessels** (Attributes replace the pilot's; the pilot adds their own Skill):

| Vessel | Might | Cunning | Presence | Wounds | Ram | Notes |
|--------|------:|--------:|---------:|-------:|----:|-------|
| Riding mount | +2 | +1 | +0 | 5 | 1 | Fast; one rider |
| War-horse / heavy mount | +3 | +0 | +1 | 6 | 2 | Trained for battle |
| Cart / wagon | +1 | +0 | +0 | 6 | 1 | Carries cargo; d12 Supply |
| Sailing ship | +2 | +2 | +1 | 10 | 3 | Large crew; d20 Supply |
| War galley / gunboat | +3 | +1 | +1 | 10 | 4 | Mounted weapons; d20 Supply |

These are starting points; the GM sizes Wounds and Attributes to the fiction.

### The Strain in Combat

When Tier 2 or Specialization Abilities are used in combat, the backlash manifests physically and immediately.

- **Backlash (Double 1s):** The power fires, but the feedback is violent — a spell detonates in your hand, a tech device overloads, a psychic lance reverberates through your skull. You take 1 Wound.
- **Catastrophe (Triple 1s):** The power fails completely and turns on you. You take 2 Wounds, the intended effect does not occur, and the GM may impose a Combat Condition.

---

## Part Four: Social

*Rules for arguments, negotiations, interrogations, and the court of public opinion.*

Social encounters are combat with words. The structure is the same: simultaneous declaration, opposed rolls, tiers of success. But the currency is Resolve instead of Wounds, and the weapons are arguments instead of swords. Nobody gets physically hurt (unless the argument breaks down into actual violence, at which point you switch to Combat rules).

### Social Flow

Social encounters are simultaneous, just like combat. Each round follows this sequence:

1. **Declare Intent:** Everyone involved chooses or states intent before dice are rolled. For maximum fairness, players and GM may write or lock intents secretly, then reveal simultaneously. **Open Table Variant:** The GM declares NPC intents first, then players declare PC intents. ("I'm arguing that the treaty is unjust." "I'm trying to undermine his credibility." "I'm appealing to the crowd's self-interest.")
2. **Pair Off:** The GM determines the encounter type and matches opposing intents.
   - **Social Duel (1-on-1):** Two characters locked in direct debate, interrogation, or negotiation. Each rolls against the other.
   - **Influence Scene (Group):** Multiple factions competing for the will of an audience. Each speaker rolls against rival speakers or DC 11 if unopposed.
   - **Mixed:** Some characters may be in duels (a private sidebar negotiation) while others work the crowd (Influence Tracker). The GM handles both simultaneously.
3. **Roll:** All participants roll simultaneously.
4. **Resolve:** Apply all results at the same time. Resolve damage, point movement on the Influence Tracker, and conditions all take effect together. A character who is Shattered this round still completes their declared action — their final argument was already in motion.

### Social Tiers of Success

**Critical Success** *(natural 16–18 only)* — Choose one Critical Benefit:
- **Tactical:** Inflict a Social Condition (Exposed, Flustered, or Discredited).
- **Momentum:** Gain +3 to your next roll in this social encounter.
- **Leverage:** Extract useful information, a concession, or a secret beyond the immediate argument. This becomes a piece of Leverage you can invoke in a future social encounter for +2 Resolve damage (see Leverage rules).
- **Press the Point:** Deal +2 additional Resolve damage in a Social Duel.

**Standard Success** *(MoS 3+)* — Point made, argument advanced cleanly.

**Success with Cost** *(MoS 1–2)* — You make your point, but the exchange costs you. You lose Leverage, reveal a secret, make a promise you'd rather not, or the target concedes only partially.

### Social Conditions

| Condition | Effect | Recovery |
|-----------|--------|----------|
| Exposed | -3 to your next contested roll | Auto-clears after 1 roll |
| Flustered | -3 to your next Social roll | Minor Action to compose yourself |
| Discredited | Can't press your current argument | Minor Action to reframe your position |

### Social Duels (1-on-1)

For private interrogations, debates, or negotiations between two individuals.

- **The Roll:** Roll Presence + Skill vs. opponent's Presence + Skill.
- **Effect:** The winner deals Resolve damage equal to MoS + 1. Leverage adds +2 Resolve damage as written. The Three Tiers still apply on top of this: on a Critical Success, the winner deals MoS + 1 damage and may add +2 Resolve damage with Press the Point or choose another Critical Benefit. On a Success with Cost, the winner deals MoS + 1 damage but the GM introduces a Reciprocal Cost.
- **Victory:** At 0 Resolve, the loser is Shattered and must yield the argument.

### Leverage (Social Weapons)

In combat, weapons increase your damage. In social encounters, **Leverage** serves the same purpose. It represents concrete advantages you bring to an argument: evidence, secrets, favors owed, political backing, or anything that gives your words real weight.

**Gaining Leverage:** Leverage is earned through play, not purchased during character creation. Sources include:

- Choosing the Leverage Critical Benefit during a social encounter (extracting a secret, concession, or useful information mid-argument).
- Completing actions in other pillars that produce social ammunition — such as discovering proof of corruption during exploration, capturing an enemy officer in combat, fulfilling a promise to a faction.
- Prior relationships, favors, or debts established in the fiction. If the party saved the merchant guild's caravan last session, that's Leverage when negotiating trade terms.

**Using Leverage:** When you have Leverage relevant to the current social encounter, you deal +2 Resolve damage on a successful Social Duel roll, added after calculating MoS. State your Leverage before rolling and explain how you're invoking it ("I remind the council that I hold their trade minister's signed confession"). The GM determines if the Leverage is relevant. Once invoked, the Leverage is spent — the secret is revealed, the favor is called in, the evidence is presented. It cannot be used again.

**Multiple Leverage:** A character may hold multiple pieces of Leverage from different sources. Each can be invoked once per encounter on separate rolls, but only one piece of Leverage applies per roll.

**Losing Leverage:** Leverage can be lost before it's used. A Success with Cost in a social encounter might cost you Leverage as the Reciprocal Cost. An opponent with the Negotiation ability Read the Room might deduce what you're holding. Leverage tied to physical evidence can be stolen or destroyed through exploration or combat.

**Social Armor — Composure:** Some characters are difficult to rattle. A character's **Composure** reduces incoming Resolve damage, just as armor reduces Wound damage. Composure is not standard equipment. It is gained through specific Abilities (such as Unflinching) or granted by the GM for characters in positions of extreme authority or emotional control. By default, characters have no Composure. When present, subtract Composure from incoming Resolve damage (minimum 1, same as physical armor).

**The Resolve Tension:** Resolve is both your social staying power and the fuel for extraordinary abilities. Spending Resolve on power makes later social defeat more likely. This is intentional, but players should be able to see and budget the risk. A character who leans heavily on Abilities in an argument may win the exchange but leave themselves dangerously close to Shattered.

### Influence Tracker (Group Arguments)

Used when persuading a crowd, a council, a jury, or any collective audience. The **30-point Influence Pool** represents the room's opinion in broad, playable chunks rather than exact percentages.

**Setup:** The GM distributes 30 points among the factions present and an Undecided pool based on the political reality going into the scene. A typical two-faction start is **6 / 6 / 18 Undecided**; a three-faction start is **6 / 6 / 6 / 12 Undecided**. A faction with strong existing support might begin 12 / 4 / 14, while a fringe faction may need to claw support out of a larger Undecided pool. The starting distribution is one of the most important tools the GM has for setting the stakes and tone of a social scene. It also sets the **pace**: factions that begin close to even produce a long, contested debate (the intended 4–5 exchanges), while a lopsided start resolves quickly — by design, because that room was already nearly decided.

**One voice per faction.** A crowd is not won by shouting over each other. Each round, a faction advances the meter through its **lead speaker** — its single strongest contribution that round. Allies on the same side don't each move points; they **Assist** the lead speaker (see Aid, Part One) or pursue their own side goals. This keeps a scene's pace set by the quality of the argument, not by how many people are arguing.

**Declare a target, then resolve.** When lead speakers are set, each lead names what its argument works this round: the **Undecided** pool (courting the room), a **specific rival faction** (peeling away its supporters), or a **direct rebuttal** of a rival lead. Most appeals are **unopposed** and roll against **DC 11** — the audience is wide enough that several factions can court Undecided, or gang up on a leader's bloc, in the same round. Two cases use an **opposed roll** ("a rival's roll") instead: a **rebuttal**, where you target a rival lead head-to-head (win and that rival moves *no* points this round, while you may still move your own half-Margin from Undecided), and any time the GM rules two leads are locked on the exact same waverers. Whoever wins a rebuttal applies their tier; the loser moves nothing from that exchange.

**Resolve the round all at once.** As with any Social round, everyone declares and rolls, and then *all* point movement is applied together (see "Resolve" in the Social round structure). Measure every steal and every claim — including which faction "has the most" for a steal — against the standings as they stood at the **start of the round**, so who speaks first never matters. If a pool (the Undecided pool, or a faction being stolen from) is claimed for more points than it actually held that round, divide what's available proportionally among the claimants. An emptied pool therefore never depends on speaking order: every claim measures against the same start-of-round number.

- **The Roll:** Roll Presence + Rhetoric/Intimidation vs. DC 11 or a rival's roll.
- **Standard Flow:** On a win, move points equal to **half your Margin of Success, rounded up** (a margin of 1–2 moves 1 point, 3–4 moves 2, 5–6 moves 3) from the Undecided pool to your faction.
- **Stealing Points:** Once the Undecided pool reaches 0, a winner instead takes that same amount — half the Margin, rounded up — directly from the faction with the **most** points.
- **Critical Movement:** On a Critical Success, move +3 additional points or inflict a Social Condition.
- **Victory:** A faction wins at **16 points** in a two-faction debate. The more crowded the room, the smaller the bloc needed to command it, so **lower the bar by 2 for each faction past the second**: **14** points with three factions, **12** with four. (A divided room yields to a smaller plurality — and keeping the bar high in a crowded field just produces an endless tug-of-war.) The GM may set a different threshold if the fiction demands it. Check victory only **after all of the round's movement is applied** — both rolled gains and guaranteed shifts such as **Broker** — never mid-round. If two or more factions reach the threshold in the same round, the one with the **highest final total** wins; an exact tie triggers one final head-to-head exchange between the tied factions, with all others sitting out.

**Tiers in Group Arguments:** The three tiers apply on top of point movement. On a Critical Success, the winner moves points and chooses a Critical Benefit such as Critical Movement. On a Success with Cost, the winner moves points but the GM introduces a Reciprocal Cost.

> **Why half the Margin, one voice, and a start-of-round snapshot?** Solo simulation of this Tracker showed the older "full Margin, every speaker moves points" version ending serious debates in about two rounds when two or more characters pushed the same side, and it let speaking *order* quietly decide close three-way scenes. Halving the movement, letting only each side's best voice move the meter, and resolving the whole round against the start-of-round standings brings group arguments back to the intended 4–5 meaningful exchanges and makes them turn on the rolls, not the seating chart.

### The Strain in Social

When Tier 2 or Specialization Abilities are used in social encounters, the backlash manifests as loss of control, exposure, or self-inflicted rhetorical damage.

- **Backlash (Double 1s):** The power works, but it costs you. A mind-reading attempt leaves you visibly shaken. A supernatural charm succeeds, but the audience notices something is off. You take 1 Wound and the GM may have an NPC grow suspicious.
- **Catastrophe (Triple 1s):** The power fails and exposes you. A truth-compelling spell rebounds and you blurt out your own secrets. You take 2 Wounds, the intended effect does not occur, and the GM may impose a Social Condition.

---

## Part Five: Exploration

*Rules for travel, survival, discovery, and the dangers of the unknown.*

Exploration doesn't use the rigid round structure of Combat and Social encounters. The opposition is usually passive: terrain, distance, weather, the slow grind of attrition. So the pacing is scene-based rather than round-based — **with one exception: a Complex Hazard runs in rounds** (see Hazards), because everyone is acting against the same clock at once. Simple Legs and ordinary travel do not.

### Exploration Flow

The basic unit of exploration is the **Leg** — a discrete stretch of travel or a self-contained challenge. The GM frames each Leg, the party engages with it, and then the GM checks for consequences before framing the next one.

1. **Frame the Leg:** The GM describes the situation and establishes what the party is trying to accomplish. A Leg might be "cross the flooded valley," "navigate the ruins to find the vault," or "survive a three-day march through the desert." The GM decides whether the Leg is:
   - **Simple (Single Roll):** One roll resolves the whole thing. Used for straightforward travel, a single obstacle, or a quick decision point.
   - **Complex (Hazard):** The obstacle has its own DC and Integrity pool. Multiple characters can contribute distinct useful approaches across multiple rounds until the Hazard's Integrity is depleted or the party gives up.
2. **Act:** Players describe their approach and roll. The GM applies the appropriate tiers — including consequences for failure, since the environment is the opposition.
3. **Check Consequences:** At the end of each Leg, the GM checks for:
   - **Supply Die Trigger:** Roll if a Success with Cost occurred during this Leg, or if the party crossed a major region boundary.
   - **Heat Check:** If the party is operating covertly, the GM rolls against the current Heat level when they enter a new area.
   - **Discovery or Complication:** The GM may introduce new information, a new threat, or a change in circumstances.
4. **Frame the Next Leg:** The journey continues until the party reaches their destination, runs out of supplies, or encounters something that shifts into Combat or Social play.

### Exploration Tiers of Success

**Critical Success** *(natural 16–18 only)* — Choose one Critical Benefit:
- **Discovery:** Find something valuable beyond what you were looking for — a hidden cache, a shortcut, useful intel.
- **Tactical:** Inflict an Exploration Condition on a pursuing force or threat (Disoriented or Depleted).
- **Efficiency:** No Supply Die roll is triggered for this scene.
- **Momentum:** Gain +3 to your next Exploration roll in this region.

**Standard Success** *(MoS 3+)* — Task completed, no complications.

**Success with Cost** *(MoS 1–2)* — You succeed, but the party must roll the Supply Die.

### Exploration Conditions

| Condition | Effect | Recovery |
|-----------|--------|----------|
| Exposed | -3 to your next contested roll | Auto-clears after 1 roll |
| Disoriented | -3 to your next Exploration roll | Minor Action to get bearings |
| Depleted | Key gear lost or broken; can't attempt same task type | Minor Action to improvise |

### The Supply Die

The Supply Die is an abstract tracker for the party's combined provisions, gear condition, and readiness.

**Die Chain:** d12 → d10 → d8 → d6 → d4 → Exhausted

- **The Trigger:** Roll the Supply Die whenever it is called for — be it at the end of a scene where a Success with Cost occurred, after crossing a major region, or when resting to heal.
- **The Shrink:** Any time you roll the Supply Die, a roll of 1 or 2 shrinks the die one step. This applies to every Supply Die roll, including rest.
- **Exhausted State:** Normal rest recovery is unavailable. The party takes 1 Wound per day until they replenish supplies. However, a **Desperate Rest** is still possible: over 8 hours, each character recovers 2 Resolve but no Wounds, and each character takes 1 Wound from deprivation. You're barely surviving — hunger, exposure, and exhaustion take their toll even as you try to sleep.

### Hazards (Environmental Challenges)

Hazards are obstacles with their own **Integrity** pool. The party chips away at them with appropriate rolls until the Integrity is depleted. Hazards are treated as opposition: they have a DC, and the standard tier rules apply from both sides. Integrity is not Resolve; Resolve remains personal social staying power and Strain fuel.

| Hazard Tier | DC | Integrity (party of 4) | Expected Pacing | Examples |
|------------|-----|-----------|-----------------|---------|
| Minor | 8 | 12 | 1–2 rounds | Locked door, shallow ravine, stuck mechanism |
| Standard | 11 | 24 | 3–4 rounds | Flooded river, trapped corridor, crumbling wall |
| Major | 14 | 14 | 4–5 rounds | Collapsing bridge, raging fire, fortified barricade |
| Epic | 17+ | Phases (see below) | Set-piece challenge | Volcano crossing, cursed mega-structure, planar storm |

**Resolving a Hazard:** Each round, **every** character who can meaningfully act rolls their Attribute + Skill vs. the Hazard's DC — a Hazard is a group effort, like a fight, not a solo check. On success, deal **half your Margin of Success (round up)** as damage to the Hazard's Integrity (a margin of 1–2 deals 1, 3–4 deals 2, 5–6 deals 3). When Integrity reaches 0, the Hazard is overcome. The specialist with the right skill still does the heavy lifting — a bigger Margin deals more and fails less — but everyone contributes, and no single great roll wipes the obstacle out.

**Hazard Rounds and Actions:** A Complex Hazard is the one part of exploration that runs on rounds. Each hazard round, every character gets one **Action** and one **Minor Action**, exactly as in combat — so a character can roll against the Hazard with their Action and still recover from an Exploration Condition (Disoriented, Depleted) or take another Minor Action in the same round. Outside a Hazard — on Simple Legs and ordinary travel — there are no rounds: recovering a condition with a Minor Action instead requires a meaningful pause to regroup (a safe moment, a short halt), at the GM's call, rather than a tracked beat.

Characters acting on the same Hazard should each take a **distinct useful approach** (find the ford, rig the rope, brace the timbers, coordinate). A character with no distinct approach left may **Aid** a teammate (+2), protect the party, scout, stabilize, manage supplies, reduce Heat, or handle consequences — but the GM is encouraged to frame Hazards with enough angles that the whole party can engage. There is **no limit** on how many distinct approaches work a Hazard at once.

**Sizing Integrity — derive it from pacing.** Integrity is not a fixed value to memorize; size it so the Hazard lasts the rounds you want:

> **Integrity ≈ (damage per contributor per round) × (number of contributors) × (target rounds).**

The first term *falls* as the DC rises, because a higher DC yields smaller and rarer Margins. For a party of four each engaging with a relevant approach — a specialist (+5), a strong hand (+4), a capable one (+3), and someone improvising (+2) — typical output per round runs about:

| DC | Per contributor / round | × 4 contributors |
|----|----|----|
| 8 | ~3.3 | ~13 / round |
| 11 | ~1.8 | ~7 / round |
| 14 | ~0.8 | ~3 / round |
| 17+ | ~0.2 | ~0.8 / round |

Multiply by your target rounds: at DC 11, ~7 × 3.4 ≈ 24; at DC 14, ~3 × 4.6 ≈ 14. **This is why a Major Hazard lists *less* Integrity than a Standard one — its higher DC throttles throughput, so a smaller pool still takes longer to grind down.** Scale to your table: a smaller party needs proportionally less, and the band is forgiving — an elite all-+5 party clears Standard in ~2–3 rounds while a green party takes ~5, so the listed values hold across a wide range.

**Epic Hazards don't use a flat pool.** At DC 17+ a whole party deals under 1 Integrity per round, so a single bar becomes a grind. Build an Epic Hazard as **2–3 phases**, each a sub-hazard of roughly 10–14 Integrity gated behind a fictional unlock — exposing a weak point, meeting a precondition, or surviving a Dangerous clock — rather than one large number.

A Hazard that is **Dangerous** or that **worsens** (see below) can use even *less* Integrity than the table shows, because its failures cost Wounds and stack penalties that extend the scene on their own. Set Integrity to the pacing you want, not to a number that "looks tougher."

**Hazards Fight Back:** When a character loses against a Hazard, the Hazard "succeeds" against them, with consequences scaled to how badly they lost. A narrow loss (by 1–2) usually means wasted effort or lost ground; a decisive loss (by 3+) means real consequences — the river pulls them under (1 Wound), the bridge collapses beneath them (Prone), or the fire cuts off retreat (Exposed).

**Dangerous Hazards:** Some Hazards are actively lethal. The GM may rule that any failure deals 1 Wound, not just a decisive one. This should be telegraphed clearly to the players.

### Stealth, Perception, and Surprise

**Sneaking:** Roll Cunning + Infiltration against an observer's Cunning + Fieldcraft, Cunning + Lore when deduction matters, or a passive DC set by the environment. On success, you remain hidden or unnoticed. On Success with Cost, you pass but leave a trace, raise Heat, or split the party's position.

**Hiding:** You need plausible cover, concealment, darkness, crowds, noise, or another fictional reason to disappear. Hiding during a conflict usually takes your Action unless an ability such as Vanish says otherwise.

**Spotting Hidden Characters:** A character may roll Cunning + Fieldcraft to notice tracks, movement, or disturbed terrain, or Cunning + Lore to infer hidden mechanisms, coded behavior, or occult signs. The GM may use passive DC 11 for ordinary concealment, DC 14 for expert concealment, and DC 17+ for supernatural or exceptional concealment.

**Ambush Setup:** If the ambushers successfully sneak or hide before conflict begins, they choose initial positions and may begin hidden. Ambush abilities still apply normally; these baseline rules only establish who is aware and where everyone starts.

**Surprise:** If one side begins unaware, the aware side may declare first-round intents after positioning is established. Unaware targets cannot target hidden attackers until they are revealed, but they may still defend if attacked unless the fiction says they are helpless.

### Environmental Damage

Environmental damage is separate from Hazard Integrity. Integrity measures overcoming the obstacle; the table below measures what the obstacle does to bodies when it hurts someone.

| Threat | Wounds | Examples |
|--------|--------|----------|
| Minor hazard | 1 Wound | Short fall, small fire, weak poison, glancing trap |
| Serious hazard | 2 Wounds | Hard fall, burning room, blade trap, toxic fumes |
| Deadly hazard | 3 Wounds | Long fall, engulfing fire, crushing rocks, potent poison |
| Catastrophic hazard | 4+ Wounds | Collapsing tower, lava, massive explosion; usually telegraphed and avoidable |


### The Detection Track (Heat)

When the party is operating covertly, the GM tracks **Heat**.

- **Heat Level (0–6):** Starts at 0. The GM raises Heat by 1 for minor disturbances (a noisy door, a suspicious conversation) and by 2 for major ones (an alarm triggered, a body discovered, open combat).
- **The Check:** When entering a new area, the GM rolls 1d6. If the roll is equal to or less than the current Heat level, opposing forces intervene.
- **Reducing Heat:** Heat drops by 1 for each scene the party spends actively laying low. A Long Rest in a safe location resets Heat to 0. Clever counter-pursuit actions (planting false evidence, bribing a witness) may also reduce Heat by 1.

### Vessels in Exploration

Vessels used for travel follow the same Attribute Overlay rules as in combat. Their Supply Capacity is particularly relevant here — larger vessels carry more supplies and can replace the party's Supply Die with a larger one (e.g., a ship might use a d20 Supply Die).

### The Strain in Exploration

When Tier 2 or Specialization Abilities are used during exploration, the backlash manifests as environmental disruption, resource loss, or unwanted attention.

- **Backlash (Double 1s):** The power works, but the cost is tangible. A divination spell leaves you drained. A technological scan emits a visible energy signature. You take 1 Wound and the GM may trigger a Supply Die roll or increase Heat by 1.
- **Catastrophe (Triple 1s):** The power fails and makes things worse. A ward-breaking ritual collapses the entrance you needed. A cloaking device sends out a signal flare. You take 2 Wounds, the intended effect does not occur, and the GM may impose an Exploration Condition or increase Heat by 2.

---

## Part Six: Domains

*Rules for kingdoms, organizations, factions, and large-scale play.*

Domain play uses the same core engine scaled up to nations, guilds, churches, and armies. A Domain has its own Attributes, Vitality Tracks, and resource management. It is, in effect, a character sheet for an organization. One or more player characters serve as the Domain's leaders, making decisions and rolling on its behalf.

### Domain Attributes

| Attribute | Name | Governs |
|-----------|------|---------|
| Might | War | Military strength, fortifications, capacity for violence |
| Cunning | State | Bureaucracy, espionage, trade networks, administration |
| Presence | Unity | Cultural cohesion, morale, loyalty, legitimacy |

Domain Attributes typically range from +0 to +5. A fledgling merchant guild might have Might +0, Cunning +3, Unity +1. A warlike kingdom might have Might +4, Cunning +1, Unity +2.

### Domain Vitality

- **Sovereignty:** 10 + Unity. If this hits 0, the Domain suffers a Coup or Collapse. Leadership is overthrown, the faction splinters, or the organization ceases to function.
- **Stability:** Usually 5 Boxes. Damage represents famine, plague, destroyed fortifications, burned cities, or shattered supply lines.

| Status | Boxes Left | Effect |
|--------|-----------|--------|
| Stable | 3–5 | None |
| Strained | 2 | -1 to all Domain rolls |
| Crisis | 1 | -2 to all Domain rolls |
| Broken | 0 | Cannot take Domain Actions until Stability is restored |

### The Treasury Die

The Domain's economic health works like the Supply Die, but on a seasonal scale.

**Die Chain:** d12 → d10 → d8 → d6 → d4 → Bankrupt

- Rolled whenever a Domain Action requires expenditure.
- On a roll of 1 or 2, the Treasury Die shrinks one step.
- The Treasury can grow during the Treasury Phase and shrink from action expenditures. Domains under constant strain will trend downward unless leaders create breathing room. **Administer** is the stabilizing action: it does not require a Treasury roll and improves the next Treasury Phase.
- **Bankrupt:** Cannot fund any actions requiring expenditure. Stability takes 1 Box of damage per Season until revenue is restored.
- **Bankrupt *and* Broken together:** a Domain that is both exhausted (Bankrupt) and at Stability 0 (Broken) is in terminal collapse — it can take no Domain Actions, and Bankrupt's Stability damage, with no Box left to lose, instead bleeds **1d6 Sovereignty per Season**. Its leaders must restore Stability above 0 through personal play or outside aid; if Sovereignty reaches 0 first, the Domain suffers Coup or Collapse.

### Creating a Domain

Build a Domain like a character sheet for an organization:

1. **Attributes (War / State / Unity).** Distribute points by the Domain's scale; no Attribute may exceed +3 at creation (they can rise to +5 through play):
   - **Minor** (a guild, a town, a war band): 4 points.
   - **Standard** (a city-state, a noble house, a knightly order): 6 points.
   - **Major** (a kingdom, a great faction): 8 points.
2. **Sovereignty:** 10 + Unity.
3. **Stability:** 5 Boxes.
4. **Treasury Die:** start at **d8** (the GM may set d6 for a poor Domain or d10 for a wealthy one).

**Maximums and recovery.** Sovereignty cannot be healed above its starting maximum (10 + Unity), Stability cannot rise above 5 Boxes, and the Treasury Die cannot grow past d12; Inspire (1d6 Sovereignty) and Develop (1 Stability) stop at these caps. Raising an Attribute or a maximum permanently is a long-term reward the GM grants for a major in-fiction achievement, not a per-Season action.

### The Domain's Turn

Domain play operates on a **Seasonal** scale, with each Domain Turn representing roughly three months. If rival leaders are choosing actions against each other, use the same declaration procedure as Combat and Social: lock intents before rolling, or use the Open Table Variant.

1. **Events Phase:** The GM introduces events demanding attention — border incursions, trade disputes, plague outbreaks, rival provocations, or expansion opportunities. Ignoring events may have consequences.
2. **Action Phase:** The Domain's leaders choose two Domain Actions from the lists below. Each Action requires a roll using the Domain's Attribute + the rolling player's personal Skill. This is how personal competence shapes Domain outcomes.
3. **Treasury Phase:** Roll to maintain or grow the Treasury. Roll Cunning (State) vs. DC 11. On success, the Treasury Die grows one step. On a failure by 1–2, nothing changes. On a failure by 3+, the Treasury Die shrinks one step.
4. **Consequences Phase:** The GM applies results, resolves ignored events, and frames the next Season.

**Two actions, and pairing rivals.** Every active Domain — the players' and each engaged rival — takes **two Domain Actions** per Season. When rival Domains act against each other, declare all actions first (lock intents, or use the Open Table Variant), then pair them: actions that directly oppose (a Campaign against a Fortify, Espionage against Espionage, a Negotiate against a Decree) resolve as a single opposed roll; unopposed actions resolve against their listed DC. Apply all results together in the Consequences Phase. A Domain has **no armor** — Stability and Sovereignty damage is reduced only by winning or narrowing the roll (and by Fortify's defensive bonus), never by a flat mitigation.

### Domain Actions

Each Domain Action is an opposed roll — be it against a rival Domain, a DC set by the GM, or both. The Three Tiers apply fully. The rolling player uses the Domain's Attribute + their own personal Skill.

**Personal skills for each action.** Typical pairings of Domain Attribute + a leader's relevant personal Skill:

| Action | Domain Attribute | Suitable personal Skills |
|--------|------------------|--------------------------|
| Campaign | War | Tactics, Command, Swordsmanship |
| Fortify | War | Engineering, Tactics |
| Levy | War | Command, Intimidation |
| Espionage | State | Infiltration, Lore |
| Develop | State | Engineering, Lore |
| Administer | State | Lore, Negotiation |
| Negotiate | Unity | Negotiation, Rhetoric |
| Inspire | Unity | Rhetoric, Command |
| Decree | Unity | Rhetoric, Intimidation |

The GM may allow another Skill when the fiction clearly fits (a spymaster waging a Campaign through sabotage might roll War + Infiltration), applying the off-attribute guidance from Part One.

**Military Actions (Might):**
- **Campaign:** Military offensive against a rival. Opposed roll vs. enemy's Might. Stability damage based on MoS (same Wound Conversion table). Requires Treasury Die roll.
- **Fortify:** Improve defenses. Roll vs. DC 11. On success, +1 to next defensive Military roll (max +3). Requires Treasury Die roll.
- **Levy:** Raise emergency forces. Roll vs. DC 11. On success, +2 to next Campaign roll, but Sovereignty takes 1 damage.

**Administrative Actions (Cunning):**
- **Espionage:** Gather intelligence or sabotage a rival. Opposed roll vs. target's Cunning. On success, learn strategic information or deal Sovereignty damage equal to **half your Margin of Success (round up)**. Requires Treasury Die roll.
- **Develop:** Invest in infrastructure. Roll vs. DC 11. On success, heal 1 Stability or gain a situational bonus. Requires Treasury Die roll.
- **Administer:** Efficient governance. Roll vs. DC 11. On success, next Treasury Phase roll gains +2. No Treasury Die roll required.

**Diplomatic Actions (Unity):**
- **Negotiate:** Pursue alliance, trade agreement, or peace treaty. Opposed roll vs. rival's Unity, or DC 11 if amenable. On success, establish terms based on fiction and MoS.
- **Inspire:** Rally the populace. Roll vs. DC 11. On success, recover 1d6 Sovereignty. No Treasury Die roll required.
- **Decree:** Major policy change. Roll vs. DC 11 (DC 14 for controversial). On success, policy takes effect. On failure, Sovereignty takes 1 damage from backlash, or 2 Sovereignty damage if the Decree was controversial.

### Domain Conflict

When two Domains are in open conflict, the Three Tiers apply at Domain scale:

- **Critical Success:** Natural 16–18 only. Choose a Critical Benefit: Devastating (deal +1 Stability damage), Strategic (inflict a Domain Condition), Momentum (+3 to next action against this rival), or Legitimacy Strike (deal +2 Sovereignty damage or inflict a Domain Condition when the action targets Sovereignty).
- **Success with Cost:** The winner achieves their goal, but the Treasury Die must be rolled an additional time, or Sovereignty takes 1 damage from overextension.

### Domain Conditions

| Condition | Effect | Recovery |
|-----------|--------|----------|
| Exposed | -3 to Domain's next contested roll | Auto-clears after 1 roll |
| Blockaded | Cannot take Develop actions | Spend a Domain Action to break free |
| Destabilized | Cannot take Administrative actions | Spend a Domain Action to restore order |
| Disgraced | -3 to next Diplomatic roll | Spend a Domain Action on damage control |

Domain Conditions persist across Seasons until cleared by the listed recovery — an ignored Blockade or Destabilization simply keeps locking out its actions Season after Season (Exposed is the exception, clearing after one contested roll). One of a Domain's two actions each Season can be spent on recovery.

### Outcomes — a Held Status Quo Is a Real Result

Not every Domain conflict ends with someone's Sovereignty or Stability reduced to 0. A rivalry that grinds across several Seasons with neither side collapsing has **not** failed to resolve — **preserving control is a legitimate, intended outcome.** The coup was held off, the border held, the balance of power survived real pressure. Read an unresolved arc as the conflict *continuing* — a standing source of tension and story — rather than a stalemate to be forced or a sign the system "didn't work." Domains move at a deliberately ponderous, institutional pace; a few Seasons of pressure that change the situation without toppling anyone is the normal texture of large-scale play, not a stalled one.

If a side wants a *decisive* end on its own terms, that is what personal play is for (below): a slow war of attrition between Domains can be cut short by a single daring mission, assassination, or negotiation that a Campaign roll never could. The Domain layer sets the stakes and generates the hooks; the table seizes the outcome.

### Domains and Personal Play

Domain play exists to give weight to the characters' personal adventures, not to replace them.

- **Personal missions drive Domain outcomes.** A Campaign roll determines the tide of war, but the players might personally lead the fortress assault (Combat), negotiate surrender (Social), or scout a flanking route (Exploration). Personal-scale results can grant bonuses or penalties to Domain rolls.
- **Domain events create personal adventures.** Espionage reveals a traitor, and now the players must find them. A failed Decree sparks revolt, and the players must quell it. The Domain turn generates hooks; personal sessions resolve them.
- **The GM sets the ratio.** Some campaigns have a Domain Turn every few sessions. Others alternate regularly. The system supports both.

---

## Abilities Compendium

*Full descriptions of all template Abilities. Reference this section when choosing Abilities during advancement, or when you need the complete rules text for an Ability during play.*

Each skill has a set of template Abilities. **Tier 1 Abilities (Expert)** are enhanced competence — impressive but reliable, no Strain cost. **Tier 2 Abilities (Master)** are extraordinary, powerful effects that cost 1 Resolve and risk Backlash/Catastrophe. The flavor is setting-flexible: "blade whirlwind" could be ki-powered martial arts, enchanted swordplay, or superhuman technique. The mechanic is what matters; the fiction is yours.

---

### Combat Abilities

#### Brawl (Might)

**Tier 1 (Expert):**
- **Iron Grip:** When you successfully grapple an opponent, they must spend a full Action (not a Minor Action) to break free.
- **Counterstrike:** When you win an opposed combat roll while unarmed, you may choose to inflict the Prone condition instead of dealing damage. You sacrifice the hit to put them on the ground.
- **Thick Skin:** Once per scene, reduce the Wounds from one incoming hit or effect by 1 (minimum 0). You've learned to absorb punishment.

**Tier 2 (Master, Strain):**
- **Devastating Blow:** On a successful unarmed hit, deal damage as though you were wielding a Heavy weapon (Base 4) instead of a Light weapon.
- **Whirlwind Grapple:** Target every enemy in your Zone with a single grapple attempt. You roll once; each opponent rolls separately against your result.
- **Unbreakable:** When you would be Downed, you may spend 1 Resolve to remain at 1 Wound instead. Once per scene. You may use this as long as you have the Resolve to pay for it; spending your last point leaves you Shattered but alive.

#### Swordsmanship (Might)

**Tier 1 (Expert):**
- **Riposte:** Once per round, when an opponent wins an opposed combat roll against you, they suffer 1 Wound as a Reciprocal Cost unless they scored a Critical Success.
- **Bind:** When you inflict the Disarmed condition on an opponent, you may choose to seize their weapon instead of knocking it away. You now hold it, and they cannot recover it with a Minor Action — they must fight unarmed, draw a backup weapon, or take it back from you by force.
- **Precise Strike:** Once per scene, you may ignore the target's armor entirely for one attack.

**Tier 2 (Master, Strain):**
- **Cleave:** On a successful attack, deal damage to a second enemy in the same Zone. The second target takes half damage (rounded up).
- **Deathstroke:** When attacking an opponent who is Prone, Disarmed, or Exposed, deal +2 bonus Wounds on top of normal damage, to a maximum of 4 Wounds. You know how to finish a vulnerable enemy.
- **Steel Curtain:** During the Declare Intent phase, you may declare yourself as the target of all attacks aimed at allies in your Zone. Attackers must roll against you instead of their chosen targets. Resolve the incoming attacks with your table's Focus Fire procedure (per-attacker, or the Fast Variant if three or more attackers converge).

#### Marksmanship (Might)

**Tier 1 (Expert):**
- **Steady Aim:** If you did not move this round, gain +1 to your ranged attack roll.
- **Suppressing Fire:** Declare during the Intent phase that you are suppressing a target Zone instead of attacking a specific enemy. All enemies who declared actions in that Zone must either abandon their declared action (losing their Action for the round) or become Exposed. Resolved simultaneously with all other actions.
- **Quick Draw:** Drawing a ranged weapon and firing it in the same round no longer requires your Minor Action for the draw — both happen as your Action.

**Tier 2 (Master, Strain):**
- **Killshot:** On a Critical Success with a ranged weapon, deal +2 bonus Wounds instead of the standard +1 from Lethal, to a maximum of 4 Wounds.
- **Pierce:** Your ranged attack ignores armor entirely. The shot finds the gap.
- **Overwatch:** During the Declare Intent phase, declare a Zone instead of an attack target. If any enemy declares movement into or through that Zone this round, your attack targets them instead of being wasted. If no one enters the Zone, your action is lost.

#### Tactics (Might)

**Tier 1 (Expert):**
- **Battle Plan:** At the start of combat, before the first Declare Intent phase, you may grant one ally +2 to their first roll.
- **Exploit Weakness:** Once per scene, during the Declare Intent phase, you may call out a weakness in a specific enemy. One ally who targets that enemy this round gains +3 to their roll.
- **Reposition:** As a Minor Action, you may direct one willing ally in your Zone to move to an adjacent Zone without spending their Action.

**Tier 2 (Master, Strain):**
- **Coordinated Assault:** All allies who target the same enemy this round gain +2 to their rolls. Declare this during the Intent phase.
- **Anticipate:** During the Pair Off phase (after all intents are declared but before dice are rolled), you may change one ally's declared intent — including your own — to respond to what the enemy declared. You read the battlefield and adjust.
- **Field Command:** Grant an ally an additional Action this round. That ally may act twice. Once per scene.

#### Assassination (Might)

**Tier 1 (Expert):**
- **Ambush:** If you attack a target who is unaware of your presence, gain +3 to the attack roll.
- **Poison Craft:** You may prepare a poison during a Short Rest. On your next successful hit, the target takes 1 additional Wound at the end of the following round. One dose per rest.
- **Vanish:** Once per scene, if you are not Engaged, you may spend your Action to disappear from sight within your Zone. You are hidden until you attack or the fiction makes concealment impossible.

**Tier 2 (Master, Strain):**
- **Death From Shadows:** When attacking from concealment (Ambush or Vanish), your damage is calculated as though your weapon is two tiers higher (Light → Heavy, Standard → Heavy +1).
- **Nerve Strike:** On a successful hit, instead of dealing damage, paralyze the target for the next round. They complete their declared action this round as normal (simultaneous resolution), but on the following round they cannot act at all — no Action, no Minor Action, no movement. Does not work on Bosses. The GM should telegraph when a target is too significant, inhuman, fortified, or narratively weighty for this ability to end the scene outright.
- **Ghost:** You may move through an Engaged Zone without triggering disengagement rolls or Engagement. Enemies simply don't notice you pass.

---

### Social Abilities

#### Rhetoric (Presence)

**Tier 1 (Expert):**
- **Silver Tongue:** You may recover from the Discredited condition as a Free Action instead of a Minor Action. You always have another angle.
- **Rousing Speech:** Once per scene, before a Social encounter begins, give a speech that grants all allies +1 to their first Social roll.
- **Reframe:** When an opponent inflicts a Social Condition on you, you may immediately redirect it — the condition applies to a different ally or NPC present instead.

**Tier 2 (Master, Strain):**
- **Crushing Argument:** On a Critical Success in a Social Duel, deal +2 additional Resolve damage after normal Social Duel damage instead of choosing another Critical Benefit.
- **Turn the Room:** In an Influence Tracker scene, your voice carries as if two champions spoke at once. On a successful roll, move points equal to your **full Margin of Success** instead of the usual half — twice the normal rate. (You are still your faction's single lead voice for the round; this doesn't add a second speaker, it makes yours count double.)
- **Legendary Oration:** Make a Rhetoric roll against the highest opposing Social roll (or DC 11 if unopposed). On a success, every opponent who can hear you takes -2 to their Social rolls for the next 3 rounds. The weight of your words is overwhelming.

#### Intimidation (Presence)

**Tier 1 (Expert):**
- **Menacing Presence:** Enemies who can see you take -1 to their rolls when targeting your allies (not you). Your presence on the field unnerves them.
- **Break Composure:** When you inflict the Flustered condition, the target also loses 1 Resolve.
- **Unflinching:** You are immune to the Flustered condition. Nothing shakes your composure. You also gain Composure 1 (reduce incoming Resolve damage by 1, minimum 1).

**Tier 2 (Master, Strain):**
- **Terror:** Target one enemy. They must pass a Presence Save (DC 11 + your Presence) or flee the scene. Does not work on Bosses. The GM should telegraph when a target is too significant, inhuman, fortified, or narratively weighty for this ability to end the scene outright.
- **Dominate:** On a successful Intimidation roll against an opponent, that opponent takes -3 to all rolls targeting you for the remainder of the encounter. They can still try, but your presence overwhelms their ability to act against you effectively.
- **Aura of Dread:** All enemies who can see or hear you take -2 to their first roll each round. The pressure of your presence is constant. Enemies that cannot perceive you — out of sight and earshot — are unaffected.

#### Negotiation (Presence)

**Tier 1 (Expert):**
- **Read the Room:** Once per scene, ask the GM one question about an NPC's true motivation or hidden goal. The GM answers honestly.
- **Quid Pro Quo:** When you suffer a Reciprocal Cost from a Success with Cost, you may immediately extract a minor concession from the opposition in return.
- **Binding Terms:** When you successfully conclude a negotiation, an ordinary party is mechanically compelled to honor the agreement for the remainder of the session; if they break the terms, they suffer the Exposed condition as their dishonesty becomes apparent. A major or powerful NPC is bound only while the deal doesn't gravely threaten them — they may break it, but only by accepting the Exposed condition and its fictional fallout. The GM may override for extreme circumstances (existential threats, betrayal by a third party), but casual reneging is off the table.

**Tier 2 (Master, Strain):**
- **Irrefusable Offer:** Target one NPC with a concrete offer they could plausibly accept. An ordinary NPC accepts. A major or named NPC, or one whose goals the offer directly opposes, may resist with a Presence Save (DC 11 + your Presence): on a failure they accept; on a success they refuse, but the negotiation continues. No NPC accepts terms that would directly threaten their life or violate a deeply held belief. Does not work on player characters.
- **Broker:** In an Influence Tracker scene, as your action you may move up to **2 points** from any rival faction into your own — calling in a favor or brokering a defection — or transfer up to 2 points between two rival factions to reshape the board. This is a guaranteed shift (no roll), in place of your speaker's roll this round.
- **Leverage Network:** Once per session, declare that you have a pre-existing contact or favor in the current location. The GM works out the details, but the connection exists.

#### Command (Presence)

**Tier 1 (Expert):**
- **Rally:** Once per scene, remove the Flustered or Exposed condition from all allies who can hear you as a Free Action.
- **Tactical Directive:** When you use the Aid action in combat, grant +3 instead of the standard +2.
- **Discipline:** Allies within your Zone gain +1 to Death Save rolls while you are conscious.

**Tier 2 (Master, Strain):**
- **Inspiring Charge:** All allies who can hear you gain +3 to all rolls for one round. Once per scene.
- **Unbreakable Formation:** For one round, all allies in your Zone gain +2 Armor. They hold the line.
- **Last Stand:** When you are Downed, you may spend 1 Resolve to grant all allies who can see you +2 to all rolls for the remainder of the scene. This triggers automatically when you are Downed if you choose to pay the cost.

---

### Exploration Abilities

#### Medicine (Cunning)

**Tier 1 (Expert):**
- **Combat Medic:** You may perform First Aid as a Minor Action instead of an Action.
- **Preventive Care:** During a Long Rest, you may treat the party. The next hit or effect that would deal Wounds to each treated character deals 1 fewer (minimum 0). One use per character per rest.
- **Stabilize at Range:** You may stabilize a Downed ally by shouting instructions from an adjacent Zone — no need to be in the same Zone. You can also perform First Aid at this range.

**Tier 2 (Master, Strain):**
- **Miracle Worker:** Your First Aid heals 2 Wounds instead of 1, and you may use it twice per scene instead of once.
- **Resuscitate:** You may revive a character who has been dead for less than one scene, provided you have access to the body (a destroyed, consumed, or unreachable body cannot be revived). They return at 1 Wound with two death save failures already marked. They're alive… but barely. Once per session. This remains intentionally rare and should be re-evaluated after combat tuning in playtest.
- **Purge:** Remove any one Condition, poison, or disease from a character with a single treatment. Includes effects that would normally be permanent or require special cures.

#### Fieldcraft (Cunning)

**Tier 1 (Expert):**
- **Pathfinder:** When the party rolls the Supply Die for travel, a result of 1–2 does not trigger the Shrink if you are navigating. Your expertise conserves resources.
- **Tracker:** Once per Leg, you may ask the GM one question about what has passed through this area recently. The GM answers honestly based on available signs.
- **Forager:** During a Short Rest, you may roll Cunning + Fieldcraft (DC 11). On success, the party heals 1 additional Wound from the rest without rolling the Supply Die for it.

**Tier 2 (Master, Strain):**
- **Trailblazer:** Once per session, automatically succeed on one Simple Exploration Leg. If the Leg takes place in your **specialty terrain** — a single, specific environment type chosen when you gain this ability (e.g., alpine, deep forest, sewers, open sea) — you may instead use it once per scene. Does not work on Hazards.
- **Predator's Sense:** For the rest of the scene, you cannot be surprised by ordinary threats, and you automatically detect hidden enemies, traps, or ambushes of ordinary concealment within your Zone and adjacent Zones. Against supernatural or expert concealment (the DC 14+ tiers under Spotting Hidden Characters), you instead roll to detect at +3.
- **Survival Instinct:** When the Supply Die would shrink to Exhausted, it remains at d4 instead. Your resourcefulness squeezes one last use out of nothing. Once per session.

#### Engineering (Cunning)

**Tier 1 (Expert):**
- **Jury-Rig:** You may recover from the Depleted condition as a Free Action. You can always improvise a quick fix.
- **Structural Analysis:** When facing a Hazard, you may identify its weakest point. One ally (or yourself) gains +3 on their next roll against that Hazard.
- **Fortify Position:** During a Short Rest, you may fortify the party's current location. All allies gain +1 Armor until they leave this Zone.

**Tier 2 (Master, Strain):**
- **Dismantle:** Reduce a relevant Engineering Hazard's Integrity by 5 + your Cunning. If this reduces the Hazard to 0, it is overcome. Locks open, traps disarm, barriers fall when the Integrity is depleted.
- **Masterwork:** During a Long Rest, you may temporarily upgrade one item by one tier until the next Long Rest: a weapon along Light → Standard → Heavy, or armor along Light → Medium → Heavy. It cannot raise gear above the Heavy tier. The upgrade stacks with a permanent Quality modifier, but two temporary upgrades on the same item do not stack.
- **Siege Breaker:** Against Hazards and structures, deal your **full Margin of Success** instead of the usual half — twice the normal rate. Your engineering knowledge tells you exactly where to strike.

#### Lore (Cunning)

**Tier 1 (Expert):**
- **Recall:** Once per scene, ask the GM one question about history, religion, magic, natural philosophy, or any academic subject relevant to the current situation. The GM answers honestly.
- **Identify:** Examine an unknown object, substance, or phenomenon. The GM reveals its nature, origin, or function.
- **Linguist:** You can communicate at a basic level in any language you encounter, given a few minutes of exposure. Not fluent, but functional.

**Tier 2 (Master, Strain):**
- **Forbidden Knowledge:** Ask the GM any one question about the current situation, regardless of whether the information would normally be available; the GM answers honestly. For a scene-defining mystery or a deliberately protected secret, the answer comes as a true and useful **lead** rather than the whole solution. The knowledge comes at a cost… hence the Strain.
- **Counter-Ritual:** Once per scene, interrupt or dispel an ongoing supernatural, technological, or extraordinary effect. Roll Cunning + Lore vs. DC 14 (or the original user's roll, if known).
- **Ancient Secrets:** Once per session, declare a relevant historical precedent, forgotten technique, or lost piece of knowledge. The GM determines the specifics, but the information is real and gives the party a concrete **lead or advantage** toward their current problem — a weakness to exploit, a method to try, a place to look — rather than the solution itself. It opens an approach; the party still has to act on it.

#### Infiltration (Cunning)

**Tier 1 (Expert):**
- **Case the Joint:** Once per scene, after observing a location for at least one round, ask the GM to reveal all guard positions, security measures, or patrol patterns.
- **Light Fingers:** Pick pockets, plant objects, or swap items without a roll. If nobody is actively watching you, it simply works.
- **Escape Artist:** You may recover from Prone, Disarmed, or any physical restraint as a Free Action instead of a Minor Action.

**Tier 2 (Master, Strain):**
- **Phantom:** For the remainder of the scene, you are effectively invisible as long as you do not attack or make loud noise, and you may move freely through any Zone without triggering Engagement. Routine observation never detects you — but the world still reacts to what you *do*: overt acts (forcing a door, taking an object in plain view, springing an alarm) raise Heat normally. Your presence is hidden; your actions are not.
- **Perfect Disguise:** Assume a specific individual's identity convincingly enough to fool ordinary scrutiny, even from close associates. An associate with active reason to be suspicious may contest it with an opposed roll (their Cunning vs. your Infiltration). Lasts until you do something the real person would never do, or until the scene ends.
- **Bypass:** Reduce a relevant security Hazard's Integrity by 5 + your Cunning. If this reduces the Hazard to 0, it is overcome.

---

## Worked Examples

### 1. Combat Round with Opposed Attacks and Defend

A duelist and a guard are Engaged in the same Zone. During Declare Intent, the duelist attacks and the guard declares **Defend**. They roll opposed Might + Swordsmanship. The guard gains +3 because Defend lasts until the next Declare Intent phase. The duelist totals 15; the guard totals 17. The guard wins, so the attack misses, but because Defend is protective, the guard deals no damage. If a second attacker also targeted the guard, the guard would roll separately against that attacker and still apply the +3 Defend bonus.

### 2. Focus Fire with Multiple Defense Rolls

Three raiders attack the same knight. Resolved with **per-attacker** rolls (the granular default), the knight rolls separately against each one: Raider A loses, Raider B wins by MoS 2, and Raider C wins by MoS 5. Raider B deals `Weapon Base + 2 - Armor`, and because MoS 2 is a Success with Cost, the GM also applies a Reciprocal Cost. Raider C deals high normal damage from MoS 5, but does not gain a Critical Benefit unless the natural dice were 16–18.

Because three attackers converged, the **Fast Variant is the recommended procedure here** (see Focus Fire): the knight rolls *once*, B and C both beat it, and only C's higher-damage hit lands in full — B's is capped at 1 Wound. Same speed to run, but the knight is worn down rather than risking deletion in a single round.

### 3. Social Duel with MoS + 1

A diplomat argues with a magistrate. The diplomat totals 16 and the magistrate totals 13, so the diplomat wins by MoS 3. Social Duel damage is `MoS + 1`, so the magistrate loses 4 Resolve. If the diplomat had spent relevant Leverage, the damage would be 6. If the diplomat's natural dice were 16–18, they could choose Press the Point for +2 more Resolve damage or another Social Critical Benefit.

### 4. 30-Point Influence Tracker Round

A council debate begins at Reformers 6 / Traditionalists 6 / Undecided 18. The Reformers' lead speaker wins an opposed Rhetoric roll by a Margin of 4; their allies Assist rather than each moving the meter. Half of 4 is **2 points**, which move from Undecided to Reformers — track now Reformers 8 / Traditionalists 6 / Undecided 16. Both sides' results for the round are applied together, measured against the start-of-round standings. Later, when Undecided reaches 0, further wins take that same half-Margin from whichever faction holds the most points. With only two factions, the first to **16 points** holds the majority (a three-faction debate would resolve at 14). If the Reformer had the **Turn the Room** ability, the full Margin of 4 would have moved instead of 2.

### 5. Exploration Hazard Using Integrity

The party faces a Standard Hazard: a flooded river, DC 11 and Integrity 24. All four cross together. The scout finds a ford (Cunning + Fieldcraft) and wins by Margin 3 — half, rounded up, is **2** Integrity. The engineer rigs a rope line (Cunning + Engineering) by Margin 4 — **2** more. The fighter braces the line (Might + Brawl) by Margin 2 — **1**. The face coordinates the crossing (Presence + Command) by Margin 5 — **3**. That is 8 Integrity this round, dropping the river 24 → 16; at that rate the crossing is a tense three-round affair rather than a single splash. If a fifth character had no fresh approach, they would Aid a teammate (+2) instead. When Integrity reaches 0, the party is across.

### 6. Domain Turn with Two Actions and Treasury Phase

A guild-domain begins the Season with Sovereignty 12, Stability 5, and a d8 Treasury. In the Action Phase, leaders choose **Espionage** and **Administer**. Espionage beats a rival by a Margin of 4, so the guild either learns strategic information or deals **2** Sovereignty damage (half of 4); because it requires expenditure, the Treasury Die is rolled and does not shrink on a 5. Administer succeeds against DC 11, granting +2 to the Treasury Phase. In the Treasury Phase, the guild rolls Cunning (State) +2 vs. DC 11 and succeeds, growing the Treasury from d8 to d10.

---

## Appendix: GM Reference

### Custom Abilities

The template abilities above are starting points, not an exhaustive list. Players and GMs are encouraged to create custom Abilities that fit their character concept and setting. When designing a custom Ability, follow these guidelines:

**Tier 1 (Expert) Abilities should:**
- Enhance an existing action (do it faster, better, or in a new context).
- Be usable reliably without resource cost.
- Be roughly equivalent to a +2 to +3 bonus, a condition manipulation, or a once-per-scene utility effect.
- Not overshadow the core roll mechanic — they should complement the 3d6 roll, not replace it.

**Tier 2 (Master) Abilities should:**
- Create new possibilities that weren't available before.
- Be powerful enough to justify the Strain cost (1 Resolve + Backlash risk).
- Be roughly equivalent to an extra Wound of damage, an area effect, an automatic success on a limited scope, or a dramatically game-changing utility.
- Have clear limits (once per scene, one target, specific circumstances).

**Vetting automatic and scene-wide effects.** Abilities that resolve *without a roll*, affect a *whole scene*, or *bypass a subsystem* (combat, the Influence Tracker, Hazards, stealth/Heat) need the most scrutiny. Run any such ability — template or custom — through this checklist:

- **Does it grant a roll to the other side?** A compulsion, fear, or shutdown effect should usually let an important or opposed target resist with a Save or opposed roll; ordinary opposition can simply fold.
- **Does it solve the obstacle, or open an approach?** Prefer effects that *create an opening* (a lead, a weakness, an exposed flank) over ones that hand the party the answer.
- **Is its scope and duration bounded?** Scene-wide penalties should attach a roll, a fictional requirement (targets must perceive you), or a duration cap rather than running an entire encounter unconditionally.
- **Does it stack with large modifiers?** Remember the +5 situational cap and the one-coordination-bonus rule (see Modifiers & Stacking) — a buff that reads as "+3 to everyone" is one coordination bonus, not a stackable one.
- **What are its fictional requirements and immunities?** Bosses, the truly inhuman, and scene-defining elements should be telegraphed as resistant or immune.

The GM has final approval on all custom Abilities. If an Ability proves too powerful or too weak in play, it should be revised between sessions.

### Building Enemies

Enemies use the same rules as player characters. The GM adjusts complexity based on narrative role.

| Tier | Attributes | Skills | Wounds | Typical Gear |
|------|-----------|--------|--------|-------------|
| Mook | One at +2 | 1 | 2–3 | Light/Standard weapon, Light armor |
| Rival | 5–7 total | 2–3 | 5 | Standard/Heavy weapon, Medium armor |
| Boss | 8–12 total | 3–4 | 7–10 | Heavy weapon, Heavy armor, may have Powers |

Bosses may have a Resolve track (10 + Presence) so they can be targeted by social pressure mid-fight. Bosses should also have 1–3 Abilities drawn from the skill ability lists or custom-designed by the GM, reflecting their expertise and threat level.

**Swarms & Groups:** Treat many weak enemies as a single entity. A squad of six guards might roll as one Rival-tier enemy with 8 Wounds, where each Wound represents a member being taken out rather than injury to one body.

### Difficulty Classes

| Label | DC |
|-------|----|
| Routine | 8 |
| Standard | 11 |
| Demanding | 14 |
| Heroic | 17 |
| Legendary | 20 |

---

## Appendix: Quick Reference

*Print this section. Keep it at the table.*

### The Core Roll

`3d6 + Attribute + Skill vs. Opposition (DC or Opposed Roll)`

| Tier | Trigger | Effect |
|------|---------|--------|
| Critical Success | Natural 16–18 only | Winner chooses a Critical Benefit; no MoS-based crit |
| Standard Success | MoS 3+ | Clean victory, no complications |
| Success with Cost | MoS 1–2 | Winner succeeds but GM introduces a Reciprocal Cost |

*Ties: Defender/status quo wins. A tie produces no success tier and no tier benefit. There is no critical failure — a bad roll simply loses; severity is set by the winner's margin.*

### Critical Benefits by Pillar

| Benefit | Combat | Social | Exploration |
|---------|--------|--------|-------------|
| Lethal / Leverage / Discovery | +1 bonus Wound after normal damage; can raise hit to max 4 Wounds | Extract Leverage (+2 Resolve dmg in future) or Press the Point (+2 Resolve damage now) | Find hidden value, shortcut, or intel |
| Tactical | Inflict Condition | Inflict Condition | Inflict Condition on pursuer/threat |
| Momentum | +3 next roll vs. target | +3 next roll this encounter | +3 next Exploration roll |
| Efficiency | — | — | No Supply Die roll this scene |

### Reciprocal Costs by Pillar

| Combat | Social | Exploration |
|--------|--------|------------|
| Deal damage but take 1 Wound OR accept Exposed/Prone | Succeed but lose Leverage or reveal a secret | Succeed but roll the Supply Die |

### Action Economy

| Type | Cost | Examples |
|------|------|---------|
| Action | 1/round | Attack, ability, skill check, move Zone, disengage, Defend (+3 when attacked), Aid (+2 to ally, one per roll) |
| Minor Action | 1/round | Draw weapon, stand from Prone, recover Condition, open door |
| Free Action | Unlimited | Brief speech, drop item, observe |

*Trade down (Action → Minor): Yes. Trade up: No.*

### Modifiers & Stacking

*Situational bonuses (abilities, Aid, coordination, Momentum, positioning) cap at **+5 total** per roll. Attribute, Skill, and equipment Quality don't count toward the cap; penalties are never capped. Only the **single largest coordination bonus** (Aid/Tactical Directive, Exploit Weakness, Coordinated Assault, Inspiring Charge, Battle Plan, Rousing Speech) applies per roll — a character can be helped, not swarmed with help.*

### Damage Formula

`Weapon Base + MoS - Armor = Total Damage (minimum 1); Wounds = Damage / 3, rounded up; normal hit cap 3 Wounds; Critical Lethal/specific ability cap 4 Wounds`

| Total Damage | Wounds |
|-------------|--------|
| 1–3 | 1 |
| 4–6 | 2 |
| 7–9 | 3 |
| 10–12 | 4 only if a Critical Benefit or specific ability permits it |

### Equipment

**Weapons**

| Weapon | Base | Hands | Notes |
|--------|------|-------|-------|
| Light | 2 | 1 | Dual-wield for +1 damage, or pair with shield |
| Standard | 3 | 1 | Can pair with shield |
| Heavy | 4 | 2 | Cannot use shield |

**Armor Values**
- Light Armor: 1
- Medium Armor: 2
- Heavy Armor: 3

*Shield: +1 when targeted by attack. Requires free hand.*

*Quality: Fine (+1 Base Damage or Armor) | Superior (+1 to roll) | Legendary (+1 Base AND +1 to roll)*

### Conditions

| Condition | Pillar | Effect | Duration |
|-----------|--------|--------|----------|
| Exposed | All | -3 to next contested roll | Auto-clears after 1 roll |
| Prone | Combat | -3 when targeted; can't move | Minor Action |
| Disarmed | Combat | Weapon lost | Minor Action |
| Grappled | Combat | Can't move, can only target grappler, -2 all rolls | Action to break free |
| Flustered | Social | -3 to next Social roll | Minor Action |
| Discredited | Social | Can't press current argument | Minor Action |
| Disoriented | Exploration | -3 to next Exploration roll | Minor Action |
| Depleted | Exploration | Key gear lost/broken | Minor Action |

### Wound Penalties & Death Saves

| Status | Boxes Left | Effect |
|--------|-----------|--------|
| Healthy | 3–5 | None |
| Injured | 2 | -1 to all rolls |
| Critical | 1 | -2 to all rolls |
| Downed | 0 | Dying. Death Saves each round. |

*Death Saves (DC 11 Might): 3 failures = dead. 3 successes = stable. Natural 16–18 = back up with 1 Wound. Natural 3–5 = two failures. Ally stabilize: Cunning + Medicine DC 14.*

*Saves: `3d6 + Attribute vs DC`, no Skill; wound penalties apply; meet-or-beat succeeds (ties to the saver); natural 16–18 auto-succeeds (Death Saves use their own naturals). A Save is a reaction — no action cost.*

*Downed sequence: Downed when damage resolves, first Death Save next round. Stabilizing clears successes but keeps failures. Any healing above 0 wakes you and clears the whole track (Resuscitate excepted). Reversing death needs access to the body.*

### Resolve & Shattered

*Resolve = 10 + Presence. Social Duel damage = MoS + 1, plus +2 if relevant Leverage is spent. Shattered (0 Resolve): Must yield social debates. No Strain-costing Abilities. -3 to Presence rolls.*

### The Strain

- **Tier 1 Abilities (Expert):** No cost. Use freely.
- **Tier 2 Abilities (Master) and Specialization Abilities:** 1 Resolve per use. Double 1s = Backlash (1 Wound, ability works). Triple 1s = Catastrophe (2 Wounds, ability fails). If no roll is required, no Backlash or Catastrophe is checked unless the ability says otherwise.

### Supply Die

`d12 → d10 → d8 → d6 → d4 → Exhausted`

*Roll on: Success with Cost, crossing major region, any rest. Shrinks on 1–2. Exhausted: no Wound healing, 1 Wound/day. Desperate Rest: recover 2 Resolve, no Wounds, take 1 Wound.*

### Heat

*Level 0–6. +1 minor disturbance, +2 major. Check: 1d6 ≤ Heat = intervention. -1 per scene laying low. Long Rest in safe location = reset to 0.*

### Health & Recovery

| Method | Heals | Supply Die |
|--------|-------|-----------|
| First Aid (Cunning + Medicine DC 14) | 1 Wound, once/scene | No |
| Short Rest (1 hour) | Supply Die 3+ = 1 Wound; 1d6 Resolve | Yes |
| Long Rest (8 hours, safe) | 3 Wounds; full Resolve | Yes |

### Skills Quick Reference

*Untrained skills: attempt appropriate actions at +0 unless the GM rules the task requires specialized training.*

| Skill | Pillar | Default Attribute |
|-------|--------|-----------------|
| Brawl | Combat | Might |
| Swordsmanship | Combat | Might |
| Marksmanship | Combat | Might |
| Tactics | Combat | Might |
| Assassination | Combat | Might |
| Rhetoric | Social | Presence |
| Intimidation | Social | Presence |
| Negotiation | Social | Presence |
| Command | Social | Presence |
| Medicine | Exploration | Cunning |
| Fieldcraft | Exploration | Cunning |
| Engineering | Exploration | Cunning |
| Lore | Exploration | Cunning |
| Infiltration | Exploration | Cunning |

### Skill Progression

| Tier | Bonus | Benefit |
|------|-------|---------|
| Apprentice | +1 | Basic competence |
| Trained | +2 | Full professional skill (bonus caps here) |
| Expert | +2 | Gain Tier 1 Ability (no Strain cost) |
| Master | +2 | Gain Tier 2 Ability (costs 1 Resolve, Strain risk) |
| Specialization I–III | +2 | Gain additional Ability (T1 or T2). III is the default ceiling; beyond needs GM permission. |

*Each tier beyond Apprentice requires a milestone pick + in-fiction training arc. One skill in training at a time.*

### Leverage & Composure (Social)

*Leverage: +2 Resolve damage on a successful Social Duel roll. State before rolling. Spent after use. One piece per roll. Sources: Leverage Critical Benefit, prior actions in other pillars, established fiction.*

*Composure: Reduces incoming Resolve damage (like armor for Resolve). Default: 0. Gained through specific Abilities or GM ruling. Minimum 1 damage still applies.*


### Combat Procedure Notes

- Declare intents before rolling. Secret lock-and-reveal is the default; Open Table Variant has the GM declare NPC intents first, then players declare PC intents.
- Focus fire: per-attacker rolls for 1–2 foes; **Fast Variant recommended for 3+ attackers** (defender rolls once; highest-damage successful hit deals full Wounds, each additional hit deals 1 Wound max) — same pacing, but a focus-fired character can't be deleted in one round.
- Defend: spend Action; until next Declare Intent phase, gain +3 to opposed rolls when attacked; if you win, you avoid the attack but deal no damage unless an ability says otherwise.
- Asymmetric intents: attacking a target who declared a non-combat action (moving, using a power, aiding) is resolved vs. **Passive Defense = 11 + target's Attribute** (Might, or Cunning to dodge ranged), minus wound/condition penalties; no Skill, no roll-back. Exception: a defensive/evasive declared action gets a normal active defense roll instead.
- Range and Engagement are checked at declaration. If Engaged and leaving, Disengage. Movement alone does not avoid attacks from melee foes already in range.

### Influence, Hazards, and Domains

- Influence Tracker: 30-point pool; win at 16 (two factions), lowering the bar by 2 per added faction (14 for three, 12 for four). Typical start 6 / 6 / 18 Undecided (two-faction) or 6 / 6 / 6 / 12 (three-faction). Each faction advances through its single lead voice; allies Assist. Each lead declares a target: Undecided, a specific rival's bloc (steal), or a direct rebuttal of a rival lead. Draws roll vs DC 11 (multiple may court the same source — divide proportionally if overclaimed); a rebuttal is an opposed roll (winner blocks the rival's movement this round). On a win, move half the Margin (round up) from the target. When Undecided is 0, steal from the faction with the most points. Resolve the whole round at once, all pools read from start-of-round standings. Critical Success moves +3 additional points or inflicts a Social Condition. Check victory only after all movement (rolls + Broker) is applied; simultaneous threshold → highest final total wins, exact tie → one final head-to-head exchange.
- Hazard Integrity (party of 4): Minor DC 8 / Int 12 / 1–2 rounds; Standard DC 11 / Int 24 / 3–4 rounds; Major DC 14 / Int 14 / 4–5 rounds; Epic DC 17+ / phase-based / set-piece. Each round every able character rolls; a success deals **half its Margin (round up)** to Integrity. No cap on contributors. Size Integrity = (damage per contributor per round) × contributors × target rounds; throughput falls as DC rises (~1.8/contributor at DC 11, ~0.8 at DC 14), which is why Major lists less Integrity than Standard. Build Epic as 2–3 gated phases (~10–14 each), not one bar. Dangerous/worsening Hazards can use even less.
- Domain Vitality: Sovereignty = 10 + Unity. Stability usually 5 Boxes. Espionage deals half the Margin (round up) in Sovereignty damage; failed controversial Decree deals 2 Sovereignty damage; Critical Success against Sovereignty deals +2 or inflicts a Domain Condition.
- Domain setup & turn: distribute 4 / 6 / 8 points (Minor / Standard / Major; max +3) among War/State/Unity; Treasury starts d8. Each active Domain (incl. rivals) takes 2 actions/Season; declare then pair opposing actions as opposed rolls, unopposed vs DC. No domain armor. Caps: Sovereignty ≤ 10+Unity, Stability ≤ 5, Treasury ≤ d12. Domain Critical Benefits: Devastating (+1 Stability dmg), Strategic (Domain Condition), Momentum (+3 next vs rival), Legitimacy Strike (+2 Sovereignty dmg or a Condition when targeting Sovereignty).

### Abilities Quick Reference: Combat

| Skill | Tier | Ability | Effect |
|-------|------|---------|--------|
| Assassination | T1 | Ambush | +3 to attack roll against unaware targets |
| Assassination | T1 | Poison Craft | Prepare poison during Short Rest; +1 Wound on next hit (delayed) |
| Assassination | T1 | Vanish | Once/scene, spend Action to become hidden in your Zone |
| Assassination | T2 | Death From Shadows | From concealment: weapon treated as two tiers higher |
| Assassination | T2 | Nerve Strike | Hit: paralyze target next round instead of damage. Not Bosses; GM should telegraph immunity |
| Assassination | T2 | Ghost | Move through Engaged Zones without triggering disengagement |
| Brawl | T1 | Iron Grip | Grappled opponents need a full Action to break free |
| Brawl | T1 | Counterstrike | Win opposed roll: inflict Prone instead of damage |
| Brawl | T1 | Thick Skin | Once/scene, reduce the Wounds of one incoming hit/effect by 1 |
| Brawl | T2 | Devastating Blow | Unarmed hits deal Base 4 (Heavy weapon equivalent) |
| Brawl | T2 | Whirlwind Grapple | Grapple all enemies in your Zone with one roll |
| Brawl | T2 | Unbreakable | When Downed, spend 1 Resolve to stay at 1 Wound. Once/scene |
| Marksmanship | T1 | Steady Aim | +1 to ranged attack if you didn't move this round |
| Marksmanship | T1 | Suppressing Fire | Suppress a Zone: enemies lose Action or become Exposed |
| Marksmanship | T1 | Quick Draw | Draw and fire in same Action (no Minor Action for draw) |
| Marksmanship | T2 | Killshot | Critical Success deals +2 bonus Wounds instead of +1, to a maximum of 4 Wounds |
| Marksmanship | T2 | Pierce | Ranged attack ignores armor entirely |
| Marksmanship | T2 | Overwatch | Declare a Zone; attack anyone who moves into it this round |
| Swordsmanship | T1 | Riposte | Once/round, opponent who beats you takes 1 Wound unless they crit |
| Swordsmanship | T1 | Bind | Disarm seizes the weapon, can't recover with Minor Action |
| Swordsmanship | T1 | Precise Strike | Once/scene, ignore target's armor on one attack |
| Swordsmanship | T2 | Cleave | Hit a second enemy in same Zone for half damage (rounded up) |
| Swordsmanship | T2 | Deathstroke | +2 bonus Wounds vs. Prone, Disarmed, or Exposed targets, to a maximum of 4 Wounds |
| Swordsmanship | T2 | Steel Curtain | Declare during Intent: intercept attacks on allies; resolve with Focus Fire (per-attacker, or Fast Variant if 3+) |
| Tactics | T1 | Battle Plan | Start of combat: one ally gets +2 to first roll |
| Tactics | T1 | Exploit Weakness | Once/scene during Intent: one ally gets +3 vs. a specific enemy |
| Tactics | T1 | Reposition | Minor Action: move one willing ally to adjacent Zone |
| Tactics | T2 | Coordinated Assault | All allies targeting same enemy this round get +2 |
| Tactics | T2 | Anticipate | During Pair Off: change one ally's declared intent |
| Tactics | T2 | Field Command | Grant an ally an additional Action this round. Once/scene |

### Abilities Quick Reference: Social

| Skill | Tier | Ability | Effect |
|-------|------|---------|--------|
| Command | T1 | Rally | Once/scene Free Action: remove Flustered or Exposed from all allies |
| Command | T1 | Tactical Directive | Aid action grants +3 instead of +2 |
| Command | T1 | Discipline | Allies in your Zone get +1 to Death Saves while you're conscious |
| Command | T2 | Inspiring Charge | All allies +3 to all rolls for one round. Once/scene |
| Command | T2 | Unbreakable Formation | All allies in your Zone gain +2 Armor for one round |
| Command | T2 | Last Stand | When Downed, spend 1 Resolve: allies who see you +2 all rolls rest of scene |
| Intimidation | T1 | Menacing Presence | Enemies targeting your allies (not you) take -1 |
| Intimidation | T1 | Break Composure | Flustered also costs target 1 Resolve |
| Intimidation | T1 | Unflinching | Immune to Flustered; gain Composure 1 |
| Intimidation | T2 | Terror | Target flees unless save. Not Bosses; GM should telegraph immunity |
| Intimidation | T2 | Dominate | On success: target takes -3 to all rolls against you this encounter |
| Intimidation | T2 | Aura of Dread | Enemies who can see/hear you -2 to first roll each round |
| Negotiation | T1 | Read the Room | Once/scene: ask GM one question about NPC's true motivation |
| Negotiation | T1 | Quid Pro Quo | When you suffer Reciprocal Cost, extract a minor concession back |
| Negotiation | T1 | Binding Terms | Ordinary parties must honor concluded deals (breaking = Exposed); major NPCs can break it at that cost |
| Negotiation | T2 | Irrefusable Offer | Ordinary NPC accepts; major/opposed NPC resists via Presence Save (DC 11 + Presence). Never if life-threatening or core-belief violation |
| Negotiation | T2 | Broker | Influence Tracker: move up to 2 points from a rival into your own faction (or between rivals); no roll |
| Negotiation | T2 | Leverage Network | Once/session: declare a pre-existing contact in current location |
| Rhetoric | T1 | Silver Tongue | Recover from Discredited as Free Action |
| Rhetoric | T1 | Rousing Speech | Once/scene before Social encounter: all allies +1 to first roll |
| Rhetoric | T1 | Reframe | Redirect a Social Condition inflicted on you to another character |
| Rhetoric | T2 | Crushing Argument | Critical Success in Social Duel: +2 additional Resolve damage |
| Rhetoric | T2 | Turn the Room | Influence Tracker: move full Margin instead of half (twice the normal rate) |
| Rhetoric | T2 | Legendary Oration | Roll vs highest opposing Social roll (or DC 11): opponents who hear you -2 to Social rolls for 3 rounds |

### Abilities Quick Reference: Exploration

| Skill | Tier | Ability | Effect |
|-------|------|---------|--------|
| Engineering | T1 | Jury-Rig | Recover from Depleted as Free Action |
| Engineering | T1 | Structural Analysis | Identify Hazard weak point: +3 to next roll against it |
| Engineering | T1 | Fortify Position | Short Rest: all allies +1 Armor until leaving Zone |
| Engineering | T2 | Dismantle | Relevant Engineering Hazard loses Integrity equal to 5 + Cunning |
| Engineering | T2 | Masterwork | Long Rest: temporarily upgrade one item a tier (weapon L→S→H, armor L→M→H; max Heavy) until next Long Rest |
| Engineering | T2 | Siege Breaker | Full Margin instead of half vs Hazards and structures (twice the normal rate) |
| Fieldcraft | T1 | Pathfinder | Supply Die 1–2 doesn't Shrink when you're navigating |
| Fieldcraft | T1 | Tracker | Once/Leg: ask GM what passed through area recently |
| Fieldcraft | T1 | Forager | Short Rest: DC 11 roll for 1 bonus Wound healed, no Supply Die |
| Fieldcraft | T2 | Trailblazer | Auto-succeed one Simple Leg/session; once/scene in your one chosen specialty terrain. Not Hazards |
| Fieldcraft | T2 | Predator's Sense | Rest of scene: not surprised by ordinary threats, auto-detect ordinary concealment in Zone + adjacent (roll +3 vs supernatural/expert) |
| Fieldcraft | T2 | Survival Instinct | Supply Die can't shrink below d4. Once/session |
| Infiltration | T1 | Case the Joint | Once/scene after 1 round observing: GM reveals all security details |
| Infiltration | T1 | Light Fingers | Pick pockets/plant items with no roll if unobserved |
| Infiltration | T1 | Escape Artist | Recover from Prone, Disarmed, or restraints as Free Action |
| Infiltration | T2 | Phantom | Invisible rest of scene (no attacks/loud noise); ignore Engagement. Overt acts still raise Heat |
| Infiltration | T2 | Perfect Disguise | Assume specific identity; fools ordinary scrutiny (suspicious associate may contest Cunning vs Infiltration) until you break character |
| Infiltration | T2 | Bypass | Relevant security Hazard loses Integrity equal to 5 + Cunning |
| Lore | T1 | Recall | Once/scene: ask GM one academic question, answered honestly |
| Lore | T1 | Identify | Examine unknown object/substance; GM reveals nature and function |
| Lore | T1 | Linguist | Basic communication in any language after minutes of exposure |
| Lore | T2 | Forbidden Knowledge | Ask GM any question about current situation; answered honestly (a protected mystery yields a true lead, not the whole solution) |
| Lore | T2 | Counter-Ritual | Once/scene: interrupt/dispel ongoing extraordinary effect (DC 14) |
| Lore | T2 | Ancient Secrets | Once/session: declare real historical knowledge giving a concrete lead/advantage (not the solution) |
| Medicine | T1 | Combat Medic | First Aid as Minor Action instead of Action |
| Medicine | T1 | Preventive Care | Long Rest treatment: next hit/effect on each ally deals 1 fewer Wound |
| Medicine | T1 | Stabilize at Range | Stabilize or First Aid from adjacent Zone |
| Medicine | T2 | Miracle Worker | First Aid heals 2 Wounds; usable twice/scene |
| Medicine | T2 | Resuscitate | Revive dead character (<1 scene). 1 Wound, 2 failures marked. Once/session |
| Medicine | T2 | Purge | Remove any Condition, poison, or disease including permanent effects |
