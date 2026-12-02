# Frame armor: design (mech design and battle module)

Status: **draft for Mike's approval**, 2026-11-27. Planning only; nothing built yet.
Host: Tales of Artheria (this repo). Approach **A** chosen by Mike (self-contained sim + thin adapters).

## 1. Intent

A module, not a game: it upgrades the existing pilotable knight frame (`src/mech/frame.ts`, v0.16) into a
simulation-level mech you build, wear down and repair. Played in 3D, over the shoulder or first person.

Why (Mike's words, paraphrased): he has always loved armor that breaks and has to be repaired. Most games let the
hero take severe damage and heal at once; this should not. Protection should work like Project Zomboid's.

## 2. Goals, non-goals, anti-goals

**Goals**
- G1. A frame is ~60 discrete parts. Each part gives 1–5 AP by tier: full set at lowest tier = 60 AP, at top tier = 300 AP. *(Mike)*
- G2. Project Zomboid-style protection: hits land on a body zone, pass through layered parts, damage parts, and leak through holes. *(Mike)*
- G3. Parts break and must be repaired; no instant healing. *(Mike)*
- G4. Blacksmith loop: gather materials → build parts → equip. *(Mike)*
- G5. Accessories give small buffs that stack into a meaningful whole. *(Mike)*
- G6. Opponents are AI-controlled frames. *(Mike)*
- G7. FPS / over-the-shoulder, 3D, inside Tales. *(Mike)*

**Non-goals (v1)**
- Multiplayer frame battles (no P2P sync of frames or hits).
- Rewriting the player's own gear/inventory/wear into this system (approach B; possible later by adopting `mech/sim`).
- ECS, skeletal rigging, physics engine.

**Anti-goals**
- A frame that shrugs off severe damage or self-heals between hits.

## 3. Constraints

- TypeScript 5.6, Vite 5, three 0.160, single-file build (`vite-plugin-singlefile`), GitHub Pages deploy.
- Must run on phones (touch + gamepad), keep the existing Low/Medium/High presets and auto quality.
- Saves live in profile keys (`gametool.*`, `src/profiles.ts`), exportable as JSON.
- Items are defined in `content/items.json`; inventory is `src/inventory.ts`.
- Existing piloting flow (`src/app/knightFrame.ts`): wake after descent floor 3, climb in, strikes swing/slam/pulse, guard.
- Unit tests in vitest (`test/unit`), e2e via `scripts/e2e-run.mjs`.

## 4. Approaches (considered)

| | Approach | Trade-off | Verdict |
|---|---|---|---|
| **A** | Self-contained `src/mech/sim/` (pure TS, no three.js) + render/UI/AI layers + thin adapters to inventory, smithy, save | Testable, zero risk to working systems, design = plain JSON (lore export). Frame materials sit beside player gear rather than unified | **Picked by Mike** |
| B | Generalize `inventory`/`wear`/`gear` into one item-condition system for frame and player | One system, player gets PZ armor too; large, touches working code, scope creep | Rejected for v1 |
| C | Full ECS (bitECS) | Overkill for one player vs a few AI frames | Dropped |

## 5. Design

### 5.1 Module layout

```
src/mech/
  sim/            pure logic, no DOM, no three
    catalog.ts    part, material, recipe, accessory definitions (loaded from content/mech/*.json)
    frame.ts      FrameState: equipped parts, condition, armor bar, pilot health, power
    damage.ts     resolveHit(state, hit, rng) -> HitResult
    repair.ts     patch / reforge rules
    craft.ts      recipes, material cost, salvage yields
    buffs.ts      accessory stacking
    rng.ts        seeded RNG (deterministic tests, seeded AI loadouts)
  render/
    frameMesh.ts  builds the frame from FrameState; merges per zone; breaks parts off
    parts/*.ts    procedural low-poly mesh builders per part kind (same style as current frame.ts)
  ai/
    brain.ts      AI frame behavior (FSM)
    loadouts.ts   seeded AI frame generation
  ui/
    station.ts    Frame station at the smithy
    hud.ts        paper-doll condition HUD while piloting
  adapters/
    inventory.ts  materials <-> Inventory
    save.ts       FrameState <-> profile key
    lore.ts       design -> markdown via submit.ts entryMarkdown
content/mech/
  parts.json  materials.json  recipes.json  accessories.json
```

The current `KnightFrame` class keeps its pose/animation code; its hand-built meshes are replaced by `render/frameMesh.ts`.
The rusted knight becomes preset `knight-rusted` (all T1, several parts missing or broken).

### 5.2 Zones and layers

16 zones mapped onto the frame's 11 limb groups:

| Limb group | Zones |
|---|---|
| head | helm, neck |
| torso | chest, back, belly |
| hips | hips |
| armL/armR | upper arm L/R |
| foreL/foreR | forearm L/R, hand L/R |
| thighL/thighR | thigh L/R |
| shinL/shinR | shin L/R, foot L/R |

Each part has a **layer**, resolved outer → inner: `plate` → `binding` → `padding` → `frame`.
A part with role `fastener` is not hit directly; when it breaks, the parts it holds lose coverage (see 5.4).

### 5.3 Part list (60)

| Zone | Parts | n |
|---|---|---|
| Helm | helm shell (plate), visor (plate), helm lining (padding), chin strap (binding) | 4 |
| Neck | gorget (plate), gorget strap (binding) | 2 |
| Chest | breastplate (plate), core housing (plate, guards mana gem), chest padding (padding), chest cage (frame) | 4 |
| Back | backplate (plate), back strap (binding), back padding (padding), spine strut (frame) | 4 |
| Belly | fauld (plate), belly padding (padding) | 2 |
| Hips | tasset (plate), hip frame (frame) | 2 |
| Upper arm ×2 | pauldron (plate), rerebrace (plate), arm padding (padding) | 6 |
| Forearm ×2 | couter (plate), vambrace (plate), forearm binding (binding), forearm frame (frame) | 8 |
| Hand ×2 | gauntlet shell (plate), gauntlet lining (padding) | 4 |
| Thigh ×2 | cuisse (plate), thigh padding (padding), thigh frame (frame) | 6 |
| Shin ×2 | poleyn (plate), front shin guard (plate), back shin guard (plate), leather binds (binding) | 8 |
| Foot ×2 | boot encasement (plate), boot frame (frame), boot bottom sole (frame), comfort lining (padding), boot bolts (fastener) | 10 |
| | | **60** |

The list is data (`content/mech/parts.json`); adding or renaming parts needs no code change. Only the
60/300 AP totals are asserted in tests and must hold for the shipped catalog.

### 5.4 Part data and AP

```ts
interface PartDef {
  id: string; name: string; zone: Zone; layer: 'plate'|'binding'|'padding'|'frame'|'fastener';
  coverage: number;            // 0..1 chance this part is in the way of a hit on its zone
  heldBy?: string;             // fastener id; if that fastener is broken, coverage *= 0.4 and the part can fall off
  weight: number;              // kg at T1; scales with material
  mesh: string;                // render builder id
}
interface PartState { defId: string; tier: 1|2|3|4|5; material: string; cond: number; maxCond: number; paint?: string }
```

- **AP = tier** (1–5). Frame AP = sum over equipped, unbroken parts → 60..300. AP is the headline number in UI.
- Real mitigation per hit uses the part's AP, its material's resistances and its condition.

**Materials** (`materials.json`): class `metal | leather | cloth`, tier, resistances `{blunt, slash, pierce, rune}` (0..1),
hardness (how slowly it wears), weight multiplier.

| Tier | Metal | Leather (binding) | Cloth (padding) |
|---|---|---|---|
| T1 | scrap / rusted bronze | rawhide | sackcloth |
| T2 | iron | tanned leather | wool quilting |
| T3 | steel | boiled leather | linen gambeson |
| T4 | elvish bronze | wyrmhide | silk-backed quilting |
| T5 | Emeris golem-metal | titan sinew | rune-woven cloth |

Defaults: metal resists slash/pierce, weak to blunt; padding resists blunt; binding is weak. Exact numbers live in data
and are tuned in play.

### 5.5 Damage pipeline (Project Zomboid model)

```
resolveHit(state, { zone, type, dmg }, rng):
  remaining = dmg
  for part in zone parts, layer order plate → binding → padding → frame:
    if part broken or missing: continue                 // a hole
    if rng() > effectiveCoverage(part): continue        // hit found a gap
    absorb = min(remaining, part.tier * K * resist[type] * (0.5 + 0.5 * cond/maxCond))
    part.cond -= absorb * WEAR / hardness
    remaining -= absorb
    if part.cond <= 0: part broken → event 'break' (mesh breaks off); if fastener, flag held parts
    if remaining <= 0: break
  pilot.health -= remaining                              // leak-through hurts the pilot
  if chestArmorPoints(state) <= 0: chestFailure(rng)     // §5.6a
  return { absorbedBy[], broken[], leak: remaining }
```

Defaults: `K = 4` damage per AP, `WEAR = 1`. Damaged armor protects less (the condition term), so wear snowballs.

**Two bars** *(Mike)*: **Armor** and **Health**.
- **Armor** = the sum of the current AP of every unbroken part, weighted by condition. It shows as `n / 300` and falls as parts wear and break off.
- Armor absorbs damage until its pieces break. Damaged parts absorb less (the condition term above).
- Once a zone is damaged and exposed, hits there go through to **Health**, with any remaining parts still absorbing some.
- **Health** is the pilot's health. It doesn't regenerate in combat.
- **Chest armor points** = the armor of the chest assembly's parts. At 0 the chest fails (§5.6a).

**Exposure effects and wounds** *(Mike: add back, with lasting wounds)*. These are driven by part condition, so there's
no hidden integrity number.

- **Exposure (mild):** the zone has a broken or missing part and has taken Health damage this fight.
- **Exposure (severe):** at least 60% of the zone's parts are broken.
- **Wounds:** each Health hit through a zone adds wound severity to that zone (0..1, scaled by the damage that leaked through).
  - Repairing the parts clears exposure but **not wounds**.
  - Wounds heal only with rest, at a rate of about 0.25 per campfire or inn sleep. A field bandage stops them getting worse but doesn't heal them.
- Every effect scales with `max(exposure, wound)` for its zone, and effects stack across zones.

| Zone | Mild | Severe |
|---|---|---|
| Legs (thigh/shin/foot) | slower walk, slight limp (gait anim offset) | drags the leg, can't sprint; both legs severe → kneels |
| Arms (upper/forearm/hand) | swings −15%, aim sway +50% | swings −40%, heavy sway; hand severe → can't hold a two-hand weapon on that side |
| Helm / neck | HUD static flickers | narrower first-person view, HUD readouts drop out |
| Back / belly / hips | knockback +25% | staggers on heavy hits |
| Chest | power drain +25% | power drain +60%, pilot bleeds slowly (−1 Health/10 s) until bandaged |

The HUD paper-doll shows exposure as the zone's colour and wounds as an overlay icon.
Wounds belong to the **pilot**, since Health is the pilot's. They are saved as `pilot.wounds: Record<Zone, number>` and
follow the player into any frame. Exposure belongs to the **frame** and is derived from its parts, so it isn't saved separately.

**Power:** the chest mana gem holds charge. Moving, striking and pulsing drain it, and broken chest parts make it drain faster.
At 0 the frame kneels (the existing kneel pose). It is recharged at the smithy.

**Pilot at 0 Health = death** *(Mike)*. The hero is dead, Project Zomboid style:
- The dead hero is gone. The profile goes to the Tailor & Barber-Surgeon to make a new hero, in the same world.
- What stays with the world: the frames, the stock (assemblies and parts), materials stored at the smithy, and lore written.
- The dead hero's frame stays where it fell, downed or wrecked as §5.6a decides. The new hero can recover or salvage it.
  The hero's carried bag lies beside it.
- What's lost: the hero, the hero's wounds, and anything carried that isn't recovered.
- A confirm-free death screen shows the cause, for example "Bled out in the cockpit of Iron Widow".
*(Mike said death; that the world and stock persist and the new hero is made in the same profile is Claude's call, matching Project Zomboid.)*

### 5.6a Chest and limb assemblies *(Mike)*

The chest binds the limbs. A frame is **1 chest assembly + 5 limb assemblies**:

| Assembly | Zones it carries |
|---|---|
| Chest (core) | chest, back, belly, hips. Holds the mana gem and the pilot |
| Head | helm, neck |
| Arm L / Arm R | upper arm, forearm, hand |
| Leg L / Leg R | thigh, shin, foot |

- **Chest failure:** when chest integrity reaches 0, roll once.
  - **20%: dented.** The frame is downed but the chest can still be repaired: reforge its parts at the smithy (§5.6).
  - **80%: destroyed.** The chest and its parts become scrap. Every limb assembly falls off as a **large world pickup**,
    with its parts and their condition intact.
- **Limb assemblies** are inventory items carrying their `PartState[]`. At the Frame station they can be:
  - **installed whole** onto another chest, which is a one-step swap; or
  - **deconstructed** into their individual parts, which then go into the parts stock to equip on any frame or salvage.
- **A new chest** must be crafted (chest cage recipe plus core housing plus a mana gem) before a wrecked frame can be piloted again.
- **No chest:** armor parts and limb assemblies can still be equipped on the bare skeleton. They give
  **25%** of their AP and resistances, and the frame can't be piloted (no pilot seat, no gem) until a chest is fitted.
  *(The fraction is Claude's default; Mike said "a fraction".)*
- AI frames follow the same rules, so a destroyed enemy chest drops limb assemblies, which are the main salvage source.

### 5.6 Repair

- **Field patch** (repair kit item, usable when not in combat): restores a damaged, unbroken part to `maxCond`, then
  lowers `maxCond` by 15%. Repeated patching wears the part out.
- **Reforge** (smithy anvil): restores `cond` and `maxCond` to full. Costs about 40% of the part's craft materials.
- **Broken parts** cannot be patched. Reforge them for about 70% of the craft cost, or salvage them for scrap.
- **Pilot health** heals with rest (campfire or inn sleep), not in combat.
- Repair takes in-game time: the station advances the clock, as sleeping at the campfire does.

### 5.7 Blacksmith loop: gather → build → equip

**Gather**
- Salvage AI frames you defeat. A destroyed chest drops its limb assemblies whole (§5.6a). A dented chest means the AI frame
  is downed: strip it at the proving ground, where each intact part drops with chance = its condition %. Broken parts give scrap of their tier.
- Descent floors: ore nodes and hide drops, with the tier rising with depth.
- General Store: T1–T2 stock for crowns.
- Materials are inventory items added to `content/items.json` (`ore_iron`, `bar_steel`, `hide_boiled`, …).

**Build (smithy anvil, Frame station)**
- One recipe per part kind × tier, in `recipes.json`: material ids and counts, plus crowns for T4–T5.
- Smelting is a recipe too (ore → bar), so tiers chain.
- Tier is gated by materials only in v1, with no skill XP.

**Equip**
- Done in the Frame station with the frame docked at the smithy.
- **Weight:** total part weight against the skeleton's carry capacity. Going over slows the frame and drains power faster.

### 5.8 Accessories

- 8 slots: 2 belt charms, 4 rune etchings (one each on chest, back, left arm, right arm), 1 pennant (back), 1 helm crest.
- Each gives +1–3% to one stat: coverage, a resistance, power efficiency, swing speed, stability, or repair yield.
- **Stacking:** `total = 1 - Π(1 - b_i)` per stat, capped at 25%. Many small buffs add up to a whole without breaking the game.

### 5.9 Combat and AI frames

- **Controls:** the existing piloting controls (swing, slam, pulse, guard) plus aim through the existing camera rig
  (shoulder / first person). An arm mod adds a bolt thrower that reuses the crossbow aim and fire logic.
- **Hit detection:** each zone gets a box on its limb group. Melee is a swept sphere and bolts are a raycast; the box hit
  gives the zone. Damage type comes from the weapon: blunt for slam, slash for swing, pierce for bolts, rune for pulse.
- **AI** (`ai/brain.ts`, FSM): approach → circle → strike or guard → retreat when power is low.
  - At higher difficulty it aims at zones that already have holes.
  - Loadouts are seeded, like goblin trait rolls: tier mix, missing parts, accessories, and a name.
- **Where:** a proving ground at the treeline east of the green, where the frame already kneels. v1 has 1v1 duels
  against a list of named AI frames, with up to 3 at once as a later step.

### 5.10 Rendering

- Each part kind has a procedural low-poly mesh builder in the current `frame.ts` style (bronze palette, rune seams).
- Per zone, part meshes are merged by material with `mergeGeometries`: about 16 zones × 1–2 materials, so about 30
  draw calls per frame.
- **Condition:** shown as vertex-colour grime/rust and a dent offset, so no new textures.
- **Break:** the part's geometry is removed from the zone merge (the merge is rebuilt for that zone only) and a debris
  copy flies off, falls and fades.
- **Low preset:** debris off, and a merge per limb instead of per zone.

### 5.11 UI

**Frame station (smithy):**
- Reuses the turntable preview from `forge/preview.ts` and the right-hand station panel, folding into tabs:
  Parts / Craft / Repair / Accessories / Paint.
- The Parts tab is a zone list. Each part row shows tier, a condition bar, AP, and Equip / Repair / Salvage buttons.
- Header: AP `n / 300`, weight against capacity, power.

**Piloting HUD:**
- A paper-doll of the 16 zones, coloured by worst part condition and showing holes, like the Project Zomboid health panel.
- A power bar.
- One tap on a zone lists its parts.

**Controls:** every action works with keyboard, gamepad and touch, like the other stations.

### 5.12 Save and lore export

- Profile key `gametool.mech.frames`:
  `{ v: 1, frames: [{ id, name, preset, chest: Assembly | null, limbs: Record<Slot, Assembly | null>, power, accessories }],
  stock: { assemblies: Assembly[], parts: PartState[] } }`, where `Assembly = { kind, parts: PartState[], dented?: boolean }`.
- Old saves with only the woken flag migrate to the `knight-rusted` preset.
- *Submit…* exports a frame design as a lore entry (`entryMarkdown`, type `frame`), so it can go to the lore repo the
  way creature pages do.

### 5.13 Testing

- **vitest** on `mech/sim`, using a seeded RNG:
  - AP totals 60/300
  - layer order
  - coverage gaps
  - leak-through
  - fastener knock-on
  - patch caps
  - reforge cost
  - salvage yields
  - stacking cap
  - weight over capacity
  - chest failure: 20% dented / 80% destroyed over a seeded run, limb assemblies detach intact
  - assembly install and deconstruct round-trip
  - 25% stats without a chest
  - Health 0 → hero dead, world and stock persist, the frame and bag stay at the death spot
  - exposure thresholds, wound accrual, wounds persist through repair and heal on rest, effect stacking
- **e2e:**
  - open the Frame station
  - craft → equip → AP updates
  - a duel smoke test: hits break a part and the HUD shows the hole
  - save → reload keeps condition

### 5.14 Milestones

| | Scope | Done when |
|---|---|---|
| M1 | `mech/sim` + `content/mech/*.json` + unit tests | sim tests pass, catalog sums to 60/300 |
| M2 | Data-driven render; knight frame rebuilt from the `knight-rusted` preset | the frame looks right, piloting is unchanged, e2e is green |
| M3 | Frame station: craft / repair / equip, materials in the inventory, save | the full loop works with debug materials |
| M4 | Hit zones, damage, HUD, chest failure and limb assemblies, one AI frame in a proving-ground duel | parts break in combat; a destroyed chest drops assemblies that can be installed or deconstructed |
| M5 | Gathering (salvage, descent nodes, store), accessories, seeded AI loadouts | the loop runs without debug materials |
| M6 | Lore export, balance pass, Low-preset performance, CHANGELOG | phone at 30+ fps in a duel |

## 6. Decided by Mike

Tales is the host, in 3D. It's a module, not a game. Fallout 4 power armor is the reference. ~60 parts at 1–5 AP each
(60–300 AP total). Project Zomboid protection. Armor breaks and needs repair, with no instant healing. Accessories
stack. Opponents are AI frames. The loop is gather → build → equip. Approach A. The chest binds the limbs: at 0 the
chest has a 20% chance to be dented and repairable, otherwise it's destroyed and the limbs fall off as assemblies.
Assemblies can be deconstructed into parts or installed whole on another chest. Parts work without a chest at a fraction of their stats. Two bars: Armor and Health. Health 0 = death. Limps, aim sway and
the other zone effects come back, driven by exposure, plus lasting wounds that only rest heals.

## 7. Calls made by Claude (correct any of these)

16 zones and the 60-part list · layer order and the fastener rule · tier = AP · the material names per tier ·
`K = 4`, patch −15% maxCond, reforge 40% / 70% of craft cost · power drain and kneel at 0 · chest armor points trigger chest failure · health heals by rest · exposure thresholds, effect sizes, wound heal rate ·
salvage drop = condition % · gating by materials only (no skill XP) · 8 accessory slots, 25% cap · proving ground
east of the green, 1v1 first · bolt thrower as the ranged arm mod · repair advances the clock · per-zone merge rendering.

## 8. Resolved

- Frame destroyed: answered by Mike, now §5.6a.
- Pilot death: Mike decided Health 0 = death (§5.5).

<!-- original questions kept for history -->
1. **Pilot death:** when the chest is breached and the pilot's health hits 0 inside the frame, what happens? Options:
   knocked out and the frame is lost to salvage, knocked out and the frame is kept, or the profile's hero dies.
2. **Frame destroyed:** when chest integrity hits 0, is the frame wrecked (rebuild from scrap), or downed and
   repairable at a cost?
