# Ortocorda Engine — Hostile Design Audit

**Auditor stance:** Adversarial. I assume nothing works until the math says it does. Every claim of elegance is treated as a claim to be falsified.
**Scope:** `BaseRuleset.md` as written (Core, Combat, Social, Exploration, Domains, Abilities, Quick Reference).
**Method:** Probability analysis of 3d6 opposed/fixed resolution, action-economy stress tests, cross-pillar consistency checks, ability-by-ability review.

---

## 1. Core Idea & Design Intent

Stripped to its skeleton, the design is making four bets:

1. **One engine, everywhere.** A single resolution mechanic — `3d6 + Attribute + Skill vs. Opposition`, graded into tiers by Margin of Success — is meant to run combat, social conflict, exploration, *and* organizational play with no mode-switching.
2. **The Rule of Three as identity.** 3d6, 3 Attributes, 3 tiers of success, 3 conditions per pillar, 3 pillars (+ Domains). "Three" is the brand and the structuring principle.
3. **Symmetry between actor and obstacle, PC and NPC.** A lock "wins" the same way a duelist does. Enemies are built on the PC rules. There is no separate monster math.
4. **Horizontal growth + fiction-first power.** Numbers cap fast (bonus tops out at +2 from skill; attributes 0–+5). Real progression is *Abilities*, which are mechanically fixed but narratively reskinnable, gated behind the Strain risk economy.

**This is a coherent and attractive pitch.** The problem this audit documents is that the pitch is largely *cosmetic*. The unification is in the vocabulary, not the math. Underneath the shared "tiers of success" language, the four pillars run on **four structurally different economies** (Wounds+Armor / Resolve+Composure / Hazard-"Resolve" / Sovereignty+Stability+Treasury), and the shared resolution core is **far swingier and more lethal than the elegant framing implies.** The "Rule of Three" is strong branding sitting on untuned numbers.

---

## 2. What Actually Works (so this isn't only a hit-piece)

- **Unified tier vocabulary** (Critical / Standard / Cost / Crit-Fail) genuinely does reduce cognitive load. Players learn one outcome grammar.
- **The Strain mechanic is the best-designed piece in the book.** Cost + double-1s Backlash + triple-1s Catastrophe is a clean, legible risk curve, and tying powerful abilities to a resource you also need elsewhere is a real decision.
- **Horizontal progression** (abilities over bigger numbers) keeps the math compressed and is the right call for a setting-agnostic system.
- **Fiction-first ability reskinning** is a smart way to ship one ability list across genres.
- **Symmetry of PC/NPC/obstacle** is conceptually elegant and lowers GM prep.
- **Simultaneous combat** is an interesting, differentiated choice (most systems are turn-based).

Keep all of the above. The fixes below are about making the math deliver what these ideas promise.

---

## 3. Critical Failures (math-backed; fix before playtest)

### 3.1 — The opposed-roll variance breaks the tier thresholds

This is the root failure that cascades into half the others.

The tiers are tuned as if the designer were reading **one** 3d6 curve (SD ≈ 2.96). But an *opposed* roll is the **difference of two** 3d6 rolls, with **SD ≈ 4.18** and mean 0. The margin tiers (Cost = MoS 1–2, Standard = 3–4, Crit = 5+) are far too narrow for that spread.

In an **evenly matched opposed roll**, conditional on winning:

| Outcome | Share of wins |
|---|---|
| Success **with Cost** (MoS 1–2) | **~39%** |
| Standard Success (MoS 3–4) | ~30% |
| Critical (MoS 5+) | **~31%** |

**Two damning consequences:**

- **Crits are as common as clean hits.** ~31% of victories are critical. Most well-tuned systems target 5–10%. Critical results are supposed to be memorable; here they're routine, which both cheapens them and amplifies lethality (see 3.2).
- **The plurality of wins are "messy."** ~39% of the time you win, you also eat a Reciprocal Cost. Winning rarely feels clean, and in combat that means *you take damage on a large share of your own successful attacks.*

### 3.2 — Crit rate against creatures is ~3× the rate against obstacles

The "one symmetric engine" claim fails a direct test. Compare an even living opponent to a fixed DC of equivalent difficulty (DC 11 ≈ an average total of 10.5):

| Resolution mode | Absolute crit rate (per roll) |
|---|---|
| vs. living opponent (MoS 5+) | **~14%** |
| vs. fixed DC 11 (MoS 5+, i.e. roll ≥16) | **~4.6%** |

A fixed DC *never rolls low*, so you can never "run up the margin" against it. Against a person, you crit roughly **three times more often** than against a lock of the same difficulty. Picking a hard lock and dueling an equally hard swordsman are supposed to feel like the same engine; mechanically they are wildly different difficulty and swing profiles. This directly undermines design bet #3.

### 3.3 — Combat is a one-to-two-hit-kills bloodbath, and the ÷3 conversion erases all gear granularity

Wounds = 5. Damage = `Base + MoS − Armor`, then `÷3 round up`.

A **clean Standard hit** (Standard weapon Base 3, MoS 3–4, no armor): total 6–7 → **2–3 Wounds.** A single average hit removes **40–60% of a target's health.** A Critical (MoS 5, Base 3, +Lethal) → 4 Wounds → near-dead in one exchange.

So **2–3 hits kill anyone.** Now combine with 3.1: ~39% of your *own* hits also cost you a Wound, and ~31% are crits. Two even combatants will frequently **both** be downed. For a system whose stated range is "barroom brawls to pitched battles," this is uncontrolled mutual lethality, not tunable danger.

Worse, the `÷3` conversion **destroys the granularity the equipment chapter sells you.** Pre-conversion totals realistically span ~1–10; after ÷3 everything collapses into **1–3 Wounds.** Consequences:

- **Light (2) vs. Heavy (4)** weapon is usually a **0–1 Wound** difference after conversion.
- **A Fine weapon (+1 Base)** changes the result on a *minority* of rolls — most of the time it rounds away.
- **Armor is nearly cosmetic.** Heavy Armor (−3) removes ~1 Wound post-conversion, and the "minimum 1 damage" floor means even the heaviest armor never stops chip damage. The Light/Medium/Heavy choice rarely changes how many hits kill you.

You have an entire equipment + Quality subsystem (Fine/Superior/Legendary) whose modifiers are mathematically swallowed by the conversion. That's a lot of fiddly bookkeeping for outcomes that rarely move.

### 3.4 — Focus fire is a guaranteed kill (the shared-defense rule)

Per *Combat Flow*: a defender "rolls once and uses the same result against all attackers," and each attacker rolls separately. Stress test: **3 mooks attack 1 PC.** The PC makes **one** roll. If it lands below average (≈50% of the time), 2–3 attackers beat it; at ~2 Wounds each that's **4–6 Wounds = dead in a single round, from mooks.**

This is not a difficulty knob; it's a structural auto-kill. The single-defense-roll mechanic means **one bad d-roll = you get hit by everyone**, and with 5 Wounds that ends the character. Any tactically competent enemy side wins by simply ganging. There is no counterplay in the rules as written.

### 3.5 — There is no defensive option, so the death spiral is unavoidable

The action economy offers no "Defend/Dodge." Your choices when targeted are:
- **Attack back** → your attack roll doubles as your defense (full bonus), or
- **Do anything non-combat** → you're hit against a flat **DC 11** (strictly worse defense).

So the system *punishes* any non-aggressive action and offers no way to trade offense for survival. Combine with the **death spiral** (Injured −1, Critical −2 to *all* rolls): once you're hit, you roll worse, so you lose more opposed rolls, take more damage, and die faster. With 5 Wounds and 2-Wound hits you go Healthy → Critical in two hits, then fight at −2 right before death. There is no brake pedal anywhere in the chassis.

### 3.6 — "Resolve" is overloaded into three different things, two of which collide

The word **Resolve** simultaneously means:
1. **Social hit points** (you lose the argument at 0),
2. **The fuel for every Tier 2 / Specialization Ability** (1 each), and
3. *(terminology collision)* Hazards have a **"Resolve pool"** (5/10/20) that is really just HP, and Domains have **Sovereignty = "Domain Resolve."**

Problems:
- **The fuel/HP collision is a trap, not a tension.** A character who uses abilities in combat arrives at the next social scene **pre-damaged in the social track**, often through no social choice of their own. The book frames this as intentional ("The Resolve Tension"), but as written it mostly punishes ability-users with social death they can't see coming, and it makes Resolve impossible for players to budget across a session.
- **Social conflict has no default mitigation.** Composure defaults to **0**, so social MoS hits land unreduced — meaning **social duels deplete Resolve faster than combat depletes Wounds** for most characters (10–15 Resolve, ~3–4 damage/exchange, no armor → Shattered in 3–4 rolls). The stakes asymmetry (losing an argument vs. dying) is never reconciled.
- **The Hazard "Resolve" naming** forces readers to hold three meanings of one word at the table. This is gratuitous and fixable with a rename.

---

## 4. Major Gaps (system is incomplete here)

### 4.1 — Simultaneous declaration has no procedure for *who declares first*
"Intents are stated openly" and "simultaneous," but humans declare in sequence and later declarers get free information. There is no rule for declaration order (secret/written? NPCs first? players first?). In a system where the *entire* combat structure is declare-then-pair-off, this is a load-bearing omission. As written, table arguments are guaranteed.

### 4.2 — Movement vs. melee range timing in simultaneous resolution is undefined
If I declare "attack the enemy in my Zone" and they declare "move to the next Zone," are they still in melee range when my strike lands? The rules say their action still completes (they move) *and* my attack resolves — but not whether range is checked at declaration or resolution. This determines whether melee can be escaped by simply declaring movement. Undefined.

### 4.3 — No worked examples anywhere
A rules-heavy, simultaneous, opposed-roll system with four economies ships **zero** end-to-end examples: no sample combat round, no social duel, no exploration Leg, no Domain turn. This is the single biggest usability gap. Designers underestimate how much simultaneous resolution needs a walkthrough.

### 4.4 — Baseline subsystems are missing
- **Stealth / Perception** resolution is never specified (the *Infiltration* skill and *Ambush* ability exist, but there's no baseline "how do I sneak/spot" rule, including surprise at scene start).
- **Surprise / initiative-equivalent** for who-acts-when at the *start* of a fight.
- **Falling, fire, environmental, and improvised damage** have no guidelines (the GM has no damage anchor outside weapons).
- **Long-term injury / downtime healing** beyond rests; no lingering consequences for hitting 0 Wounds and surviving.
- **Loot / carrying capacity** — the Supply Die abstracts consumables, fine, but there's no rule for hauling treasure or gear weight.
- **Zone count guidance** — ranged rules reference "adjacent / 2 Zones / beyond," but nothing tells a GM how many Zones a typical encounter should have.

### 4.5 — Vessels are a stub
"Attribute Overlay replaces your Attributes; you add your Skills." But: only the pilot rolls? What do passengers/crew *do* on their turns? How does a vessel's Wound track interact with the Crew Hit rule across multiple PCs? One paragraph cannot carry a vehicle subsystem.

### 4.6 — The Domain layer is a different game wearing the same coat
- **Two HP tracks at mismatched scales.** Sovereignty is **20**, but the actions that damage it (Espionage, Levy, failed Decree) chip **1** at a time → ~20 hits to topple a domain via influence. Meanwhile Stability is **5 boxes** and *Campaign* deals MoS via the Wound-Conversion table → military action kills a domain in **~2–3 hits.** The two victory paths are off by an order of magnitude.
- **Treasury economy is indeterminate.** Most actions require a Treasury roll (shrink on 1–2), and the Treasury Phase grows it on a DC 11 success. Whether the economy trends up or down over a campaign is not derivable from the text. An economic subsystem you can't forecast is unfinished.
- **No worked Domain turn, no example conflict.** The whole part reads as a bolt-on that hasn't been played.

### 4.7 — Influence Tracker pacing is broken-long
100-point pool, move ≈ MoS (3–4) per success, first to 51. Both factions drain Undecided (~7/round combined); a 60-point Undecided pool takes **~8–9 rounds just to empty**, then *more* to reach 51 — a **10–15 round** social minigame. That is longer than most groups will tolerate for a single conversation. Either the pool is ~3× too large or movement is ~3× too small.

---

## 5. Minor Issues & Polish

- **Wound Conversion table truncates at "7–9 → 3"** with no rows above 9. The formula (`÷3 round up`) is stated, so 10+ is derivable, but the truncated table reads like a cap and will cause table confusion. Either continue the rows or label it "(and so on)".
- **"Untrained" skill bonus is never stated.** The Attribute scale defines Untrained +0, but the *skill* section only gives Apprentice +1 / Trained +2. Spell out that using a skill you lack adds +0 (and confirm whether some skills are untrained-impossible).
- **Stacking bonuses are uncapped.** Momentum (+3) + Coordinated Assault (+2) + Aid (+2) + Superior (+1) = **+8**, which on 3d6 is an auto-win *and* near-auto-crit. With no cap, the system has blowout rounds baked in. Consider a cap (e.g., max +5 situational) or a diminishing-returns rule.
- **Aid is underpriced for its cost.** Spending your whole Action for an ally's **+2** is almost always worse than attacking in a system where an attack removes 40% of a health bar. Aid (and even *Tactical Directive*'s +3) will be a trap option. Either cheapen Aid (Minor Action?) or make it scale.
- **"Tie goes to defender/status quo"** is clean, but ties are **~9%** of even matchups — frequent enough that the rule should also state what happens to tier effects on a tie (presumably none; say so).
- **Critical Failure (nat 3–5) overrides a winning margin.** ~4.6% per roll, across many rolls per fight, means several "you had the better total but botch catastrophically" moments per session. Defensible as drama, but in an *already* lethal system it stacks feel-bad onto feel-bad. Flag for intent.
- **"Does not work on Bosses"** (Nerve Strike, Terror) references a GM-facing tier the *players* can't see, so the ability can whiff invisibly. Give players a fictional tell, or reframe the limiter.

---

## 6. Ability-Specific Findings

- **Last Stand (Command, listed Tier 2) says "Passive, no Strain cost."** This directly contradicts the Strain rules ("all Tier 2 Abilities cost 1 Resolve"). Either it's not Tier 2, or it costs Strain. Pick one; as written it's a rules contradiction.
- **Riposte (Swordsmanship T1)** deals 1 Wound to *any* opponent who beats you, **no cost, no cap, no limit.** Against multiple attackers it reflects a Wound to *each*, turning the focus-fire auto-kill (3.4) into a mutual-kill — and it's a *Tier 1, no-Strain* ability. Wildly efficient; needs a per-round cap or a cost.
- **Trailblazer (Fieldcraft T2)** auto-succeeds *any* Simple exploration Leg, deleting an entire pillar's rolls for that character. Combined with how often Legs are "Simple," this trivializes exploration. Narrow it (once/scene, or only specific terrain).
- **Resuscitate (Medicine T2)** revives the dead once/session. In an already-lethal combat math, this makes a Medicine character close to mandatory and warps party composition. Re-examine alongside the lethality fixes.
- **Dismantle / Bypass / Siege Breaker (Engineering/Infiltration)** auto-trivialize Hazards (auto-destroy Minor; 5+Cunning to Standard). Given Hazards already fall in ~1–2 rounds with a 4-PC party (Major = 20 "Resolve" ÷ ~14/round), Hazards may be a non-threat for any party with these. Re-tune Hazard pools upward *and* gate the abilities.
- **Narrative "declare a fact" abilities** (Forbidden Knowledge, Ancient Secrets, Leverage Network) are tonally distinct metacurrency powers with only soft (once/scene-session) limits. Fine, but they live in the same list as tightly-costed tactical powers and will be judged inconsistently by GMs. Consider flagging them as a separate "narrative" ability class.

---

## 7. Prioritized Actionable Items

### P0 — Must fix before the system is playable as intended

**A0. Re-tune the tier thresholds for opposed-roll variance.** *(fixes 3.1, partly 3.2)*
Pick one:
- **Cleanest:** Crit **only** on natural 16–18; Crit-Fail only on natural 3–5. Drop margin-based crits entirely. This makes crit ≈ 4.6% in *both* opposed and fixed-DC modes (perfect symmetry, one fewer calculation). Keep Standard vs. Cost on margin if you still want messy close wins.
- **If you want skill to produce blowouts:** keep margin-crit but raise the opposed threshold to **MoS 7+** (≈5% absolute, matching DC-mode). Document that opposed and DC modes use different margin numbers *because* of variance.

**A1. De-lethalize combat and make gear matter.** *(fixes 3.3)*
The `÷3` conversion is the culprit. Options, roughly in order of preference:
- **Decouple damage from MoS:** damage = `Weapon Base − Armor` (Wounds direct, small numbers), and let MoS instead pick the *tier benefit* (crit/condition), not pump raw damage. This restores weapon/armor meaning and removes the luck-dominated spikes.
- **Or** raise Wounds to ~8–10 and use **raw** `Base + MoS − Armor` (no ÷3) so armor and weapon tiers register at full granularity.
- Either way, **make Armor reduce *Wounds*, not pre-conversion points**, so Heavy actually feels heavy, and reconsider whether "minimum 1 always" should apply to *every* hit or only to hits that beat armor.

**A2. Kill the focus-fire auto-kill and add a real defense.** *(fixes 3.4, 3.5)*
- Add a **Defend/Full Defense action**: spend your Action to roll defense at full bonus **+ a bonus** (e.g., +3) against all attackers, doing nothing offensive. Gives the brake pedal the chassis lacks.
- And/or **cap simultaneous incoming hits** or apply **diminishing returns to ganging** (e.g., 2nd+ attacker on the same target this round takes −2), so a single low defense roll isn't an instant death sentence.
- Reconsider the death-spiral magnitude (−1/−2 to *all* rolls) once lethality is lower; it may be fine, but only after A1.

**A3. Split "Resolve" and rename the collisions.** *(fixes 3.6)*
- Rename Hazard **"Resolve" → "Integrity"** (or "Toughness"). One word, one meaning.
- Decide deliberately whether ability fuel and social HP are the same pool. If they stay shared, give players a **visible budget rule** and **default Composure** (even Composure 1) so social conflict has the mitigation combat has. If they shouldn't be shared, give abilities a separate small pool (e.g., "Focus") and keep Resolve as pure social HP.

### P1 — Fix before wider playtest

- **B1.** Add a **declaration-order procedure** for simultaneous intent (recommend: secret/simultaneous reveal, or fixed "NPCs declare first, then players"). *(4.1)*
- **B2.** Define **range-check timing** for movement vs. melee in the simultaneous step. *(4.2)*
- **B3.** Re-scale the **Influence Tracker**: cut the pool to ~30–40, or set the win threshold as a *net swing* (e.g., +15 over rivals), or move `MoS×2` baseline. Target a 4–6 round scene. *(4.7)*
- **B4.** Re-scale **Domains**: bring Sovereignty down to the chip-damage scale (e.g., ~6–8) *or* make influence actions hit harder; and write the **Treasury economy** so its trend is forecastable. Add one worked Domain turn. *(4.6)*
- **B5.** Fix the **Last Stand Tier-2/no-cost contradiction**; cap **Riposte**; narrow **Trailblazer / Dismantle / Bypass**. *(Section 6)*
- **B6.** Add the missing **baseline subsystems**: Stealth/Perception, Surprise, environmental/improvised damage anchor. *(4.4)*

### P2 — Polish / completeness

- **C1.** Extend or annotate the **Wound Conversion table** past 9. *(5)*
- **C2.** State the **Untrained skill = +0** rule explicitly. *(5)*
- **C3.** Add a **situational-bonus cap** or diminishing-returns rule. *(5)*
- **C4.** Re-price or re-cost **Aid**. *(5)*
- **C5.** Write **worked examples** for each pillar (this will surface more bugs than any review). *(4.3)*
- **C6.** Flesh out **Vessels** (crew actions, multi-PC interaction). *(4.5)*
- **C7.** Give player-visible tells for **"doesn't work on Bosses"** abilities. *(5/6)*

---

## 8. The One-Sentence Verdict

**The Ortocorda Engine has a genuinely good identity and an excellent risk mechanic (Strain) wrapped around a resolution core whose variance, lethality, and pillar-economy fragmentation contradict the elegance it promises — it is a strong second draft that has clearly not survived contact with a calculator or a focus-firing GM, and every P0 item above is a number-tuning problem, not a concept problem, which is the good news.**

---

## Appendix: Key Numbers Used in This Audit

- **3d6:** range 3–18, mean 10.5, SD ≈ 2.96. P(nat 16–18) = 10/216 ≈ **4.6%**; P(nat 3–5) = **4.6%**.
- **Opposed roll (D = A−B):** mean 0, SD ≈ **4.18**. P(tie) ≈ **9.3%**; each side wins ≈ **45.4%**.
- **Win-tier split, even opposed match:** Cost (1–2) ≈ 39% · Standard (3–4) ≈ 30% · Crit (5+) ≈ 31% of wins.
- **Absolute crit rate:** vs. opponent ≈ **14%**; vs. DC 11 ≈ **4.6%** (~3× gap).
- **Lethality:** clean Standard hit (Base 3, MoS 3–4, no armor) → 6–7 dmg → **2–3 Wounds** of 5. Heavy Armor reduces ~1 Wound post-conversion.
- **Focus fire:** 3 attackers vs. 1 defender's single roll → defender below-average ~50% of the time → 4–6 Wounds → dead in one round.
