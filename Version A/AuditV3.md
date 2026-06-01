# Ortocorda Engine — Audit V3 (Open Items)

**Scope:** `BaseRuleset2.md`, checked against `DesignGoals.md`.
**Purpose:** A short pass flagging only what `Audit.md` / `AuditV2.md` raised that v2 did **not** resolve. The P0/P1 list from AuditV2 is implemented; criticals, focus fire, Defend, Integrity, Influence, Domains, procedures, and the named ability bugs are all fixed. What follows is the remainder.

---

## 1. Stacking situational bonuses are uncapped — *low–moderate*

The 3d6 curve (SD ≈ 2.96) assumes modifiers stay small relative to the dice. DesignGoals leans on this ("small modifiers matter"). But several bonuses can converge on one attack with no ceiling:

> Exploit Weakness (+3) + Coordinated Assault (+2) + Aid (+2) + Momentum (+3) + Superior weapon (+1) = **+11**

At +11 even a minimum roll of 3 totals 14 — an auto-win with a large MoS. The 3-Wound cap now contains the *lethality*, but not the *loss of tension*: the contest stops being a roll. That works against "swingy enough to create surprise" and "player choices matter."

**Why still open:** Neither v2 nor DesignGoals addresses bonus stacking. DesignGoals *does* warn against over-tuning for "perfect mathematical balance," so this is a watchpoint, not a crisis.

**Smallest fix:** Cap total situational bonuses on a single roll at **+5** (roughly the dice spread), or allow only **one coordination buff** (Exploit Weakness / Coordinated Assault / Battle Plan) per attack. One sentence in Combat Procedure Notes.

---

## 2. Aid is underpriced for its cost — *low*

Aid still costs a full **Action** for **+2** to one ally (one aider, no stacking). In a 4–5 turn lethal fight, an attack that removes ~40% of a health bar almost always beats giving an ally +2, so Aid is a trap option except to set up a specific kill. Tactical Directive (T1) raising it to +3 signals the base value is a touch low.

**Tension to respect:** This pulls against item 1 — cheapening Aid (e.g., to a Minor Action) would feed the stacking problem and the "passive optimization" DesignGoals warns against. So the fix should be small.

**Smallest fix:** Raise base Aid to **+3** (matching Defend's value), keep it an Action, keep one-aider-no-stack. Or leave it and explicitly frame Aid as a setup tool, not a default. This is a genuine judgment call, not a clear bug — flag for playtest.

---

## 3. Critical Failure + death spiral compound near death — *playtest watchpoint*

Natural 3–5 (≈ **4.6%/roll**) grants the opponent a Critical Success regardless of margin — up to 4 Wounds, lethal from any health total. Across a party making many rolls over a 4–5 turn fight, expect a crit-fail swing most fights.

The compounding concern is the **interaction** with the death spiral: at Critical (1 box) a character rolls at **−2**, so they lose more of the very opposed rolls where an opponent's crit can finish them — they are most fragile exactly when the dice are most likely to betray them.

**Why still open / how to treat:** DesignGoals watchpoint #1 already flags nat 3–5 as possibly too punitive and offers the right lever — *"a natural 3–5 is only a Critical Failure if the roller also loses the contest"* — but says (correctly) don't adopt without playtest data. Penalties don't change crit-fail *frequency* (it's on natural dice), so the issue is purely the *severity at low health*. **Action:** instrument playtests for "deaths caused by a crit-fail while Injured/Critical." If that's the dominant death cause, adopt the loses-the-contest variant; otherwise leave it as intended danger.

---

## Minor new observations in v2 (not blockers)

- **Defend has no anti-stall mechanism.** The text says Defend is "meant to preserve life rather than stall encounters forever," but nothing mechanically prevents a character (or two NPCs) from Defending indefinitely, which works against the 4–5 turn target. Cheap guard: Defending against the same attacker on consecutive rounds grants that attacker +2, or a sole holdout can't Defend more than N rounds before the scene forces a development.
- **Fast-Variant focus fire** ("each additional hit deals 1 Wound max") is a clean speed option; just confirm in playtest it doesn't make ganging *too* survivable for Bosses relative to the default per-attacker rolls.

---

**Bottom line:** v2 closed the structural failures. What remains is one real ceiling gap (bonus stacking), one pricing judgment call (Aid), and one severity watchpoint (crit-fail at low health) — all small, targeted, and consistent with keeping the engine fast and dangerous.
