# ORTOCORDA — Core Rules
### Version 1

A setting-agnostic tabletop roleplaying system built on three ideas: **three dice, three attributes,
three pillars.** Combat, social conflict, and exploration all run on one mechanic, so the whole game is
learnable in a few minutes and plays at any table, in any genre.

Everything resolves the same way:

> **Roll 3d6, add a small bonus, and beat the opposition. The more you beat it by, the more happens.**

---

## 1. The Core Mechanic

### 1.1 The Roll
When an outcome is uncertain and matters, roll:

```text
3d6 + Attribute (+2 if Trained) + situational  vs.  Opposition
```

Higher total wins. On a **tie**, the defender or the status quo holds — the actor failed to change things.

### 1.2 Opposition
The number you must beat is one of two things:

- **An opposed roll** — when someone actively resists, they roll too (the higher total wins). Defending
  against a roll is always **free**; it is not your action.
- **A Passive value** — when the target can't or doesn't actively resist (surprised, unaware, inanimate,
  or a static obstacle):

```text
Passive = 10 + relevant Attribute   (+2 if the target is Trained in a fitting defense)
```

An ordinary obstacle sits at **10**; a formidable one rises with its Attribute. (Never use a single flat
number for everything — difficulty should reflect the thing you're acting against.)

A **fitting defense** is a Trained skill that plausibly hardens the targeted Passive: a Fight/Athletics
skill for **physical**, a Resolve/Composure skill for **mental**, a Notice/Survival skill for **awareness**.
The +2 covers a *deliberate, prepared* defense (a fortified position, a guard who has set themselves) — an
**unaware or surprised** target does **not** add it, because the whole reason you're rolling against a
Passive is that they aren't bringing that competence to bear.

> **When do you ever use a Passive in combat?** Almost never — once a fight starts you always roll your free
> defense (§4.6). Use a Passive only when the target is unaware, helpless, or otherwise not in a position to
> roll: a surprise strike, an inanimate obstacle, an out-of-combat task. The three derived Passives on your
> sheet are for those moments, not your turn-by-turn combat defense.

### 1.3 Margin & Hits
*Hits* are the universal currency of effect. How much you win by determines how many you land:

```text
Win by 0–4   →  1 hit
Win by 5–9   →  2 hits
Win by 10+   →  3 hits
```

A **hit** removes one point from the relevant **Track** — Body, Composure, or a Hazard (see §2). Equipment
and abilities may attach **riders** (a condition, an opening) to a hit without changing this math.

> **The ceiling (and why it's fine).** Hit-boosters can stack on one attack — margin (up to 3) + a high
> triple (+1) + **[Brutal]** (+1) + **Marked** (+1) — enough to drop a full Body 5 in a single blow. That
> takes the target already **Marked**, a once-per-scene **[Brutal]**, *and* a lucky crit, so it's rare, and
> it fits the deadly tone (§10.2). When you need an answer, that's what **Ward** and **Unbreakable** are for.

### 1.4 Triples
The only special dice result is **three matching dice**:

- **High triple** (three 6s — or three 5s/4s, GM's call): a **critical**. Add **+1 hit** and/or a free
  rider effect.
- **Triple 1s**: a **complication** — something goes wrong in addition to the normal result.

A triple **decorates** the outcome; it never changes who won. (A triple-1 that still beats the opposition
means you win, but with a twist.) There is no automatic failure on a low roll — a bad roll simply loses,
and severity comes from the *winner's* margin.

### 1.5 Modifiers
To keep the dice meaningful, bonuses stay small:

- **Situational bonuses** — *everything that isn't Attribute or Trained*: gear tags, positioning, Help, and
  Condition-granted bonuses (e.g. an **Exposed** target hands attackers +2) — come in **+2 steps** and **cap
  at +4 total** on any single roll. Add up everything that applies; if the total exceeds +4, take the largest
  sources up to +4 and ignore the rest.
- **Attribute** and the **Trained +2** are intrinsic — they don't count against the +4 cap.
- **Penalties are never capped** — being Exposed, Shaken, or wounded should stay dangerous.
- Only **one bonus from an ally** can apply to a given roll (counted before the +4 cap).

---

## 2. Attributes & The Three Pillars

Every character has three Attributes, rated **−1 to +3**:

| Attribute | Covers |
|---|---|
| **Vigor** | Force, body, physical power and endurance. |
| **Wits** | Perception, intellect, cunning, reflexes. |
| **Presence** | Charisma, will, command, social force. |

The three pillars are the **same procedure** with different stakes. Each has a **Track** that empties to 0,
and a default Attribute — though others apply when your *approach* changes:

| Pillar | Track (empties to 0) | Default | At 0 | Other approaches |
|---|---|---|---|---|
| **Combat** | **Body** (injury) | Vigor | **Downed** | Wits (ranged/tactics), Presence (command) |
| **Social** | **Composure** | Presence | **Yields** | Wits (deceive/read), Vigor (intimidate) |
| **Exploration** | **Hazard** (the obstacle) | Wits | **Overcome** | Vigor (force/endure), Presence (parley) |

Because approach sets the Attribute, every Attribute has a use in every pillar. A locked vault, a blizzard,
a hostile noble, and a swordsman are all just *"a thing with a Track and a value to beat."*

---

## 3. Creating a Character

A character is **three Attributes, three Skills, three starting Abilities, and a concept.** It fits on a
note card and takes a few minutes.

**1 — Concept.** One line: who are you, and what do you reach for when things go wrong?

**2 — Attributes.** Assign one array to Vigor / Wits / Presence:
```text
Standard:  +2 / +1 / 0
Sharp:     +3 / +1 / −1     (one peak, one real weakness)
```
*Sharp* is strong when you get to choose your approach — so the GM should make scenes that press your **−1**
(a fight for the brute, a locked door for the talker), turning that weakness into real drama.

**3 — Tracks.** Everyone starts with:
```text
Body 5 · Composure 5
```
Tracks are the same for all characters and do not scale with Attributes — a tough character isn't *harder
to drop*, they're *better at not being hit* (high Vigor on the defense roll).

**4 — Skills.** Choose **three Trained skills** from your setting's list (Fight, Stealth, Lore, Persuade,
Survival, Pilot…). Trained = **+2** when relevant. It's binary — there are no skill levels.

**5 — Abilities.** Take **2 Knacks + 1 Power** (§6). The Power is your signature move. Pick freely from the
catalog, or take a ready-made starter pack (§6.6).

**6 — Push.** You begin with **Push 2** (refreshes each scene — see §6.2).

**7 — Gear.** Take a few items described by **tags** (§8), and name one signature item tied to your concept.

**8 — Bonds.** Write one connection to another character and one personal drive. These are the GM's hooks —
and, if you take it, the natural use for *Lend Strength* (§6).

**Your Passive defenses** (what others roll against when you aren't actively resisting) are derived once:
```text
Passive (physical)  = 10 + Vigor
Passive (mental)    = 10 + Presence
Passive (awareness) = 10 + Wits
```

**Example — "Sera Vane":** Concept: a disgraced duelist who talks first and cuts second. · Presence +2,
Vigor +1, Wits 0 · Body 5, Composure 5 · Trained: Fight, Persuade, Streetwise · Knacks *Cutting Remark*,
*Press the Advantage*; Power *Rally* · Push 2 · a [Reach] rapier, a [Concealable] dagger, an [Armor 1] coat ·
Bond: "I owe Kerrin my life." · Passives 11 / 12 / 10.

---

## 4. The Conflict Loop

Most of the game is single rolls. Run the **Conflict Loop** when a scene is *contested and the outcome
matters* — a fight, a negotiation you can lose, a dangerous crossing. A **party-scale** conflict — several
characters bringing pressure to bear — usually resolves in about **3–5 exchanges.** An even **duel between
peers** runs longer (roughly 6–7), because two matched rolls cancel out; that's expected and suits a
climactic one-on-one. If a scene drags with no new pressure, cut to the result (§4.7).

### 4.1 Frame the scene
A **scene** is a single continuous situation in **one location** — all play, roleplay and combat alike,
happens inside one. Its internal geography is the **zones** (below): the gate, the courtyard, and the wall
are zones *within* one scene, not separate scenes. A scene **ends** when its situation resolves and the
group moves to a new place or a clear jump in time — and that boundary is the game's reset line: crossing it
refreshes **Push** (§4.9), resets **[Armor]** and *once/scene* abilities, and clears lingering **Conditions**.
An **unresolved conflict is still one scene** even as it spills across zones or rooms — you don't refresh by
stepping over a threshold mid-fight. The GM frames where a scene begins and ends.

To open a scene, the GM states:
- **The stakes** — which Track is in play and what hitting **0** means here.
- **The zones** — 2–5 named areas (the gate / the courtyard / the wall). Place everyone in a zone.

### 4.2 Order of action
- **Tense scene** (fight, chase, live hazard): each participant rolls **3d6 + the Attribute that fits how
  they enter the danger** — **Vigor** (force, speed, physical readiness), **Wits** (alertness, tactics,
  perception), or **Presence** (command, intimidation, seizing the moment). Act highest to lowest, ties
  together; keep that order all scene. *(Using the fitting Attribute keeps Wits from owning every fight's
  initiative — the same "approach sets the Attribute" idea as the pillars.)*
- **Conversational scene:** skip dice — go around the table or let the fiction decide who speaks.

> **When does talk become a social Conflict?** Roll a Composure contest only when a participant **actively
> resists** *and* there is a **real stake** in shifting their position — a held belief, a decision they're
> defending, something to lose by yielding. Absent both, just talk it out; not every conversation drains
> Composure, and a one-line request the other side is happy to grant never needs a roll.

### 4.3 On your turn
In any order, you may take:
- **One Action** — the thing you roll for (attack, persuade, overcome a hazard, use a Power), or one of the
  standard actions: **Defend** or **Help** (see below).
- **One Move** — shift to an adjacent zone.
- **Free bits** — speak, drop an item, a quick gesture.

Across the round you also get **one Reaction** — an ability that triggers on someone else's turn.

At the **start of your turn**, resolve ongoing Conditions (e.g. lose 1 to *Bleeding*), then act.

**Standard actions anyone can take:**
- **Defend** — until your next turn, gain **+2** on your defense rolls, or extend cover to an ally / your
  zone (GM's call).
- **Help** — give an ally **+2** on their next roll (one ally-bonus per roll).

### 4.4 Zones & Range
- **Same zone = Close** — melee, hand-offs, intimate talk.
- **Adjacent zone = Near** — a thrown knife, a pistol, a shout.
- **Two+ zones away = Far** — rifles, long lines, ranged powers.

Actions and gear state the range they need. Closing on a hostile or crossing dangerous ground may itself
require a roll. **Breaking away** works the same: a foe in your zone can contest your Move (an opposed roll)
to stop you slipping off — so a ranged attacker can't kite forever, and with only 2–5 zones there's always a
back wall. *(A grittier table can add a* **Charge** *— move into Close and attack at −2 — but the contested
Move is usually enough.)*

### 4.5 The Exchange
When your action meets opposition:
1. **Declare** the action and your **approach** (this sets the Attribute and whether you're Trained).
2. **Roll** `3d6 + Attribute (+2 Trained) + situational`.
3. **Compare** to the opposition — their free defense roll, or a Passive value.
4. **Higher wins;** a tie holds the status quo.
5. **Apply hits** by margin (§1.3) to the relevant Track.
6. **Triples** decorate the result (§1.4).
7. **Apply riders / Conditions** from gear or abilities.

### 4.6 Defending
You always get a **free defense roll** when targeted — that *is* the opposed contest. Spending your Action
to **Defend** is the choice to do *more* (the +2 above); it is never mandatory.

### 4.7 Ending the scene
The loop ends when any of these is true:
- a Track hits **0**, or
- one side can't or won't continue, or
- the fiction reaches its decision point.

If players are repeating the same action with no new pressure, cut to the result.

**What 0 means:**
- **Body 0 → Downed.** The character drops out of the scene. By default they are incapacitated —
  unconscious, captured, or driven off — and recover afterward. If the harm came from a **[Lethal]** source
  or the GM declared **deadly stakes**, a Downed character dies or suffers a lasting consequence unless an
  ally reaches them. The GM sets this *before* the dice.
- **Composure 0 → Yields.** The loser concedes the social contest. For an **NPC**, the GM narrates how —
  agrees, breaks, withdraws, or is talked down. For a **PC**, the *player* chooses **how** they yield:
  concede the point at issue, withdraw from the exchange, or accept a Condition or cost to save face — but
  the table never dictates a PC's actual beliefs or feelings. Either way the loser is unharmed; they have
  lost *this contest*, not their mind.
- **Hazard 0 → Overcome.** The obstacle is beaten — the pass is crossed, the vault opens, the mystery breaks.

### 4.8 Recovery
- **Conditions** clear at the end of the scene (or sooner — see §5).
- **Tracks do *not* restore at scene-end** — only a **Rest** brings **Body and Composure back to full.** A
  Rest is **a genuine beat of safety**: no active threat, and the GM agrees the situation has truly calmed.
  By default it costs no special time or resource — but you cannot Rest while a threat is live or a conflict
  is unresolved. *(Grittier settings can require downtime or a resource cost — see §10.2.)*
- Mid-scene, only abilities (*Second Wind*, *Mend*, *Rally*) restore Tracks. **No heal can lift a Track above
  its starting maximum** — restore *up to* full, never past it.

Because Tracks carry through scene changes until a Rest, a multi-room delve or a long journey still wears
you down — but each **Rest** starts you fresh. Wounds are dangerous in the moment, not a permanent grind.

### 4.9 Push refreshes per scene
Your **Push refreshes to its maximum at the start of each scene** (§6.2). Spend it on Powers anywhere in
the loop.

---

## 5. Conditions

Six shared conditions cover the whole game; they work identically in every pillar (a debate can leave you
*Shaken* just as a sword can).

| Condition | Effect |
|---|---|
| **Bleeding** | Lose 1 from your Track at the start of your turn until tended *(ongoing)*. |
| **Exposed** | Attackers/opponents get **+2** against you until your next turn. |
| **Shaken** | You take **−2** on your own rolls until cleared. |
| **Pinned** | You can't move or take the *Reach* part of actions; escaping is an Action. |
| **Marked** | The next hit against you deals **+1**. |
| **Slowed** | You get an Action *or* a Move, not both, until cleared. |

**Clearing a condition:** it ends when a fitting ability removes it, when you spend an Action to shake it
off in a beat of safety (GM's call), or when the scene ends. *Exposed* and *Marked* clear on their own
stated window.

**Conditions don't stack with themselves.** Re-applying one you already have just refreshes its window — a
second *Shaken* doesn't make it −4. Different conditions still pile up (*Shaken* + *Exposed* is a real,
dangerous swing), they just can't spiral past their stated values.

**Your free defense roll counts as one of "your own rolls,"** so *Shaken* (−2) applies to it — vulnerability
is meant to bite. With non-stacking, that stays a sharp single −2, never a runaway.

---

## 6. Abilities

Abilities are how characters grow — by gaining **options**, not bigger numbers.

### 6.1 Knacks & Powers
- **Knacks** are **free** and always available: re-rolls, small riders, situational competence.
- **Powers** cost **Push** and are the scene-benders. Most cost **1 Push**; a rare few cost **2**.

### 6.2 Push
**Push** is your pool of extraordinary effort.
- Starts at **2**, refreshes to full each scene, and rises with Tier (§7): **2 → 3 → 4** over a campaign.
- The ability **Lend Strength** lets you hand a point of Push to an ally — a small currency of teamwork.

### 6.3 Access
**You always have access to every ability you own** — there is no prepared loadout or daily list. Use is
limited only by four things:
1. **Trigger** — each ability's *When* must be met.
2. **Push** — Powers cost it; Knacks are free.
3. **Frequency** — a few abilities are *once per scene*.
4. **Action economy** — one Action, one Reaction per round, one Move.

In practice your live options each turn stay small: most abilities are reactive, and your only proactive
choice is usually *which Power, if any, to spend Push on.*

### 6.4 Reading an entry
```text
Name — Type · pillar · trigger → effect.  · Skins (genre flavor).
```
The effect is always written in neutral terms; the *Skins* show how it reads in different settings. Tags
like Theme (Blade, Voice…) are just filters — take any ability in any order.

### 6.5 The Catalog

#### Blade — close combat
- **Press the Advantage** — *Knack · Combat* · React vs an Exposed foe → re-roll your melee attack, keep higher. · *Fantasy: read the opening · Sci-Fi: strike the breached plate.*
- **Riposte** — *Knack · Combat* · React when a foe misses you in Close → deal 1 hit back. · *Fantasy: parry-and-thrust · Sci-Fi: a servo-fast counter.*
- **Cleave** — *Power 1 · Combat* · On a winning melee hit → also deal 1 hit to a second foe in Close. · *Fantasy: a sweeping blow · Sci-Fi: a wide chain-blade arc.*
- **Disarming Strike** — *Knack · Combat* · On a melee win, instead of hits → inflict Pinned, or knock the weapon away (negating their next attack). · *Fantasy: bind the blade · Sci-Fi: slap the gun from their grip.*

#### Marksman — ranged combat
- **Steady Aim** — *Knack · Combat* · Spend your Move → +2 to your next ranged attack this turn. · *Fantasy: draw a careful bead · Sci-Fi: paint the target.*
- **Pinning Shot** — *Power 1 · Combat* · On a ranged win → also inflict Pinned or Slowed. · *Fantasy: an arrow through the cloak · Sci-Fi: a burst across the legs.*
- **Suppress** — *Power 1 · Combat* · Inflict Exposed on every foe in one Near/Far zone until your next turn. · *Fantasy: a volley that makes them flinch · Sci-Fi: hose the doorway.*

#### Guardian — defense & protection
- **Bodyguard** — *Knack · Combat* · React when an ally in your zone is hit → take the hits instead. · *Fantasy: shield-brother · Sci-Fi: interpose your plate.*
- **Hold the Line** — *Knack · Any* · While you Defend, allies in your zone share your +2 vs that threat. · *Fantasy: a shield wall · Sci-Fi: a deployable cover line.*
- **Second Wind** — *Power 1 · Any* · Action → restore 2 Body to yourself and clear Bleeding. · *Fantasy: grit through the pain · Sci-Fi: a trauma-stim.*
- **Unbreakable** — *Power 2 · Any · once/scene* · React when a Track of yours would hit 0 → stay at 1 and shake off one Condition. · *Fantasy: refuse to fall · Sci-Fi: emergency reserves.*

#### Voice — social influence
- **Cutting Remark** — *Knack · Social* · On a Composure hit by 5+ → also inflict Shaken. · *Fantasy: a withering insult · Sci-Fi: a damning leak.*
- **Rally** — *Power 1 · Any* · Action → restore 2 Composure to an ally (or clear Shaken) and +2 to their next roll. · *Fantasy: a captain's exhortation · Sci-Fi: a steadying word over comms.*
- **Address the Room** — *Power 1 · Social* · Make one social push against a whole group's **Passive** (§10.1) instead of one target. · *Fantasy: a speech to the court · Sci-Fi: a station-wide broadcast.*
- **Composed** — *Knack · Social* · Ignore Shaken on yourself; reduce the first Composure hit you take each scene by 1. · *Fantasy: serene discipline · Sci-Fi: a negotiator's trained calm.*

#### Cunning — guile & wits
- **Read the Room** — *Knack · Social/Exploration · once/scene* · Ask the GM one true thing about a person, group, or place. · *Fantasy: a courtier's eye · Sci-Fi: a tac-scanner overlay.*
- **Feint** — *Knack · Combat/Social* · Roll Wits for one attack or push; on a win, inflict Exposed instead of extra hits. · *Fantasy: a false opening · Sci-Fi: spoofed telemetry.*
- **Misdirection** — *Power 1 · Any* · React when targeted → redirect the hostile action to another **enemy or neutral** within its original range/line (never an ally); resolve it against the new target. · *Fantasy: slip behind the guard · Sci-Fi: an ECM decoy.*
- **Foresight** — *Power 1 · Any* · React when a foe beats you → they re-roll and keep the lower. · *Fantasy: a flash of danger-sense · Sci-Fi: a predictive assist.*

#### Pathfinder — exploration & survival
- **Sure-Footed** — *Knack · Exploration* · Ignore the first terrain Bite the party takes each scene. · *Fantasy: a veteran mountaineer · Sci-Fi: mag-boots.*
- **Scout Ahead** — *Knack · Exploration · once/scene* · Learn one of a Hazard's stats (Track, Passive, or Bite) before engaging. · *Fantasy: read the trail · Sci-Fi: a recon drone.*
- **Trailblazer** — *Knack · Exploration* · In one declared specialty environment you're always Trained (+2) and your approach always counts as distinct (§9). · *Fantasy: a forest-born ranger · Sci-Fi: a void-walker.*
- **Overcome** — *Power 1 · Exploration* · Action vs a Hazard → +2 hits on a win, or 1 hit even on a tie. · *Fantasy: a heroic feat · Sci-Fi: brute-force the override.*

#### Command — teamwork (any pillar)
- **Coordinate** — *Knack · Any* · Give an ally +2 on their next roll; usable as a free action once per round and reaches any zone (still one ally-bonus per roll, §1.5). · *Fantasy: a barked order · Sci-Fi: a squad comms call.*
- **Lend Strength** — *Knack · Any* · Free → give 1 of your Push to an ally (they may exceed their normal max until they spend it). · *Fantasy: an oath-bond · Sci-Fi: a shared power cell.*
- **Battle Plan** — *Power 1 · Any · once/scene* · Action → grant each ally one re-roll to use this scene. · *Fantasy: a war-council plan · Sci-Fi: a pre-loaded op-script.*

#### Adept — the "special" slot (magic / psionics / high-tech)
- **Blast** — *Power 1 · Combat* · One attack roll vs a whole zone/group; compare it to **each target's Passive** (10 + their Attribute) and apply hits by that target's margin. · *Fantasy: a gout of flame · Sci-Fi: a frag charge · Psionic: a mind-spike.*
- **Mend** — *Power 1 · Any* · Action → restore 2 Body to a touched ally. · *Fantasy: healing light · Sci-Fi: medi-gel · Tech: repair nanites.*
- **Ward** — *Power 1 · Any* · React → negate the next single hit or Condition against you or an ally in Close. · *Fantasy: a shimmering shield · Sci-Fi: a deflector field.*
- **Sense the Unseen** — *Knack · Any · once/scene* · Ask the GM what is hidden, masked, or supernatural here. · *Fantasy: mage-sight · Sci-Fi: a multi-spectral scan.*

### 6.6 Starter packs
Each is **2 Knacks + 1 Power**, ready to play:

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

---

## 7. Advancement

Growth is awarded as **Milestones** (roughly one per session or story beat). Each Milestone buys **either**
one new Ability **or** one new Trained skill — you get broader, not numerically bigger.

Three campaign **Tiers** govern the only things that scale, and they scale gently:

```text
Tier 1 — Seasoned   (start)              Push 2
Tier 2 — Veteran    (~4–5 milestones)    Push 3
Tier 3 — Legendary  (~9–10 milestones)   Push 4
```

- **Push** is the one "more per scene" lever, and it only moves 2 → 3 → 4 across an entire campaign.
- **Attribute growth is rare:** at most **one +1** to a single Attribute across the whole campaign (offered
  at Tier 3, optional, never above +3). This is the system's only vertical step.
- There is **no cap on abilities owned** — the Push budget already limits how much you do per scene, so a
  deep toolbox just means more situational answers.

A Legendary veteran has a dozen-plus abilities and Push 4 on the same Attributes and the same Body 5 /
Composure 5 they started with. Breadth grows; the math barely moves.

---

## 8. Equipment & Tags

Gear is described by **tags**, not stat blocks. A tag grants a small situational effect or unlocks an
approach — it never inflates the core numbers. Common tags:

| Tag | Effect |
|---|---|
| **[Reach]** | Strike a foe in an adjacent zone as if Close. |
| **[Long]** | Functions at Far range. |
| **[Lethal]** | Being Downed by this weapon means death or lasting harm (see §4.7). |
| **[Armor N]** | Reduce incoming hits by up to **N** total per scene, applied as they arrive (a 3-hit blow is cut to 3−N). |
| **[Brutal]** | Once per scene, add +1 hit on a winning attack. |
| **[Concealable]** | +2 to relevant rolls to hide, smuggle, or surprise with it. |
| **[Loud]** | Using it draws attention — expect the stakes to rise. |

GMs invent new tags freely; keep each one a small, clear effect. (**[Armor N]** and **[Brutal]** are the
tunable, mechanical tags — adjust them first if combat feels off.)

---

## 9. Hazards & Exploration *(GM)*

Exploration runs on the Conflict Loop, with an obstacle in the opponent's seat.

### 9.1 Anatomy of a Hazard
```text
Track    — integrity to overcome (reduce to 0 = beaten)
Passive  — the value rolls must beat = 10 + difficulty (0 / +2 / +4)
Bite     — what a FAILED roll costs you: a Condition, 1 Body, or lost ground/time
Traits   — 0–2 fictional notes that gate or modify approaches
```
The **Bite** is the Hazard's way of "hitting back" — it's what makes a static obstacle as tense as a
living foe without any extra rules.

### 9.2 Running a Hazard
Each round, PCs take turns and roll against the Hazard's **Passive**:
- **Win** → deal hits to the Track by margin.
- **Tie** → no progress.
- **Lose** → the Hazard's **Bite** lands.

At **Track 0**, the Hazard is overcome.

*Why losing hurts here, when a missed attack in combat doesn't: a Hazard has no roll of its own to defend
with, so its only way to threaten you is the **Bite** on your failed roll. That's the same danger a
combatant poses by hitting back — just resolved on **your** roll instead of theirs.*

### 9.3 The distinct-approaches rule
In a single round, **only distinct, fictionally-justified approaches damage a Hazard.** Three characters
can't all make the same roll into the same pool — but cutting a path, scouting the safe route, and watching
for danger are three real angles and all count. Characters without a fresh approach can still **Help**,
**Defend**, or reposition.

**Quick test:** an approach is *distinct* if it uses a **different Attribute**, targets a **different Trait
or phase** of the Hazard, or changes the situation in a genuinely new way. Two PCs using the *same Attribute
on the same Trait* don't both progress — the second should **Help** the first instead.

### 9.4 Static vs. dynamic
- **Static** (a blizzard, a ravine, a locked vault): takes no turn; it acts only through the **Bite** when a
  PC fails — the Bite *is* its substitute for a turn.
- **Dynamic** (a hunting beast, a rising flood, a closing patrol): takes a **turn in the order** and acts —
  applying its Bite to threatened zones, or rolling like a combatant. Because it gets its own turn, a
  dynamic Hazard does **not** also Bite on a PC's failed roll (that would threaten twice for one danger) — a
  failed roll against it simply makes no progress. A pure creature can use combat rules with **Body** as its
  Track. *(A deliberately punishing Major/Epic Hazard may do both — declare it up front.)*

### 9.5 Sizing a Hazard
Pick the Track from how long you want the scene to last, then set Passive/Bite from how dangerous it should feel.

```text
Hazard      Track             Passive   Bite (on a failed roll)              ≈ Exchanges
Minor       3                 10        lost time/ground, soft setback        1–2
Standard    8                 12        a Condition, or 1 Body                 3–5
Major       12 (or phased)    14        1–2 Body, or a harsh Condition         5+
Epic        phased gates (~6 each, behind fictional unlocks)   14–16   2 Body / severe   set-piece
```
*(Track sizes assume 2–3 distinct approaches contribute each round, per §9.3. Rule of thumb: **Track ≈ 2–3 ×
the distinct approaches you expect per round** — so size down for a solo PC or a small party, or the scene
drags and the Bite grinds them.)*
**Epic Hazards never use one giant pool** — build them as 2–3 gated phases behind fictional keys.

### 9.6 Journeys
A long trek is a sequence of **Legs**, each a single Hazard (usually Minor or Standard). Attrition across
the chain — not any one roll — is the real pressure.

### 9.7 Worked examples
**Static — The Frozen Pass.** `Track 8 · Passive 12 · Bite: 1 Body (frostbite) or Exposed`
- Scout (Wits +2, Trained Survival): rolls 10, +4 = **14** vs 12 → win by 2 → **1 hit** (Track 8→7).
- Bruiser (Vigor +1, untrained): rolls 8, +1 = **9** vs 12 → loses → takes **1 Body**, frostbitten.
- Captain has no fresh approach → **Helps**, +2 to the Scout's next roll.
- The pass is crossed in ~3–4 rounds, with a cost paid.

**Dynamic — The Flooding Cistern.** `Track 8 · Passive 12 · Bite: rising water, 1 Body to everyone not on the high ledge · takes a turn each round`
- On its turn the water rises: anyone in a low zone takes 1 Body unless they spent a Move to reach the ledge.
- PCs cut the Track by jamming valves (Vigor), reading the mechanism (Wits), and bracing a grate — distinct
  approaches. At Track 0 the flow stops before it drowns the room.

---

## 10. Game Master's Toolkit

### 10.1 Building adversaries
NPCs use the same sheet, kept light. Give them one or two Attribute values, a Track, and 0–2 abilities.

```text
Mook       Body 2–3   · acts in groups; one shared defense roll per group
Rival      Body 5     · a peer; 1–2 abilities
Boss       Body 8–10  · a set-piece; 2–3 abilities, sometimes phased like an Epic Hazard
```
A social or environmental adversary uses **Composure** or a **Hazard Track** in place of Body.

**Attack & defense rolls.** An NPC or dynamic Hazard **attacks and defends** with `3d6 + its key Attribute
(+2 if a fitting specialty applies)`; its **Passive** is **10 + that Attribute** as usual. A non-creature
Hazard with no Attribute uses its difficulty step as that bonus — **+0 / +2 / +4** (Minor / Standard–Major /
Epic).

**Mook groups.** A cluster of mooks acts as one unit: **one attack roll** at its Attribute, **+1 per extra
mook beyond the first (cap +4)**, and **one shared defense roll**. When you damage a group, each mook is one
**Body 2–3 block**; hits beyond a block's remaining Body **carry to the next mook**, so a strong blow can
drop several weak foes at once.

**Group Passive** (for whole-group effects like *Blast* or *Address the Room*): **10 + the highest relevant
Attribute in the group** (+2 if the group is prepared, Trained, or entrenched).

### 10.2 Setting Dials
Tune the game to genre by adjusting content, never the core loop:
- **Lethality** — the headline dial. Ortocorda **leans dangerous in tone** — stakes are real — but the
  default *mechanic* is **defeat, not death**: Body 0 means Downed (captured, unconscious, or driven off,
  per §4.7). A **[Lethal]** source or declared **deadly stakes** escalates that same 0 to death — dial it up
  for gritty or gunfight-heavy play, and in cinematic games reserve it for villains, assassinations, and
  climaxes. You may also set **Body 4** (grittier) or **Body 6** (pulpier).
- **Supply** *(optional, survival play)* — a single party pool (start ~6) that travel and many Bites drain
  instead of Body. At Supply 0, Bites hit Body directly and the party is *Worn* (−2 to recover Conditions)
  until resupplied.
- **Push refresh** — per scene by default; a grittier game may refresh only on a Rest, a pulpier one faster.
- **Rest cost** — by default a Rest is just a GM-judged beat of safety (§4.8). A grittier survival game can
  require real downtime (e.g. ~an hour) or a cost (spend a **Supply**, reach a safe haven) to Rest, and may
  grant only partial recovery without it.
- **Prepared Loadout** *(optional)* — for spell-prep fantasy, cap how many Powers are *ready* per Rest.
  Knacks are never affected.
- **Attribute growth** — the optional Tier-3 bump can be switched off entirely for a flat-power campaign.

### 10.3 Skills & flavor
The skill list, ability skins, and gear tags are all **per-setting word lists**. Swap the words; the
numbers and procedures never change. That is what makes the system run any genre.

---

## 11. Quick Reference

**The roll:** `3d6 + Attribute (+2 if Trained) + situational` vs. opposition (a roll, or Passive `10 + Attribute`). Higher wins; ties hold the status quo.

**Hits by margin:** 0–4 → 1 · 5–9 → 2 · 10+ → 3. A hit removes 1 from a Track.

**Triples:** high = +1 hit / rider (crit); triple 1 = complication. Decorate only; never change the winner.

**Modifiers:** +2 steps, +4 cap (Attribute & Trained don't count); penalties uncapped; one ally bonus per roll.

**Tracks:** Body 5 · Composure 5 · Hazard varies. At 0 → Downed / Yields / Overcome.

**Your turn:** 1 Action + 1 Move + free bits; 1 Reaction per round. Conditions tick at start of turn.

**Range:** same zone = Close · adjacent = Near · 2+ away = Far.

**Standard actions:** Defend (+2 to your defense, or cover an ally) · Help (+2 to an ally's next roll).

**Conditions:** Bleeding · Exposed · Shaken · Pinned · Marked · Slowed. Clear on a fitting ability, a beat of safety, or scene's end.

**Abilities:** Knacks free · Powers cost Push. You always have access to all you own; limited by trigger, Push, frequency, and action economy.

**Push:** start 2, refresh each scene, rises 2 → 3 → 4 by Tier.

**Recovery:** Conditions clear at scene's end; a Rest restores Body & Composure to full.

**Attributes:** Vigor · Wits · Presence (−1 to +3).
