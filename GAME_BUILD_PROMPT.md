# Build prompt: Giang Hồ Huyễn Ảnh (Võ Lâm Chi Mộng)

Paste everything below this line as a single prompt to an AI app-builder or coding agent to
generate the game from scratch. It's a reverse-engineered specification of a real Vietnamese
wuxia/xianxia web game — trim any section you don't need, but keep sections together (e.g.
don't ask for "combat" without "the five progression systems," they're load-bearing on each
other).

---

Build **"Giang Hồ Huyễn Ảnh"** ("Illusory Rivers and Lakes"), a free-to-play, single-player,
browser-based wuxia/xianxia (kiếm hiệp · tu tiên) action-RPG with cloud save sync. All in-game
text is in Vietnamese. The player controls a wandering swordsman who joins a martial sect,
grinds monsters and dungeons, breaks through cultivation realms, forges gear, and can
eventually ascend to immortality. This is **not multiplayer** — simulate "PK" (player-killing)
against scripted neutral NPCs standing in for other players; don't build real netcode.

## Architecture

Build this as **two loosely coupled layers**, not one monolith:

1. **A thin React app shell** (React + Vite + a typed API layer of your choice, e.g.
   tRPC/Hono, or REST) that owns: authentication, cloud save persistence, and a public
   leaderboard. Keep it small.
2. **The actual game**, as a self-contained client-side app (canvas-based 2D, real-time, not
   turn-based) embedded into the shell via `<iframe>`, communicating with the shell only
   through `postMessage` (never direct DOM/JS access across the boundary):
   - Game → shell, once at boot, when its own local save is loaded: `{type:'ready'}`
   - Shell → game, once authenticated and cloud data is available: `{type:'cloud-load', data: <serialized save>}`
   - Game → shell, on every autosave: `{type:'save', data: <serialized save>}`
   - The shell debounces incoming saves (~1.5s) before writing to the backend, retries a few
     times on failure, and never blocks gameplay on save success — the game always keeps a
     local (`localStorage`) copy as the source of truth, and treats cloud save as sync, not
     as the only copy.
   - The game only accepts a cloud-load payload if its timestamp is newer than its own local
     save; if the player is already mid-session, prompt to reload rather than hot-swapping
     live state under them.
   - Origin-check every postMessage on both ends.

Auth: support at least two of — (a) Google Sign-In (verify the ID token server-side against
Google's JWKS, derive a stable user id from `sub`), (b) a crypto wallet "sign a message" login
(nonce → sign → verify, no on-chain transactions needed, purely for identity), (c) your own
platform SSO if you have one. Converge all providers on one internal user id and one session
cookie (long-lived, e.g. ~1 year, HttpOnly, environment-aware SameSite/Secure). Also support a
**fully offline mode** (an env flag) that hides all login/cloud UI and runs purely off local
storage — this should be a first-class supported target, not an afterthought.

Database (3 tables is enough): `users` (id, external union-id unique, name, email, avatar,
role, timestamps), `saves` (one row per user, full serialized game-state blob, a client-supplied
timestamp used for last-write-wins conflict resolution, updated-at), `leaderboard` (one row per
user, sect, level, cultivation-realm, kill count, updated-at — refreshed as a side effect of
every successful cloud save; wrap the parse in error handling and log failures, don't swallow
them silently).

Optional but recommended: an LLM-backed NPC chat feature for 2–3 named flavor NPCs, each with a
distinct persona and a hard system-prompt constraint to stay in-character (no modern
vocabulary, never admit being an AI, never promise concrete rewards). Rate-limit per IP per
day, cache repeated questions briefly, and — critically — **always have a scripted fallback
line per NPC** so a missing API key, timeout, or provider outage never blocks or breaks the
game; the chat feature should degrade invisibly to "NPC says a canned line" rather than erroring.

## The game itself

Real-time action combat rendered on an HTML canvas (2D context), classic
`requestAnimationFrame` game loop (`update(dt)` then `render()`). All HUD/menu/panel UI is DOM
overlay on top of the canvas, not drawn on the canvas — build panels as toggleable
absolutely-positioned elements the game code fills with generated markup. Persist a settings
blob (volume, low-fx mode, minimap toggle, etc.) separately from the save file, and gate the
in-game cheat/debug console behind a build flag that's off in the shipped build.

### Player state
A single player object holds: identity (chosen sect, name, gender, a few gacha-rolled
personality "traits"), position/facing, level + XP, four raw stats (str/agi/def/vit) with
unspent points granted per level, several currencies (a main gold, a couple of forge
materials, socket-gem types, a codex-unlock currency, a passive "true qi" resource), equipment
by slot, an inventory array (capped, e.g. 30 slots), and state for each of the five progression
systems below. Recompute all derived combat stats (attack, max HP, crit, evasion, etc.) from
raw stats + equipment + all progression bonuses in one central function whenever anything
changes — don't scatter derived-stat math across the codebase.

### Five distinct progression systems — keep these conceptually separate, don't merge them

1. **Character level** (e.g. 1–120): standard XP curve, grants stat points and unlocks skill
   slots at thresholds.
2. **Cultivation realm** ("Đan Điền"): a ~10-stage ladder from mortal to a near-immortal tier,
   each stage a flat multiplier to attack/HP/regen. Early stages: a straightforward
   gacha-style breakthrough roll (spend a progress currency + gold + material; success rate
   decreases each stage; failure refunds partial progress). Later stages (roughly the back
   half): gate the breakthrough behind a **real-time dodge minigame** — a short "heavenly
   tribulation" event with telegraphed area-of-effect strikes the player must dodge, allowing a
   few hits before failure, harder at higher stages. Reaching the final stage triggers a
   permanent "ascension" cosmetic/mechanical state change.
3. **A set of independent minor stat tracks** (e.g. 8 of them, themed as body meridians/energy
   channels), each leveled separately by spending the passive regenerating currency, each
   granting a small amount of one specific derived stat (HP, qi, attack, defense, evasion,
   crit, attack speed) or a a smaller amount of everything for the last one.
4. **A small number (2-3) of independent equipment-adjacent mastery tracks** (e.g. "hidden
   weapons," "archery," "body-tempering") each with ~7 tiers, unlocked by character level, each
   tier adding a proc effect (poison, slow, stun, bonus crit, execute-under-threshold, etc.)
   rather than a flat stat.
5. **A skill codex**: a large catalog (dozens) of learnable active skills grouped by fictional
   school/style. Some are freely granted to sect members at a level threshold; others must be
   found as random drops (a "manual"/"technique fragment" item) and unlocked once the player
   reaches a required cultivation-realm gate. Layer a smaller set of "fusion" ultimate skills
   on top, each requiring two specific prerequisite skills already learned plus extra currency
   — these should feel like a capstone, not a normal unlock. Every learnable active skill levels
   independently (its own 1–120 track) with milestone breakpoints that grant flat bonuses and a
   visual/mechanical "evolution" at a few thresholds (more projectiles, wider area, etc).

### Combat
No separate battle scene — everything happens live on the same canvas as movement. A basic
melee attack on a cooldown, plus a small number of equipped active-skill slots (5-ish) that
each map to a distinct visual pattern (cone, projectile, self-centered AoE, dash-strike,
buff). Damage calculation should stack, in order: a short-combo bonus window, an
elemental-advantage/disadvantage multiplier (a 5-element "beats" cycle, e.g.
metal>wood>earth>water>fire>metal), a level-gap suppression penalty against much-higher-level
bosses (so undergeared players can't trivially punch far above their weight), pierce/shield
interactions, then a soft diminishing-returns defense mitigation formula (something like
`1 - def/(def + K)` for a tunable constant `K`), floored at a minimum damage. Layer
life-steal/qi-steal and a small stun-on-hit proc from higher cultivation realms afterward.

Mobs live in fixed hand-placed packs per zone (not random spawns), aggro within a radius,
chase, and attack on their own cooldown within their own range; packmates alert each other on
first hit, capped in low-level "safe" zones so new players aren't overwhelmed. Give each map a
small number of named mid-bosses ("guardians") plus one gate/final boss, each using a
**telegraph-then-execute** attack pattern (wind-up timer + visible warning shape, then the
actual hit) so boss fights read as "learn the pattern and dodge," not just a stat check.
Clearing all guardians on a map should unlock physical access to its gate boss.

Build in a genuinely first-class **auto-farm/AFK assist mode**: a toggle that makes the
player character auto-target the nearest normal mob within a configurable radius, auto-attack,
auto-cast off-cooldown skills, and auto-heal below a configured HP threshold — but have it
automatically pause itself near any boss to force manual play. This is a deliberate
quality-of-life feature for a grind-heavy game, not an exploit to patch out.

Simulate "PK"/PvP entirely against a few tiers of scripted neutral NPCs that stand in for
other players, restricted to designated non-safe zones, with a "crime"/reputation counter that
rises if you kill them outside a designated free-for-all zone and decays over time; give a
small chance for a killed NPC to "remember" and hunt the player back later for flavor.

Add a handful of short instanced dungeons (one per overworld zone), each a linear 2-3-wave
gauntlet ending in a unique boss with better-than-normal guaranteed loot, entered via a portal
gate and exited back to the overworld on completion or failure.

### Items and equipment
Roughly a dozen equipment slots (weapon, several armor pieces, two accessory/ring slots, plus
2-3 "special" slots — a cosmetic cloak, a companion pet, wings — obtained only via
crafting/boss drops, not the normal loot table). A 5-tier rarity ladder (common → uncommon →
rare → epic → legendary, each a flat multiplier) crossed with a separate "era/tier" number
tracking content progression independent of rarity. Gate drop quality by monster source tier
(normal trash < named elite < mid-boss < final boss), with a pity counter that guarantees a
high-rarity drop after enough top-tier-boss kills without one.

Build an enhancement ladder with escalating risk as the numbers get higher: a safe,
always-succeeds tier for the first several levels using only a common material; a
mid tier requiring a rarer gem with a real (but not punishing) fail chance that only
knocks the enhancement down one level on failure; and a late tier, doable only at a special
NPC, with a real chance to **destroy the item outright** on failure unless the player consumes
an insurance item to protect it. Layer on a rarity-tier-up system (spend materials to promote
an item to the next rarity), an "item era" promotion system that carries forward its
enhancement level at reduced base stats, an elemental-reroll option, a few types of
consumable socket gems with different risk/reward profiles, and a multi-piece "ancient artifact
set" system (obtained from a special boss-event loot box or a fragment-exchange currency) with
hidden bonuses that activate at 2/3/5 pieces equipped.

### World
Design 6-8 overworld zones with an explicit level range and a zone type (fully safe / PK-
enabled / free-for-all PK / instanced-only), connected by two-way travel gates, with a couple
of physically-blocked "level gate" chokepoints that visibly show the required level before
letting the player through to harder content. Populate each zone with hand-placed monster
packs (not random encounters) matching its level range, plus a small number of named
mid-bosses and one final zone boss. Layer in ambient world simulation for flavor: a day/night
and season clock, weather effects, a rotating "world boss" event that moves between zones on a
timer, a daily bounty-quest system, and a few wandering NPCs the player can build a relationship
with (rival, sworn sibling, mentor, romantic partner, disciple) purely for flavor/passive
bonuses — none of this needs to be deep, just present.

### Sects
Design 6-8 playable martial sects (plus one sect-less "wanderer" starting class), each with: an
elemental affiliation feeding the 5-element damage cycle above, two signature skills (an early
one and a level-gated ultimate), a "home" zone that grants a small damage bonus there, and its
own long-tier signature-weapon upgrade track. New characters start sect-less, get a short
gacha-style character-creation flow (roll a few starting traits + a personality archetype, then
name the character), and get offered a one-time permanent sect choice around character level 10.

### Monsters
Give each zone 4-8 unique monster types plus its own set of 3-4 named bosses (3 "guardian"
mid-bosses + 1 final gate boss), scaling roughly with the zone's level range. A handful of
elite/ranged/status-effect variants (poison attackers, ranged archers, etc.) keep the mob
roster from feeling flat.

### Save system
Serialize the entire game state as plain JSON (compression is optional, not required) into
`localStorage`, and also relay it to the parent frame via `postMessage` on every autosave
(triggered by meaningful events — breakthroughs, boss kills, forging, quest completion — not
just a fixed timer alone). On load, run every existing save through a **migration/backfill
pass**: for any field your current schema expects that an older save doesn't have, fill in a
sensible default rather than crashing. Grant offline-idle progress (a passive currency, scaled
by time-away capped at a reasonable max like 8 hours, boosted by cultivation realm) on login,
shown in a short summary popup.

## What NOT to build
No real-money purchases, no ads, no server-authoritative multiplayer/netcode, no on-chain
smart-contract calls (wallet login is identity-only). Keep the LLM NPC chat feature strictly
optional and non-blocking — the game must be fully playable and complete with zero network
calls beyond the auth/save sync described above.

## Engineering notes for whoever builds this
- Keep the shell (auth/save/leaderboard) and the game (everything else) as separably-testable
  units connected only by the `postMessage` contract above — resist merging their state
  management or tooling.
- Centralize derived-stat recalculation, environment-variable access, and save-schema
  defaults/migration each in exactly one place — this is the single highest-leverage thing
  that keeps a game like this maintainable as content is added over years.
- Favor a config-object-driven design for zones, monsters, sects, and progression tables (data
  tables keyed by id, not scattered inline conditionals) so balance changes and new content
  don't require touching combat/engine code.
- It is fine — even expected — for the client-side game logic to be the vast majority of the
  codebase by line count, and for the backend to stay intentionally small (auth + save +
  leaderboard + one optional chat proxy). Don't over-engineer the backend for a
  single-player-with-sync game.
