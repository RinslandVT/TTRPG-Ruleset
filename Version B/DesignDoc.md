# Ortocorda — Design Document (Version B)

> **System frame:** 3d6 · three attributes · three pillars.
>
> **Status:** Design planning. This document defines the *intent and shape* of the system,
> not the final rules text. Decisions marked **[OPEN]** still need a call from the designer.

---

## 1. Design Pillars (non-negotiable goals)

These are the five constraints the system exists to satisfy. Every later decision is checked against them.

1. **One die mechanic: 3d6, opposed.** Two sides roll `3d6 + a small modifier`; higher total wins. Nothing else resolves anything.
2. **As simple as mechanically possible.** A new player should learn the whole core in five minutes. Vocabulary is kept tiny. No subsystem is added if a clarified use of the core roll would do the job.
3. **Three pillars, one engine.** Combat, Social, and Exploration are *the same procedure* wearing three costumes — not three minigames stapled together.
4. **Horizontal growth, not vertical.** Characters grow by gaining *options* (abilities, tags, approaches), almost never by raising numbers. The math stays inside a narrow band for the life of a campaign.
5. **Setting-agnostic.** No genre is baked in. Stone-age, space opera, cyberpunk, high fantasy, and modern thriller all run on the unchanged core; only the descriptive skin changes.

### Anti-goals (what we deliberately will NOT build)
Learning from the prior, heavier track (Version A grew into 20+ interacting subsystems):

- No stat treadmill (`+1` per level).
- No exhaustive equipment/spell catalogs. Gear is **tags**, not stat blocks.
- No per-pillar exception engines. If a rule only works in combat, question it.
- No "perfect balance." We want *legible danger and meaningful choice*, not a spreadsheet.
- No deep tactical-grid simulation. Position uses **lightweight abstract zones** (a few named areas you
  can move between), so a table can push minis around for the gist — but never a measured grid.

---

## 2. The Core Mechanic (the entire engine)

```text
3d6 + Attribute (+2 if Trained) + situational vs.  Opposition
```

- **Opposition** is *either* another character's roll (a true opposed contest) *or* a static
  **Passive value** when no one is actively resisting.
- **Higher total wins.** Ties go to the defender / status quo (the actor failed to change things).
- **Margin = magnitude.** *How much* you win by sets *how much* happens (see §4).

### Why 3d6
A bell curve centered on **10–11** (avg 10.5). Average results dominate, extremes are rare,
and a `+2` is a *real* swing. This is what lets us keep modifiers tiny (Pillar 4) while still
making competence felt.

### Passive Opposition (acting against the unresisting world)
When there is no active roller, the target value is:

```text
Passive = 10 + relevant Attribute (+2 if it would be Trained / defended)
```

> **Design note (lesson carried from Version A):** Do **not** use a single flat DC (e.g. "DC 11")
> for everything. A flat DC makes a master and a novice equally easy to act against, which becomes
> an exploit. Tying passive difficulty to the target's own Attribute generalizes cleanly: an
> unremarkable obstacle sits at 10; a formidable one rises with its stats. This costs nothing in
> complexity and removes a whole class of degenerate play.

### Criticals — triples only **[LOCKED]**
**Triples are the only special dice result.** Rule-of-three flavored, rare (~2.7% total), zero lookup.
- **Triple 6 (and other high triples — 5s, 4s — at GM call):** critical — best outcome, **+1 magnitude**
  and/or a free rider effect (a condition, an opening, position).
- **Triple 1:** a mishap/complication *in addition to* the normal win/lose result.
- A triple resolves *on top of* the normal margin comparison — it never overrides who won/lost, it
  decorates the result. (A triple-1 that still wins the contest: you win, but with a complication.)

There is **no automatic critical failure on a low roll.** A bad roll simply loses; severity is set
by the *winner's margin*. (Version A spent enormous effort untangling a "natural low = auto-lose"
rule that contradicted the winner/loser model. We avoid it by construction.)

---

## 3. The Three Pillars as One Procedure

This is the heart of the design. **Every conflict is the same loop:**

> Opposed 3d6 rolls drain a **Track**. When a Track hits 0, the conflict **resolves**.

Only three things change between pillars: the name of the Track, what draining it means, and the default Attribute.

| Pillar | The Track (depletes to 0) | Default Attribute | "Resolution" at 0 means | Bad rolls cost you |
|---|---|---|---|---|
| **Combat** | **Body** (injury) | Vigor | Downed: out of the fight (dead/captured/fleeing per fiction) | Body |
| **Social** | **Composure** | Presence | You yield: concede, agree, break, or withdraw | Composure |
| **Exploration** | **Hazard** (the obstacle's integrity) | Wits | The hazard is overcome / route opened / mystery cracked | Supply, Body, or time |

Key unifying claims:
- The hazard/opponent/rival in all three is **"a thing with a Track and a Passive value."** A locked vault, a blizzard, a duke in a debate, and a swordsman are mechanically the same kind of object.
- **Margin drains the Track** identically in all three (see §4). You learn it once.
- A character's **Body, Composure** are their own personal Tracks; **Hazard** belongs to the obstacle (it is *not* the character's HP — keeping environmental challenge structurally distinct).

### Cross-pillar texture (so 3 stats aren't 3 silos)
Each pillar has a *default* Attribute but others apply when the **approach** changes:
- **Combat:** Vigor (melee/force) · Wits (ranged/tactics/aim) · Presence (command/intimidate).
- **Social:** Presence (sway/inspire) · Wits (deceive/read/negotiate) · Vigor (intimidate/endure).
- **Exploration:** Wits (search/navigate/lore) · Vigor (climb/endure/force) · Presence (parley with locals).

This gives every Attribute a use in every pillar without adding a single rule.

---

## 4. Margin → Magnitude (one table for the whole game)

```text
Win by 0–4   →  1 hit  (drain Track by 1)
Win by 5–9   →  2 hits (drain Track by 2)
Win by 10+   →  3 hits (drain Track by 3)
Triple (crit) →  +1 hit and/or a rider effect (condition, position, opening)
```

- "Hit" is the universal currency: 1 hit = 1 Body, 1 Composure, or 1 Hazard, depending on the pillar.
- **Standard Tracks are small** (target: a serious conflict resolves in ~3–5 exchanges).
  - Standard character **Body 5**, **Composure 5**.
  - Standard Hazard **8**; minor 3; major 12 (or phased) — sized by *desired scene length*, not a fixed scale (see §14.6 for the sim-calibrated table).
- Equipment/ability **riders** (a knife adds Bleed, a threat adds Fear, a tool adds a re-roll) attach to
  hits without changing the math. This is where weapons/spells/gear get their identity — flavor and
  riders, **not** bigger damage numbers (keeps Pillar 4 intact).

> **[OPEN]** Exact band widths (0–4 / 5–9 / 10+) and Track sizes are the primary playtest dial.
> The principle is fixed; the numbers are tunable.

---

## 5. Characters

A character is intentionally a small sheet:

### Attributes (the only numbers that ever scale, and barely)
Three, ranged **−1 to +3**, assigned at creation (suggested array: **+2 / +1 / 0**).
- **Vigor** — force, body, physical power and endurance.
- **Wits** — perception, intellect, cunning, reflexes.
- **Presence** — charisma, will, command, social force.

Attributes are **mostly fixed for the campaign.** At most, a long campaign grants **one** Attribute
bump at a major milestone (optional). Growth is not supposed to live here.

### Skills / Approaches (binary, not graded)
A short list of **Trained** tags (e.g. *Fight, Stealth, Lore, Persuade, Survival, Pilot…*).
- Trained in a relevant approach → **+2** to the roll. Untrained → no bonus (still roll).
- **Binary on/off**, never tiered. (Tiered skills are a stat treadmill in disguise — rejected by Pillar 4.)
- Skills are **descriptive and setting-flavored** — the list is swapped per setting; the +2 is constant.

### Abilities / Talents (THE progression) — *full framework in §11*
This is where ~95% of character growth happens, and it is all **horizontal**:
- An ability grants an **option**, not a bonus: a re-roll, a new action, a condition you can inflict,
  a way to ignore a specific rule, a rider on your hits, a reaction.
- Abilities are **functional and reskinnable** so they survive any setting (one "Blast" ability is a
  fireball, a shotgun, or a psychic scream depending on skin).
- Acquired at milestones. A character becomes *broader and more versatile*, not numerically bigger.
- **[OPEN]** Cap on abilities / "loadout" limits to prevent a long campaign accreting everything.

### A fuel resource — **Push [LOCKED]**
Stronger abilities cost **Push** so they're choices, not always-on — and so a character with a deep
ability list can't *spam* their best tricks, especially at higher levels.
- **Base pool = 2 Push.** It **refreshes per scene** (the default). The pool *grows at major milestones*
  (e.g. +1 at a few campaign breakpoints) — this is the one place an experienced character gets to do
  *more per scene*, and it's deliberately small and slow.
- **Two tiers of ability:**
  - **Knacks (free):** always available, no Push. Re-rolls, minor riders, situational competence.
  - **Powers (cost Push):** the strong, scene-bending stuff. 1 Push each (a top few may cost 2).
- This *is* the anti-spam lever: as a character grows horizontally they own *more* Powers, but the
  small per-scene Push budget forces them to pick *which* to fire each scene. Breadth grows; per-scene
  output stays bounded — exactly the horizontal-not-vertical goal.
- **Push as a team resource:** abilities may *give* Push to an ally (e.g. a fantasy bond/oath that
  transfers a point so a comrade can fire a clutch Power they couldn't afford). This makes Push a small
  currency of teamwork, not just a personal meter.
- **Refresh cadence is a Setting Dial:** per-scene by default; a grittier setting might refresh only on
  rest, a pulpier one might refresh faster or grant bonus Push on a triple.
- *Warning carried from Version A:* do **not** make the social Track (Composure) double as ability
  fuel — it created a punishing feel. Push is a **separate, dedicated pool.**

---

## 6. Setting-Agnostic Toolkit

The core never mentions a genre. Settings are produced by swapping **content, not rules**:

- **Skill list** — the Trained tags are a per-setting word list.
- **Gear = tags** — `[Reach]`, `[Loud]`, `[Armor]`, `[Concealable]`, `[Two-handed]`, each tag grants a
  small situational ± or unlocks an approach. No stat blocks, no price lists.
- **Abilities are described by function** ("inflict a condition at range," "move a Track by 2 once per
  scene") so any genre can name them.
- **A "Setting Dial" appendix** (later): lethality, tech/magic skin, tone — adjusted by tweaking
  Track sizes and which abilities exist, never the core loop.
  - **Lethality is the headline dial. The system leans *dangerous in tone*, but the default *mechanic* is
    defeat, not death.** Body 0 means Downed (at the victor's mercy: captured, beaten, driven off); a
    `[Lethal]` weapon tag or declared deadly stakes escalates that same Body 0 to death. So what "Body 0"
    means is set per setting — a sword duel leaves you Downed, a firefight is far more likely lethal —
    expressed *within* a setting through tags, so the same engine runs a cinematic swashbuckler and a grim
    modern thriller without touching the core. *(Tone is deadly-leaning; the mechanic is defeat-by-default,
    death-on-tag — keep the two distinct.)*

---

## 7. Worked Examples (proof the one engine covers all three)

**Combat.** Bandit (Vigor +1, Trained Fight) swings at a guard (Body 5).
Bandit rolls 3d6=11, +1, +2 = **14**. Guard defends 3d6=9, +1 = **10**. Bandit wins by 4 → **1 hit**.
Guard's Body 5 → 4. Knife rider: also Bleeding. Same loop repeats.

**Social.** Envoy (Presence +2, Trained Persuade) pressures a noble (Composure 5).
Envoy 3d6=12 +2 +2 = **16** vs noble 3d6=10 +1 = **11**. Win by 5 → **2 hits**. Composure 5 → 3.
Two more good exchanges and the noble yields.

**Exploration.** Party crosses a frozen pass (Hazard 8, Passive = 10 + 2 = 12).
Scout (Wits +2, Trained Survival) rolls 3d6=11 +2 +2 = **15** vs Passive **12**. Win by 3 → **1 hit**.
Hazard 8 → 7. A *failed* roll by another PC costs the party 1 Supply (or 1 Body in a deadly storm).
At Hazard 0 the pass is crossed.

> Same table (§4), same procedure (§3), three completely different scenes.

---

## 8. Open Decisions

### Locked
- ✅ **Crit mechanic:** triples only. *(§2)*
- ✅ **Fuel resource:** **Push** — base **2**, grows at milestones, **refreshes per scene** by default. Free Knacks vs. Push-costing Powers as the anti-spam lever. *(§5)*
- ✅ **Exploration model:** Hazard-as-opponent. *(§3)*
- ✅ **Margin bands & Track sizes:** 0–4 / 5–9 / 10+ and Body/Composure/Hazard = 5 — **adopted, pending a numbers sim** to confirm pacing before final lock. *(§4)*
- ✅ **Death/yield stakes:** **deadly-leaning in *tone*, defeat-by-default in *mechanic*** (Body 0 = Downed; `[Lethal]`/deadly stakes escalate to death), set **per setting** (and even per weapon/tag — a gunfight is lethaler than a duel of swords). A Setting Dial. *(§6)*
- ✅ **Position/range:** lightweight **abstract zones** (table-mini friendly, no grid). *(§1, §3)*
- ✅ **Starting loadout:** 2 Knacks + 1 Power, 3 Trained skills, array +2/+1/0 (or sharp +3/+1/−1), flat Body 5 / Composure 5, Push 2. *(§13)*
- ✅ **Exploration resources / Supply:** Hazards use a **Bite** on failed rolls (no core resource track); **Supply** is an optional survival Setting Dial. *(§14.7)*
- ✅ **Ability structure:** flat list + non-binding Theme tags + optional starter packs; no trees, no hard ownership cap. *(§11.6)*
- ✅ **Condition list:** locked at six (Bleeding, Exposed, Shaken, Pinned, Marked, Slowed) with one uniform clearing rule. *(§11.2)*
- ✅ **Push milestones:** three campaign Tiers — Push **2 → 3 → 4**; *Push-transfer* exists as the catalog ability **Lend Strength**, not a forced rule. *(§15)*

### Resolved by Monte Carlo sim (200k trials, `sim.py` / `sim2.py`)
- ✅ **Margin bands (0–4/5–9/10+), Body 5, the +4 cap, and triples all validated.** Party-vs-Boss(10) resolves in ~4.6 rounds with ~0.15 PCs downed — squarely on the 3–5 target. The +7 capped "nova" still needs ~4 attacks to drop Body 5 (no instant-delete). Triples land at 2.73% (crit 1.37%).
- ✅ **Hazard table rescaled** (Standard Track 5→8, Major 9→12, etc.) so stated pacing matches the sim. *(§14.6)*
- ℹ️ **Known feature:** a symmetric 1v1 duel runs ~6–7 rounds (longer than 3–5). Accepted by design — rare, and the extra length suits a climactic duel.

### Still open (not blockers)
1. **Live playtest** to confirm *feel* (the sim measures pacing, not fun).
2. **Catalog balance:** the ~30 abilities in §16 need a play pass to catch outliers.

---

## 9. Build Order (once decisions are made)

1. Lock the core roll, Passive, margin table, and crit rule (§2, §4).
2. Write the universal Conflict loop once; then a one-page skin per pillar (§3).
3. Define the character sheet: Attributes, Skills, the ability *format* (§5).
4. Author ~20–30 starter Abilities in functional language (§5, §6).
5. Tag-based gear list + a single example setting to pressure-test agnosticism (§6).
6. Playtest the OPEN numbers; tune Track sizes and bands only (§8).

---

## 10. Design Checklist (apply to every future change)

1. Does it still resolve with `3d6 + small modifier vs. opposition`? *(Pillar 1)*
2. Could a clarified use of the core roll replace this new rule? *(Pillar 2)*
3. Does it work the same way across all three pillars? *(Pillar 3)*
4. Does it add an *option* rather than a bigger *number*? *(Pillar 4)*
5. Is it free of genre assumptions (skinnable)? *(Pillar 5)*
6. What is the smallest version of this change that solves the problem?

---

## 11. Ability Framework & Starter Set *(expands §5)*

Abilities are the whole progression system, so their **format** matters more than any single ability.
The goal: every ability is built from a tiny shared vocabulary, written in genre-neutral engine
language, then *skinned*. Two designers (or a GM mid-session) should be able to author a new one in a minute.

### 11.1 The vocabulary (engine verbs)
Every ability is assembled from these verbs and nothing else. A small, closed set keeps the game
learnable and keeps abilities from inventing new subsystems (Pillar 2).

| Verb | What it does |
|---|---|
| **Re-roll** | Re-roll your dice (or one die) and keep higher; or force a foe to re-roll and keep lower. |
| **Boost** | A situational bonus, always in **+2 steps** (see modifier discipline below). |
| **Rider** | Attach an effect to your hits (a Condition, an opening, extra reach). |
| **Inflict** | Apply a **Condition** from the shared list (§11.2) without dealing a hit. |
| **Move a Track** | Deal extra hits, or **restore** points to Body / Composure / a Hazard you're shoring up. |
| **Bypass** | Ignore one rule, tag, or penalty (e.g. ignore Armor, ignore difficult terrain). |
| **React** | Act out of turn / interrupt — the only way to do something off your turn. |
| **Convert** | Roll a different Attribute than the pillar's default (justified by approach). |
| **Reach** | Affect more than one target, or act at range/scale you normally couldn't. |

### 11.2 The shared Condition list
Conditions work identically in all three pillars (a debate can leave you *Shaken*; so can a sword).
**Locked at six** *(closes §8 open item)* — kept deliberately small so every condition is memorable and
each ability/pillar can reference the same shared vocabulary:

- **Bleeding** — lose 1 from your Track at the start of your turn until tended *(ongoing)*.
- **Exposed** — attackers/opponents get **Boost (+2)** against you until your next turn.
- **Shaken** — you take **−2** on your own rolls until cleared.
- **Pinned** — you can't move or take the *Reach* part of actions; escaping is an action.
- **Marked** — the next hit against you deals **+1**.
- **Slowed** — you get an Action *or* a Move, not both, until cleared.

**Clearing a Condition** *(uniform rule, so we never need a per-condition exception)*: a Condition ends
when a fitting Knack/Power removes it, when you spend an Action to shake it off in a **beat of safety**
(GM's call), or when the scene ends. *Exposed* and *Marked* are self-clearing (they name their own window).

### 11.3 Ability format (the template)
```text
**Name**  ·  Knack (free) | Power (X Push)  ·  [pillar tags or “Any”]
When: <trigger — your action, a reaction, passive, once/scene>
Effect: <one or two engine verbs, in genre-neutral language>
Skins: Fantasy — …  ·  Sci-Fi — …  (· Modern/other — …)
```
Authoring rules:
- **Engine language only** in *Effect.* Genre objects (fireballs, blasters) live exclusively in *Skins.*
- **Knacks** are free, always-on options: re-rolls, small riders, situational competence. They should
  never end a scene by themselves.
- **Powers** cost Push and are the scene-benders. 1 Push standard; reserve **2 Push** for the few that
  refuse defeat, hit everyone, or rewrite a result.
- An ability grants an **option**, never a permanent number bump. There is no "+1 Body forever" — that's
  vertical growth and is out of bounds (Pillar 4).

### 11.4 Modifier discipline (so the 3d6 curve survives)
Abilities are the main source of bonuses, so the cap lives here:
- All situational bonuses come in **+2 steps** and **cap at +4 total** on any single roll
  (Attribute and the Trained +2 are *intrinsic*, not situational — they don't count against the cap).
- Penalties (Shaken, Exposed, wounds) are **never** capped — vulnerability stays dangerous.
- Only **one Boost from an ally** may apply to a given roll (no stacking buffs into a guaranteed win —
  the exact "nova" exploit that bit Version A).

### 11.5 Format examples (the full catalog lives in §16)
Two specimens to show the template in action; the complete ~30-ability catalog is **§16**.

```text
Cutting Remark  ·  Knack  ·  Social
When: On a Composure hit you land by 5+.
Effect: Rider — also Inflict Shaken.
Skins: Fantasy — a withering insult before the court.  ·  Sci-Fi — leak a damning record mid-negotiation.
```
```text
Blast  ·  Power (1 Push)  ·  Combat
When: Your action.
Effect: Reach — one attack roll vs. a whole group/zone; each target takes hits by your margin.
Skins: Fantasy — a gout of flame.  ·  Sci-Fi — a frag charge or scatter beam.  · (Psionic — a mind-spike.)
```

> **Agnosticism check:** every *Effect* is pure engine language — none names a genre object.
> Swap the *Skins* line and the same ability serves dragons, starships, or a corporate boardroom.
> That's the test every catalog entry must pass.

### 11.6 Structure decision — **flat list + thematic tags [LOCKED]**
- **No prerequisites / trees.** Trees fight three pillars at once (simplicity, setting-agnosticism, and the
  *feel* of horizontal growth) while their upsides — progression arc and designed synergy — are already
  covered by the **Push economy** and by breadth itself. *(closes §8 open item)*
- Instead, every ability carries a **non-binding Theme tag** (*Blade, Marksman, Guardian, Voice, Cunning,
  Pathfinder, Command, Adept*) plus pillar tags, so players can filter to a coherent kit in seconds.
- **Suggested "starter packs"** (a few pre-picked archetype kits) give new players the on-ramp a tree would,
  with none of the gating or genre lock.
- **No hard cap on abilities owned.** It isn't needed: free Knacks are situational, and Powers are throttled
  at the point of use by the small per-scene **Push** budget — the economy is the natural ceiling (§5).

### 11.7 Access model — **open access [LOCKED]**
**You always have access to every ability you own.** There is no prepared loadout, no daily list, no
"swap on rest." What you've earned is permanently available the moment its trigger comes up. Ownership
**never** gates use; instead, exactly **four** throttles do:

1. **Trigger** — every ability has a *When*. It is only usable when that condition occurs (a Reaction needs
   its prompt; *Press the Advantage* does nothing unless a foe is Exposed). This is the largest limiter and
   it costs nothing to adjudicate.
2. **Push** — Powers cost Push; Knacks are always free.
3. **Frequency** — the strongest few carry *once/scene*.
4. **Action economy** — one Action, one Reaction per round, one Move (§12.3).

**Why open access (not a loadout):**
- It is the **simplest** model — no prep step, no "I readied the wrong tool" feel-bad (Pillar 2).
- It makes breadth *the* reward: every ability earned permanently widens what you're **ready** for, which is
  the whole point of horizontal growth (Pillar 4). A loadout would blunt that — collecting a 12th ability
  shouldn't just mean benching your 3rd.
- It stays genre-neutral; prepared-loadout/spell-prep carries a specific flavor (Pillar 5).

**It does not cause option overload.** The *live* menu on any given turn stays small by construction: most
abilities are reactive/situational, so their trigger isn't active most turns, and the only proactive choice
each turn is essentially *"which Power, if any, do I spend Push on?"* — a 2–3 option decision at Push 2–4.
Breadth lives in *coverage across situations*, not in turn-by-turn overload.

> **Optional Setting Dial — Prepared Loadout:** a game that specifically wants prep-fantasy (a mage who
> memorizes a set of spells each day) may cap the number of Powers *ready* per rest. This is an opt-in
> flavor layer, never the default, and Knacks are never affected.

---

## 12. The Conflict Loop (universal procedure — first rules text)

> This is the spine all three pillars share, written as table-usable rules. It is the same loop
> every time; only the **Track** and the flavor change (§3).

**Not everything needs the loop.** Trivial or uncontested actions are a single roll and done
(§2). Run the Conflict Loop when a scene is *contested and the outcome matters* — a fight, a
negotiation you can lose, a dangerous crossing. The target length is **~3–5 exchanges**.

### 12.1 Frame the scene
The GM states two things:
- **The stakes:** which **Track** is in play and what hitting **0** means here (Downed? yields? hazard
  overcome?), tuned by the lethality dial (§6).
- **The zones:** **2–5 named areas** (the gate / the courtyard / the wall), sketched or described.
  Place each participant in a zone.

### 12.2 Order of action
- **Tense scene** (fight, chase, live hazard): each participant rolls **3d6 + Wits** once; act
  highest → lowest; ties act together. Keep that order for the whole scene (roll once, not per round).
- **Conversational scene:** skip dice — go around the table or let the fiction decide who speaks.
  Strict order matters less when no one is bleeding.

### 12.3 On your turn
In any order you may take:
- **One Action** — the thing you roll for: attack, persuade, overcome a hazard, use a Power, **Defend**,
  or help an ally.
- **One Move** — shift to an **adjacent zone**. (*Pinned* = can't move; *Slowed* = Action **or** Move, not both.)
- **Free bits** — speak, drop an item, a quick gesture.

Across the round you also get **one Reaction** — a Knack or Power that triggers on someone else's turn
(*Foresight*, *Press the Advantage*). One per round unless an ability says otherwise.

**Start-of-turn upkeep:** resolve ongoing Conditions first (e.g. lose 1 to *Bleeding*), then act.

### 12.4 Zones & range
- **Same zone = Close** — melee, hand-offs, intimate words.
- **Adjacent zone = Near** — a thrown knife, a pistol, a shout.
- **Two+ zones away = Far** — rifles, long lines, ranged Powers.

Actions and gear state the range they need (a blade needs Close; *Blast* hits one whole zone). Closing
on a hostile or crossing dangerous ground can itself require a roll (the *Move* meets opposition).

### 12.5 The Exchange (the core roll)
When your Action meets opposition:
1. **Declare** the action and your **approach** — this fixes the **Attribute** used and whether you're **Trained** (+2).
2. **Roll** `3d6 + Attribute (+2 if Trained) + Boost` (Boost capped at +4, §11.4).
3. **Opposition** is one of:
   - the target's own roll — they **defend for free** (it is *not* their Action) with the fitting Attribute; or
   - a **Passive** `10 + Attribute` when the target can't or doesn't actively resist (surprised, unaware,
     inanimate, or a static Hazard).
4. **Compare totals.** Higher wins. A **tie** favors the defender / status quo — you failed to change things.
5. **Margin → hits** (§4): win by 0–4 → 1, by 5–9 → 2, by 10+ → 3. Apply hits to the relevant **Track**.
6. **Triples decorate** (§2): a high triple adds +1 hit or a rider; triple-1 adds a complication. Triples
   never change *who* won.
7. **Apply riders / Conditions** from gear or abilities.

### 12.6 Defending, and the Defend action
You always get a **free defense roll** when targeted — that *is* the opposed contest, and it costs you
nothing. If you want to do more, spend your **Action to Defend**: until your next turn you gain **Boost
(+2)** on defense, or extend cover to an ally / your zone (GM's call). Defend is a real tactical choice,
never mandatory.

### 12.7 Ending the loop
The scene resolves when **any** of these is true:
- a Track hits **0** (a combatant Downed, a target yields, a Hazard overcome), or
- one side **can't or won't** continue, or
- the fiction reaches its decision point.

If players are repeating the same action with no new pressure, **cut to the result** — the loop has
done its job.

### 12.8 Push & scene economy
**Push refreshes at the start of each scene**, not each round (§5) — spend it on Powers anywhere in the
loop. Conditions marked *ongoing* tick at the top of your turn; those marked *until cleared* persist
across rounds until an ability or a beat of safety removes them.

### 12.9 The same loop, three skins
- **Combat** — Track: each side's **Body**. Attacker rolls; the defender defends free; melee needs Close,
  guns reach Near/Far. At **Body 0 → Downed** (lethal-by-default per §6).
- **Social** — Track: the target's **Composure**. The speaker rolls (Presence, or Wits/Vigor by approach)
  vs the target's resist roll or Passive `10 + Presence`. "Zones" can model debate positions or just be
  dropped. At **Composure 0 → the target yields**. *(PC agency: a PC reduced to Composure 0 yields the
  contest, but the **player** authors how — concede, withdraw, or take a cost — and is never told what to
  believe. Social pressure moves the scene, not the character's mind.)*
- **Exploration** — Track: the **Hazard's** integrity. PCs roll vs the Hazard's **Passive**; a static
  hazard doesn't roll back, and failed rolls instead cost the party (Body / Supply / time). A *dynamic*
  hazard (a hunting beast, a closing trap) takes turns and rolls like a combatant. At **Hazard 0 → overcome**.

> **Verb check (why we did this first):** writing the whole loop required **no new ability verbs** beyond
> the §11.1 set — *Move* and *Defend* are structural turn elements, and "help an ally" is just the **Boost**
> verb pointed at someone else. The vocabulary is complete; the full ability set can be authored against it.

---

## 13. Character Creation (one page)

A whole character is **three Attributes, three Skills, three starting Abilities, and a concept.** The
rule of three runs through the sheet on purpose; it keeps creation to a few minutes and the sheet to a
note card.

### Step 1 — Concept (one line)
Answer one genre-neutral prompt: *who are you, and what do you reach for when things go wrong?*
("A disgraced duelist who talks first and cuts second." "A salvage pilot who trusts machines over people.")
The concept guides your Skill and Ability picks and gives the GM a handle. No mechanics yet.

### Step 2 — Attributes
Assign the standard array to **Vigor / Wits / Presence**:

```text
Default array:  +2 / +1 / 0
Sharp variant:  +3 / +1 / −1   (one peak, one competent, one real weakness)
```

Attributes are nearly fixed for the campaign (§5). Pick the array that fits the concept; the Sharp
variant trades safety for a standout strength and is great for setting-agnostic archetypes.

### Step 3 — Tracks (the same for everyone)
```text
Body 5 · Composure 5
```
Tracks are **flat for all characters** — they do **not** scale with Attributes. (A tough character isn't
*harder to drop*; they're *better at not getting hit* — that's what high Vigor already does on the
defense roll. Flat Tracks keep every conflict in the 3–5 exchange band regardless of build, and keep the
math narrow — Pillar 4.) *Optional dial: a grittier setting may set Body 4; a pulpier one, Body 6.*

### Step 4 — Skills (choose 3 Trained)
Pick **three** Trained skills from the setting's list (Fight, Stealth, Lore, Persuade, Survival, Pilot…).
Trained = **+2** when relevant; binary, never tiered (§5). At least one should flow from your concept.

### Step 5 — Abilities (your starting kit)
Take **2 Knacks + 1 Power** (§11). This is enough to *feel* distinct turn one without spending the
character's whole growth budget on day one — leaving real room for horizontal progression to matter.
Choose from the lists in §11.5 (or build new ones to format). The Power sets your signature move.

### Step 6 — Push
```text
Push 2  (refreshes each scene)
```

### Step 7 — Gear (tags, not stats)
Take a few items described by **tags** (§6): a `[Lethal]` sidearm, `[Reach]` polearm, `[Armor]` vest,
`[Concealable]` tool. Name **one signature item** tied to your concept. Tags grant small situational
effects or unlock approaches — they never inflate the core numbers.

### Step 8 — Bonds (optional, recommended)
Write **one connection to another PC** ("I owe them my life") and **one drive** ("clear my family's
name"). Bonds are the natural hook for *Push-transfer* (§5) and for the GM to apply pressure across all
three pillars.

### Your static numbers (derived once, never roll for them)
Your **Passive defenses** — what others roll against when you aren't actively resisting — are just:
```text
Passive (physical)  = 10 + Vigor
Passive (mental)    = 10 + Presence
Passive (awareness) = 10 + Wits
(+2 to any of these while you're Trained in a fitting defense, or you've taken the Defend action.)
```

### Worked example — "Sera Vane," built once, reskinned for free
```text
Concept:    A disgraced duelist who talks first and cuts second.
Attributes: Presence +2 · Vigor +1 · Wits 0   (default array)
Tracks:     Body 5 · Composure 5
Skills:     Fight, Persuade, Streetwise   (Trained, +2)
Abilities:  Knack Cutting Remark · Knack Press the Advantage · Power Rally (signature)
Push:       2
Gear:       a [Reach] rapier (signature), [Concealable] dagger, fine [Armor:1] coat
Bonds:      "I owe Kerrin my life." / Drive: "clear my name at court."
Passives:   physical 11 · mental 12 · awareness 10
```
*Reskin to sci-fi without changing a single number:* the rapier becomes a `[Reach]` shock-baton, the
coat a `[Armor]` mesh-weave, *Cutting Remark* a leaked data-packet, "court" a corporate board. Same
character, same math — proof of Pillar 5.

> **Decision locked:** starting loadout = **2 Knacks + 1 Power**, **3 Trained skills**, array **+2/+1/0**
> (or sharp **+3/+1/−1**), flat **Body 5 / Composure 5**, **Push 2**. *(closes §8 open item 1)*

---

## 14. The Exploration Pillar (Hazards in depth)

Exploration is the least conventional pillar, so it gets the most careful treatment. The promise: it
runs on the **exact same Conflict Loop** (§12), with the obstacle standing in for the opponent.

### 14.1 What exploration covers
Travel pressure, dangerous terrain, traps, environmental threats, stealth/infiltration, searching,
discovery, and "crack the mystery / open the way" challenges. It is **more than a single skill check**
but **lighter than a minigame** — a contested scene with a Track, nothing more.

### 14.2 Anatomy of a Hazard
A Hazard is just *"a thing with a Track and a Passive"* (§3), plus one piece combat already has implicitly —
a way to **hit back**. Four stats, all optional to improvise:

```text
Track    — integrity to overcome (reduce to 0 = the Hazard is beaten)
Passive  — the value your rolls must beat = 10 + difficulty (0 / +2 / +4)
Bite     — what a FAILED roll costs you (the Hazard's "attack"): a Condition, 1 Body, or lost ground/time
Traits   — 0–2 fictional notes that gate approaches or modify rolls ("sheer ice," "needs light," "two-stage lock")
```

> **Why "Bite" matters.** In combat, attacking exposes you to being hit back; that risk is what makes the
> Loop tense rather than a chore. A static obstacle has no turn of its own, so we bake its retaliation into
> the Bite — *you* roll, and a failure is when the Hazard "lands a hit." This makes a vault door mechanically
> symmetric with a swordsman **without adding a subsystem** (Pillar 2).

### 14.3 Running a Hazard (it's just §12)
1. Frame it: state the Track, Passive, Bite, and any Traits; describe the zones if movement matters.
2. Each round, PCs take turns (§12.3). A PC acting against the Hazard makes an **Exchange** (§12.5)
   `3d6 + Attribute (+2 Trained) + Boost` **vs the Hazard's Passive**.
   - **Win:** deal hits to the **Track** by margin (§4).
   - **Tie:** no progress; status quo.
   - **Lose:** the Hazard's **Bite** lands on the actor (or the party, per its fiction).
3. At **Track 0**, the Hazard is overcome — the pass is crossed, the vault opens, the mystery breaks.

### 14.4 The distinct-approaches rule (keeps it fiction, not arithmetic)
In a single round, **only distinct, fictionally-justified approaches damage a Hazard.** Three PCs cannot
all "chop the same vines" for triple progress — but one *cutting a path*, one *scouting the safe route*,
and one *watching for the predator* are three real angles and all contribute. This is the core anti-degenerate
rule of the pillar: it forces players to describe *different things* and keeps scenes fictional. PCs without
a fresh approach can still **help** (Boost an ally), **Defend** (cover against the Bite), or reposition.

### 14.5 Static vs. dynamic Hazards
- **Static** (a blizzard, a ravine, a locked vault, a cipher): takes **no turn**. It only acts through the
  **Bite** when a PC fails. Most Hazards are static.
- **Dynamic** (a hunting beast, a rising flood, a collapsing temple, a closing patrol): takes a **turn in the
  order** (§12.2) and acts on it — applying its Bite to targets in threatened zones, or **rolling like a
  combatant** vs a PC's Passive defense. A purely creature threat can simply use combat rules with **Body**
  as its Track; an *environmental* dynamic Hazard keeps a Hazard **Track** you reduce to shut it down.

### 14.6 Sizing a Hazard (by desired scene length, not a fixed scale)
```text
Hazard      Track          Passive   Bite (on a failed roll)                 ≈ Exchanges
Minor       3              10        lost time / ground, or a soft setback   1–2
Standard    8              12        a Condition, or 1 Body                   3–5
Major       12 (or phased) 14        1–2 Body, or a harsh Condition           5+
Epic        phased gates (~6 each, behind fictional unlocks)  14–16   2 Body / severe   set-piece
```
*Sizing principle:* pick the Track from how long you want the scene to run, then set Passive/Bite from how
*dangerous* it should feel. A higher Passive means rarer wins (slower) **and** more Bites (more dangerous) —
so raise it deliberately. **Epic Hazards never use one giant pool** (a whole party crawls against a 16+
Passive); build them as 2–3 gated phases behind fictional keys. *(Track sizes calibrated by Monte Carlo
sim against the 3–5 exchange target, assuming 2–3 distinct approaches per round — see §8.)*

### 14.7 Failed rolls, and the Supply dial **[decision]**
**Default: no separate resource track.** A failed roll triggers the Hazard's **Bite** directly — a
Condition, 1 Body, or lost time/ground. This is the simplest model and keeps the sheet to its three Tracks.

**Optional — Supply (a Setting Dial for survival/wilderness play):** a single **party** pool (start ~6)
that travel and many Bites drain *instead of* Body. At **Supply 0**, Bites hit Body directly and the party
is *Worn* (−2 to recover Conditions) until resupplied. Turn this on for gritty survival games; leave it off
for pulp or intrigue. *(Resolves §8 open item 4: Supply is optional, not core.)*

### 14.8 Journeys (chaining Hazards)
A long trek is a **sequence of Legs**, each Leg a single Hazard (usually Minor or Standard). The party
spends Body/Conditions/Supply across the chain, so attrition — not any one roll — is the real pressure.
A journey ends at its destination Hazard (the mountain pass, the sealed gate) or when the party turns back.

### 14.9 Worked examples

**Static — The Frozen Pass.** `Track 8 · Passive 12 · Bite: 1 Body (frostbite) or Exposed · Traits: sheer ice, whiteout`
- *Scout* (Wits +2, Trained Survival): 3d6=10, +2+2 = **14** vs 12, win by 2 → **1 hit.** Track 8 → 7. ("Finds the lee of the ridge.")
- *Bruiser* (Vigor +1, no fitting Skill): 3d6=8, +1 = **9** vs 12, **loses** → Bite: takes **1 Body**, frostbitten.
- *Captain* (Presence +2) has no fresh approach this round, so **helps**: Boosts the Scout's next roll (+2).
- Round 2, the Boosted Scout rolls big (win by 6 → **2 hits**); Track 7 → 5. A few more good exchanges and the pass is crossed in ~3–4 rounds — on target, with a cost paid.

**Dynamic — The Flooding Cistern.** `Track 8 · Passive 12 · Bite: rising water deals 1 Body to everyone NOT in the high zone · Traits: takes a turn each round; valves in two zones`
- It acts in the order: each of its turns, the water rises — everyone in a low zone takes **1 Body** unless they spent a Move to reach the high ledge.
- PCs reduce the Track by *jamming valves* (Vigor vs 12), *reading the mechanism* (Wits vs 12), and *bracing a grate* (distinct approaches, §14.4). At **Track 0** the flow stops before it drowns the room.
- This is combat's rhythm exactly — a clock that *bites back on its own turn* — but the win condition is the Hazard Track, not anyone's Body.

> **Pillar check:** no new dice, no new resolution — Exploration is the Conflict Loop with the obstacle in
> the opponent's seat, a Bite standing in for the counterattack, and the distinct-approaches rule keeping it
> a story instead of a spreadsheet.

---

## 15. Advancement (horizontal, in three Tiers)

Growth is awarded as **Milestones** (GM-granted, roughly one per session or story beat). Each Milestone
spends as **either** a new **Ability** (any Knack or Power, §16) **or** a new **Trained skill**. That is the
whole engine of growth — you get *broader*, not numerically bigger.

Three campaign **Tiers** gate the only things that scale, and they scale gently:

```text
Tier 1 — Seasoned   (start)              Push 2
Tier 2 — Veteran    (~4–5 milestones)    Push 3
Tier 3 — Legendary  (~9–10 milestones)   Push 4
```

- **Push is the one "more per scene" lever**, and it moves only **2 → 3 → 4** across a whole campaign —
  enough that a Legendary character fires more Powers per scene, never enough to break the curve (§5).
- **Attribute growth is rare by design:** *at most one* +1 to a single Attribute across the entire campaign
  (offered at Tier 3, optional), and never above **+3**. This is the system's *only* vertical step, and it's
  a Setting Dial a grittier game can switch off entirely.
- **No ability cap** (§11.6): the Push budget already throttles how much you can *do* per scene, so owning a
  deep toolbox is fine — it just means more situational answers, which is the point.

> Net effect: a Tier 3 veteran of a long campaign has ~12–13 abilities/skills and Push 4, on the same
> Attributes and the same Body 5 / Composure 5 they started with. Breadth exploded; the math barely moved.

---

## 16. Ability Catalog (~30, grouped by Theme)

Format: **Name** — *Type* · *pillar* · trigger → effect (engine verbs). · *Skins.* Theme tags are
**non-binding** (§11.6): take from any theme in any order. ★ = appears as a recommended starter pack pick.

### Blade — close combat
- **Press the Advantage** ★ — *Knack · Combat* · React vs an Exposed foe → **Re-roll** your melee attack, keep higher. · *Fantasy: read the opening · Sci-Fi: strike the breached plate.*
- **Riposte** ★ — *Knack · Combat* · React when a foe **misses** you in Close → deal **1 hit** (Rider) back. · *Fantasy: parry-and-thrust · Sci-Fi: servo-fast counter.*
- **Cleave** ★ — *Power 1 · Combat* · On a winning melee hit → **Reach**: also deal 1 hit to a second foe in Close. · *Fantasy: a sweeping blow · Sci-Fi: a wide chain-blade arc.*
- **Disarming Strike** — *Knack · Combat* · On a melee win, instead of hits → **Inflict** Pinned, or **Bypass** (knock the weapon away, negating their next attack). · *Fantasy: bind the blade · Sci-Fi: slap the gun from their grip.*

### Marksman — ranged combat
- **Steady Aim** ★ — *Knack · Combat* · Spend your **Move** → **Boost (+2)** your next ranged attack this turn. · *Fantasy: draw a careful bead · Sci-Fi: paint the target.*
- **Pinning Shot** — *Power 1 · Combat* · On a ranged win → Rider: **Inflict** Pinned or Slowed. · *Fantasy: arrow through the cloak · Sci-Fi: a burst across the legs.*
- **Suppress** ★ — *Power 1 · Combat* · **Reach**: **Inflict** Exposed on every foe in one Near/Far zone until your next turn. · *Fantasy: a volley that makes them flinch · Sci-Fi: hose the doorway.*

### Guardian — defense & protection
- **Bodyguard** ★ — *Knack · Combat* · React when an ally in your zone is hit → take the hits instead. · *Fantasy: shield-brother · Sci-Fi: interpose your plate.*
- **Hold the Line** ★ — *Knack · Any* · While you **Defend**, allies in your zone share your +2 vs that threat. · *Fantasy: a shield wall · Sci-Fi: a deployable cover line.*
- **Second Wind** ★ — *Power 1 · Any* · Action → **Move a Track**: restore 2 Body to yourself and clear Bleeding. · *Fantasy: grit through the pain · Sci-Fi: a trauma-stim.*
- **Unbreakable** — *Power 2 · Any · once/scene* · React when a Track of yours would hit 0 → stay at **1** and shake off one Condition. · *Fantasy: refuse to fall · Sci-Fi: emergency reserves.*

### Voice — social influence
- **Cutting Remark** ★ — *Knack · Social* · On a Composure hit by 5+ → Rider: **Inflict** Shaken. · *Fantasy: a withering insult · Sci-Fi: a damning leak.*
- **Rally** ★ — *Power 1 · Any* · Action → **Move a Track**: restore 2 Composure to an ally (or clear Shaken) and **Boost** their next roll. · *Fantasy: a captain's exhortation · Sci-Fi: a steadying word over comms.*
- **Address the Room** — *Power 1 · Social* · **Reach**: make one social push vs a whole group's Passive instead of one target. · *Fantasy: a speech to the court · Sci-Fi: a station-wide broadcast.*
- **Composed** ★ — *Knack · Social* · **Bypass**: ignore Shaken on yourself; reduce the first Composure hit you take each scene by 1. · *Fantasy: serene discipline · Sci-Fi: a negotiator's trained calm.*

### Cunning — guile & wits
- **Read the Room** ★ — *Knack · Social/Exploration · once/scene* · Ask the GM one true thing about a person, group, or place. · *Fantasy: a courtier's eye · Sci-Fi: a tac-scanner overlay.*
- **Feint** ★ — *Knack · Combat/Social* · **Convert**: roll Wits for one attack or push; on a win, **Inflict** Exposed instead of extra hits. · *Fantasy: a false opening · Sci-Fi: spoofed telemetry.*
- **Misdirection** ★ — *Power 1 · Any* · React when targeted → **Bypass**: redirect the hostile action to another valid target you can point to. · *Fantasy: slip behind the guard · Sci-Fi: an ECM decoy.*
- **Foresight** — *Power 1 · Any* · React when a foe beats you → **Re-roll**: they re-roll, keep the lower. · *Fantasy: a flash of danger-sense · Sci-Fi: a predictive assist.*

### Pathfinder — exploration & survival
- **Sure-Footed** ★ — *Knack · Exploration* · **Bypass** the first terrain **Bite** the party takes each scene. · *Fantasy: a veteran mountaineer · Sci-Fi: mag-boots.*
- **Scout Ahead** ★ — *Knack · Exploration · once/scene* · Learn one of a Hazard's stats (Track, Passive, or Bite) before engaging. · *Fantasy: read the trail · Sci-Fi: a recon drone.*
- **Trailblazer** — *Knack · Exploration* · In one **declared** specialty environment you're always Trained (+2) and your approach there always counts as **distinct** (§14.4). · *Fantasy: forest-born ranger · Sci-Fi: a void-walker.*
- **Overcome** ★ — *Power 1 · Exploration* · Action vs a Hazard → **Move a Track**: +2 hits on a win, or 1 hit even on a tie. · *Fantasy: a heroic feat · Sci-Fi: brute-force the override.*

### Command — teamwork (cross-pillar)
- **Coordinate** ★ — *Knack · Any* · **Boost (+2)** an ally's next roll; usable as a free action once per round and reaches any zone (still one ally-Boost per roll, §11.4). · *Fantasy: a barked order · Sci-Fi: a squad comms call.*
- **Lend Strength** — *Knack · Any* · Free → give **1 of your Push** to an ally (they may exceed their normal max until they spend it). · *Fantasy: an oath-bond · Sci-Fi: a shared power cell.* *(this is the Push-transfer dial, now a real ability)*
- **Battle Plan** ★ — *Power 1 · Any · once/scene* · Action → grant each ally **one re-roll** to use this scene. · *Fantasy: a war-council plan · Sci-Fi: a pre-loaded op-script.*

### Adept — the "special" slot (magic / psionics / high-tech — fully reskinnable)
- **Blast** ★ — *Power 1 · Combat* · Action, **Reach**: one attack roll vs a whole zone/group; each takes hits by margin. · *Fantasy: a gout of flame · Sci-Fi: a frag charge · Psionic: a mind-spike.*
- **Mend** ★ — *Power 1 · Any* · Action → **Move a Track**: restore 2 Body to a touched ally. · *Fantasy: healing light · Sci-Fi: medi-gel · Tech: repair nanites.*
- **Ward** — *Power 1 · Any* · React → **Bypass**: negate the next single hit or Condition against you or an ally in Close. · *Fantasy: a shimmering shield · Sci-Fi: a deflector field.*
- **Sense the Unseen** ★ — *Knack · Any · once/scene* · **Bypass** concealment: ask the GM what is hidden, masked, or supernatural here. · *Fantasy: mage-sight · Sci-Fi: a multi-spectral scan.*

### Starter packs (each = 2 Knacks + 1 Power, ready to play)
| Archetype | Knacks | Power |
|---|---|---|
| **Duelist** | Press the Advantage · Riposte | Cleave |
| **Sharpshooter** | Steady Aim · Scout Ahead | Suppress |
| **Warden** | Bodyguard · Hold the Line | Second Wind |
| **Envoy** | Cutting Remark · Read the Room | Rally |
| **Trickster** | Feint · Read the Room | Misdirection |
| **Scout** | Sure-Footed · Scout Ahead | Overcome |
| **Captain** | Coordinate · Composed | Battle Plan |
| **Adept** | Sense the Unseen · Composed | Blast *(or Mend)* |

> **Catalog verb-audit:** every entry above is built only from the §11.1 verbs (Re-roll, Boost, Rider,
> Inflict, Move a Track, Bypass, React, Convert, Reach) and references only the six §11.2 Conditions — no
> entry introduces a new rule or a flat number bump. That is the standard for any future addition.
