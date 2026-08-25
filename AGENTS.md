# AGENTS.md — Giang Hồ Huyễn Ảnh (Võ Lâm Chi Mộng)

Reverse-engineered architecture guide for AI coding agents working on this project. This
document was produced by analyzing the reference implementation at
`github.com/ShanKyos/giang-ho-huyen-anh` — a Vietnamese wuxia/xianxia ("kiếm hiệp · tu tiên")
browser game. Use it as the map before touching any system described below.

See `GAME_BUILD_PROMPT.md` in this same directory for a single self-contained prompt that
regenerates the whole app from scratch (useful for bootstrapping a fresh implementation with
an AI app-builder, or for re-grounding an agent that has lost context).

## 1. What this project is

A free-to-play, single-player-with-cloud-sync idle/action web game: you create a wandering
swordsman, pick a sect, grind mobs and dungeons, breakthrough cultivation realms, forge gear,
and eventually ascend to immortality. It is **not multiplayer** — "PK" and social systems are
simulated against scripted NPCs standing in for other players. The only live network calls
during play are an optional LLM-backed NPC chat and a debounced cloud-save sync; everything
else (economy, combat, progression) runs entirely client-side.

Two very different codebases sit side by side and must not be confused:

1. **The web app shell** — React 19 + Vite 7 + Hono + tRPC 11 + Drizzle ORM (MySQL). Handles
   auth, cloud saves, leaderboard, and an AI-NPC chat proxy. Modern, typed, conventional.
2. **The game itself** — one flat, unbundled, un-typed vanilla-JS file,
   `public/game/game.js` (~11k lines), served as a static page and embedded via `<iframe>`.
   No React, no build step, no modules. This is where 95% of the actual game design lives.

Treat these as two projects glued together by `postMessage` and a shared `localStorage` key —
don't try to unify their tooling or conventions; that's an intentional (if unusual) boundary.

## 2. Tech stack

| Layer | Choice |
|---|---|
| Frontend shell | React 19, Vite 7, react-router 7, TanStack Query, shadcn/ui (radix + tailwind "new-york" style), lucide-react |
| API layer | Hono (mounted at `/api/*`), tRPC 11 (`superjson` transformer) |
| ORM / DB | Drizzle ORM, MySQL dialect via `mysql2`, `drizzle-kit` for migrations |
| Auth | Platform OAuth ("Kimi" SSO) + Google Identity Services + Ronin wallet (viem, SIWE-style) |
| Game client | Vanilla JS + Canvas 2D, no bundler, no framework |
| Build | `vite build` (client) + `esbuild` bundling `api/boot.ts` → single `dist/boot.js` (server) |
| Deploy | Docker (plain, always-migrate) **or** Vercel container runtime (migration gated by env) **or** `LOCAL_ONLY=1` fully-offline mode |

## 3. Repo layout (reference implementation)

```
api/                      Hono + tRPC backend
  boot.ts                 Server entrypoint: builds Hono app, mounts tRPC, serves static in prod
  context.ts               tRPC context — resolves ctx.user from the session cookie
  middleware.ts            t.procedure builders: publicQuery / authedQuery / adminQuery
  router.ts                Root appRouter — wires all sub-routers + ping/config
  auth-router.ts            auth.me / auth.logout
  googleRouter.ts           google.login (Google ID-token verify)
  walletRouter.ts           wallet.nonce / wallet.verify (Ronin wallet SIWE-style login)
  leaderboardRouter.ts      leaderboard.list
  npcRouter.ts              npc.status / npc.chat (LLM-backed NPC chat, rate-limited)
  saveRouter.ts             save.get / save.put (cloud save, last-write-wins by timestamp)
  kimi/                     Kimi platform OAuth: auth.ts, platform.ts, session.ts, types.ts
  lib/                      cookies.ts, env.ts, http.ts (unused scaffold), vite.ts (prod static serve)
  queries/                  connection.ts (getDb), users.ts, saves.ts, leaderboard.ts
contracts/                 Shared client+server: constants.ts, errors.ts, types.ts (re-exports db types)
db/
  schema.ts                 users / saves / leaderboard tables
  relations.ts               stub — no Drizzle relations defined
  seed.ts                     stub — no seed data
  migrations/                 drizzle-kit generated SQL + meta journal
src/
  pages/GamePage.tsx         Embeds the game via <iframe src="/game/index.html">, owns cloud-save bridge
  pages/Login.tsx             Google / Ronin wallet / "play offline" login card
  pages/NotFound.tsx
  hooks/useAuth.ts            wraps trpc.auth.me, redirect-on-unauthenticated option
  components/AuthLayout*.tsx  UNUSED dashboard-shell boilerplate left by the app scaffold — do not wire in, delete instead
  providers/trpc.tsx          tRPC + React Query client setup
  lib/lang.ts                 React-shell i18n, shares the `vlcm_lang` localStorage key with the game
public/game/
  index.html                 Standalone page: canvas + all HUD/panel DOM, loads lang.js then game.js
  game.js                     The entire game engine (see §6)
  lang.js                     Runtime text-interception i18n layer (patches canvas text + MutationObserver)
  style.css
  assets/                     mobs/, maps/, items/, dantian/, sects/, skills/, mounts/, tien/ sprites
```

## 4. How the shell and the game talk to each other

- **Embedding**: `GamePage.tsx` renders `<iframe src="/game/index.html">`. The game is a fully
  static asset tree served from `public/game/` — Vite/React never touch it at build time beyond
  copying it.
- **Boot handshake**: the game posts `{type:'vlcm:ready'}` to `window.parent` once its own
  local save/localStorage init is done. The shell waits for this before pushing cloud data.
- **Cloud-load**: the shell posts `{type:'vlcm:cloud-load', data: <JSON string>}` into the
  iframe. The game only overwrites its `localStorage['vlcm_save']` if the cloud copy's
  `savedAt` is newer; if the player is already mid-session it shows a "reload to use newer
  save" toast rather than hot-swapping live state.
- **Save-up**: every time the game autosaves it posts `{type:'vlcm:save', data: <JSON string>}`.
  The shell debounces this (1.5s) then calls `trpc.save.put.mutate({data, savedAt})`, with up to
  3 retries (5s apart) on failure. All `postMessage` calls are origin-checked against
  `window.location.origin` on both ends — preserve that check in any rewrite.
- **i18n coupling**: the React shell and the vanilla game do **not** share a component-level
  i18n system. They only share the `localStorage['vlcm_lang']` key; each side reloads the page
  after a language toggle to pick up the change. The game itself only ever emits Vietnamese
  strings — `lang.js` translates them after the fact by monkey-patching
  `CanvasRenderingContext2D.prototype.fillText/strokeText/measureText` and running a
  `MutationObserver` over the DOM. This is fragile by design; a rewrite should prefer real
  `t('key')` calls if localization quality matters, but preserve the *decoupling* (game logic
  never blocks on translation availability).
- **No other coupling.** The game has no direct import of, or dependency on, any React/tRPC
  code. It could be dropped into any host page that implements the same three message types.

## 5. Auth, database, and API surface

### Auth — three providers, one session cookie
All three converge on cookie `kimi_sid` (name/lifetime defined once in `contracts/constants.ts`
as `Session.cookieName` / `Session.maxAgeMs = 365d`) containing a first-party HS256 JWT
(`{unionId, clientId}`, signed with `APP_SECRET`, 1-year expiry, **no refresh/revocation** —
logout only clears the cookie client-side).

1. **Platform OAuth ("Kimi")** — real OAuth2 authorization-code flow against a
   `KIMI_AUTH_URL`/`KIMI_OPEN_URL` platform: exchange code → verify the platform's access token
   via its JWKS → fetch profile → upsert user by `unionId = <platform user_id>` → mint our own
   session JWT. If you don't have an equivalent platform, **skip this provider** and keep
   Google + wallet login as the two real-world-usable options.
2. **Google Identity Services** — client gets a Google ID token; server verifies it against
   Google's JWKS (`issuer` ∈ `accounts.google.com`, `audience = GOOGLE_CLIENT_ID`); `unionId =
   "google:" + sub`.
3. **Ronin wallet (SIWE-style)** — `wallet.nonce({address})` returns a signable message + 5-min
   in-memory nonce; `wallet.verify({address, signature})` checks it via `viem.verifyMessage`;
   `unionId = "ronin:" + address.toLowerCase()`. Pure off-chain signature auth — **no on-chain
   reads/writes anywhere**, `viem` is only used for address validation + message verification.
   Frontend detects the wallet via both legacy `window.ronin` and EIP-6963 `announceProvider`.

`OWNER_UNION_ID` env: whichever account's `unionId` matches this gets `role:"admin"` re-applied
on every upsert (not just first login). Note: `adminQuery` middleware exists but **no router
currently uses it** — there is no admin panel yet, this is scaffolding for one.

### Database (MySQL via Drizzle, `drizzle(url, {mode:"planetscale"})`)

- `users(id, unionId UNIQUE, name, email, avatar, role enum[user,admin], createdAt, updatedAt, lastSignInAt)`
- `saves(id, userId UNIQUE FK→users, data mediumtext, savedAt bigint, updatedAt)` — one row per
  user, whole-game-state JSON blob, upserted on every cloud save.
- `leaderboard(id, userId UNIQUE FK→users, sect, level, realm, kills, updatedAt)` — refreshed as
  a side-effect of every successful `save.put` (parses `JSON.parse(data).player` for `sect`,
  `level`, `dantian.realm`, `kills`; **silently swallows parse errors** — if you change the save
  schema's shape, leaderboard updates can silently stop working with no error signal. Add
  logging here in a rewrite).

### tRPC surface (`api/router.ts`)

| Namespace | Procedure | Auth | Purpose |
|---|---|---|---|
| — | `ping` | public | health check |
| — | `config` | public | `{localOnly: LOCAL_ONLY==="1"}` drives offline-mode UI |
| `auth` | `me` / `logout` | authed | current user / clear session cookie |
| `save` | `get` / `put` | authed | cloud save read/write, last-write-wins by `savedAt` |
| `leaderboard` | `list` | public | top 50, joined with user name/avatar |
| `wallet` | `nonce` / `verify` | public | Ronin wallet login |
| `google` | `login` | public | Google login |
| `npc` | `status` / `chat` | public | LLM NPC chat proxy, rate-limited 20/day per IP, 10-min response cache, 6s timeout, **always has a scripted fallback line** so a dead LLM never breaks the game |

### Env vars (`.env.example` — extend this list, the reference repo's copy is incomplete)

`APP_ID`, `APP_SECRET` (dual use: OAuth client_secret **and** session-JWT HMAC key — consider
splitting these in a rewrite), `DATABASE_URL`, `VITE_KIMI_AUTH_URL`, `VITE_APP_ID`,
`KIMI_AUTH_URL`, `KIMI_OPEN_URL`, `OWNER_UNION_ID`, `GOOGLE_CLIENT_ID`, `VITE_GOOGLE_CLIENT_ID`
— plus, read directly from `process.env` in the reference code but **missing from
`.env.example`**: `LOCAL_ONLY`, `LLM_API_KEY`, `LLM_BASE_URL` (default
`https://api.groq.com/openai/v1`), `LLM_MODEL` (default `openai/gpt-oss-120b`),
`LLM_REASONING_EFFORT` (default `"low"`), `PORT`, `NODE_ENV`, `RUN_DB_MIGRATE` (Vercel path
only). **Document every one of these in `.env.example` in this project** — don't repeat that
gap.

`LOCAL_ONLY=1` is a first-class deployment mode: hides login/cloud-save/leaderboard UI
entirely, game runs purely off its own `localStorage`. Treat it as a supported target, not an
afterthought.

## 6. The game engine (`public/game/game.js`)

### Structure
One flat script, `'use strict'`, no IIFE wrapper, no modules. Top-level `const`/`let`/`function`
declarations live directly in script scope; many are also hung off `window.*` so inline
`onclick="..."` HTML handlers in `index.html`-generated markup can reach them
(`window.breakthrough`, `window.doTanPham`, `window.aiChatSend`, etc.). **If you rewrite this
into modules, preserve execution order** — several top-level statements (image preloading,
initial menu bootstrap, cloud-save-sync IIFE, AI-NPC status ping) run immediately at parse
time, not inside an explicit `init()`.

- **Rendering**: two canvases. Main `#game` canvas 2D context draws the entire world every
  frame with raw `fillRect/arc/ellipse` + preloaded `Image()` sprites (graceful flat-color
  fallback while images load). A small `#minimap` canvas is drawn separately.
- **UI**: plain DOM overlay, not canvas — `index.html` defines all panels
  (`#hud`, `#skillbar`, `#panel-char`, `#panel-inv`, `#panel-bag`, `#panel-skill`, `#panel-map`,
  `#panel-settings`, `#panel-qlog`, `#panel-quest`, `#panel-relation`, `#sect-select`,
  `#quze-screen`, `#sect-ceremony`, `#cheat-console`), and `game.js` fills them via
  `innerHTML = <generated string>` per-panel render functions, toggling visibility with a
  `.hidden` class. There's no virtual DOM here — expect full-panel `innerHTML` rewrites on
  state change, not surgical DOM patches.
- **Game loop**: standard `requestAnimationFrame` — `update(dt)` (physics/AI/combat/economy/
  quests/weather/clock) then `render()`, `dt` from `performance.now()`.
- **`lang.js` load order matters**: it must load *before* `game.js` because it patches
  `CanvasRenderingContext2D.prototype` methods and installs a `MutationObserver` that `game.js`
  relies on transparently.

### The one global mutable state tree
```js
let player = null;   // see below — the single source of truth for everything player-owned
let mobs = [], pickups = [], projectiles = [], effects = [], floats = [], decor = [], mists = [];
let questIdx, questProg, questState, sideStates = {};
let curMap = 'daohoa';
let camera = {x:0, y:0};
let DGN = null;       // active dungeon run
let TRIB = {...};     // active tribulation (breakthrough minigame)
let MATON = {...};    // world-boss event scheduler
```
`player` is built by `newPlayer(sectKey)` and upgraded on every load by a long chain of
`if (player.field == null) player.field = default` statements in `loadGame()` — **that backfill
block is the closest thing this codebase has to an authoritative state-shape doc**. When adding
a new player field, add its default there too, or old saves will crash on load.

### Five progression systems — do not conflate these

| System | State field | Shape | What it gates |
|---|---|---|---|
| **Character level** | `player.level`, `player.xp` | 1–120, hand-tuned table to lvl 9 then exponential | stat points, skill-slot unlocks |
| **Đan Điền (cultivation realm)** | `player.dantian = {realm, tuvi}` | 10 stages, Phàm Nhân → Hóa Thần | atk/hp multipliers, unlocks tribulation (realm≥5), ascension at realm 9 |
| **Kinh Mạch (meridians)** | `player.meridians{}` | 8 independent tracks, level 0–20 each, spend `player.khi` | flat stat-per-point (hp/qi/atk/def/eva/crit/aspd/all) |
| **Tuyệt Học (weapon arts)** | `player.amkhiX`, `player.bow`, `player.gangkhi` | 3 independent 7-tier tracks | status-effect procs (poison/stun/pierce/etc), unlocked by level |
| **Võ Học Phổ (skill codex)** | `player.vohoc{}`, `player.skillLv{}` | ~40 sect/school skills + ~30 fusion ultimates, each independently leveled 1–120 | active skillbar abilities |

The dantian-realm **icon filenames** (`r0_phan_nhan` … `r8_hon_nguyen`) use a *different*
naming scheme than the realm names themselves and are pure asset lookups, not a separate
system. The meridian-system icon filenames (`k0_thaiam` … `k7_doc`) belong to Kinh Mạch, a
*third*, unrelated system. Keep these three straight in any spec or code you write — this is
the single easiest thing to get wrong when reconstructing this game from asset filenames alone.

### Breakthrough mechanic
Realms 1–4: gacha roll vs. a fixed success rate, cost `tuvi+silver+mat`, fail = lose half
`tuvi`. Realms 5–9: a real-time **Lôi Kiếp (tribulation) dodge minigame** — telegraphed AoE
lightning strikes, N allowed hits before failure, survive to succeed. Realm 9 success triggers
`ascendToImmortal()` (cosmetic/mechanical "immortal" state).

### Combat
Real-time action combat inside the same `update(dt)` loop — no separate battle scene. Basic
attack + up to 5 skillbar slots, damage formula stacks combo/element/level-gap-suppression/
pierce/shield/mitigation modifiers before a soft `def` formula (`1 - def/(def+250)`). Built-in
**auto-farm/AFK mode** (`player.auto`) auto-seeks, auto-attacks, auto-casts off-cooldown
skills, and auto-heals — this is a core feature, not a cheat, and pauses itself near bosses to
force manual play. Bosses use telegraphed wind-up → warning-visual → execute patterns. "PvP" is
entirely simulated against scripted neutral NPCs (`duHiep1/2/3`) — there is no real multiplayer
netcode anywhere.

### Items
12 equipment slots, 5-tier rarity ladder, 1–10 item "Giai" (era/tier), enhancement ladder 0→+11
with escalating risk (safe → gem-gated with downgrade-on-fail → NPC-only with
destroy-on-fail-unless-insured), rarity-tier-up, era-tier-up, element reroll, 4 socket-gem
types, and a 4-set "ancient artifact" system with hidden multi-piece bonuses. Drop odds are
gated by mob source tier (normal/elite/guardian-boss/gate-boss), with a pity counter guaranteeing
a high-rarity drop after enough guardian-boss kills without one.

### World
8 overworld maps + 7 matching instanced dungeons, each map tagged `safe`/`pk`/`freepk`/
`dungeon`, gated by level via visualized "Ải cấp" chokepoints, connected by bidirectional
gates. Mobs are static hand-placed packs per map (not random encounters) that aggro on
proximity and respawn individually. Layered world simulation on top: day/night + season clock,
weather, a rotating world-boss event, daily bounties, wandering tamable horses, and wandering
NPC cultivators with a relationship ("Nhân Mạch") system.

### Sects
7 playable sects (each: element, role, home map with +5% damage bonus there, two sect skills,
a 10-tier sect artifact weapon) + 1 sect-less starter class. New characters roll 3 traits + a
personality via a gacha intro screen, then get offered permanent sect selection at level 10.
Element (Ngũ Hành) advantage/disadvantage modifies damage in a 5-way cycle.

### Save/load
**Plain `JSON.stringify`, no compression**, stored at `localStorage['vlcm_save']`
(`{player, questIdx, questProg, questState, victory, curMap, sideStates, savedAt}`). Every save
also `postMessage`s the same payload to the parent frame (see §4). Load runs the full
backfill/migration chain described above, then grants offline-idle gains capped at 8h based on
elapsed real time and current realm/bonuses.

### Known dead code / quirks in the reference implementation
- Several core functions are defined **twice** in the file (`castSkill`, `updateHud`,
  `applySkillIcons`, `drawNpc`, `renderInv`, `renderPanel`, `togglePanel`, `closePanels`,
  `tryTalk`, `vhLearned`) — only the **later** definition in file order is live (JS function
  hoisting means the last declaration wins). If refactoring, delete the earlier copies rather
  than editing them — one contains a real bug (an undefined `_st` reference) confirming it's
  truly unreachable.
- `window.RELEASE_BUILD` gates out the cheat console and QA-only test-mode toggles for shipped
  builds; `?test=1`/`?max=1`/`?sect=` query params exist for QA quick-start.
- No automated tests, no linter, no bundler for this file — the entire dev loop is "edit
  `game.js`, reload the page." Don't assume CI coverage exists for it.
- Hard array caps exist throughout (`effects` ≤400, `floats` ≤70, inventory ≤30, `+plus` ≤11)
  as defensive limits for a long-running client-only session — preserve these in a rewrite,
  they're deliberate, not arbitrary.

## 7. Dev workflow

```
npm install
cp .env.example .env        # fill in whichever auth providers you're actually using
npm run db:generate          # after schema.ts changes
npm run db:migrate
npm run dev                   # single Vite process; /api/* proxied in-process to Hono
npm run check                 # tsc -b
npm run lint
npm test                      # vitest
npm run build && npm start    # production build + run (esbuild-bundled server)
```

Two independent deploy paths exist in the reference repo: a plain Dockerfile that always runs
migrations at container start, and a Vercel-container Dockerfile that gates migrations behind
`RUN_DB_MIGRATE=1`. Pick **one** consistent migration strategy in a rewrite rather than keeping
both behaviors — that inconsistency was flagged as a real gap in the source project.

## 8. Conventions for agents working here

- Don't try to port `game.js` to React/TypeScript wholesale as a first move — it's a large,
  interdependent, hand-tuned system; incremental extraction (pulling one subsystem, e.g. combat
  math, into a tested module while keeping the rest inline) is far lower-risk than a big-bang
  rewrite.
- When adding a new player-state field, always add a corresponding backfill default in the load
  path — this is how the existing codebase avoids breaking old saves, and it's cheap insurance.
- Keep the shell/game boundary intact: the shell should only ever talk to the game via the
  three `postMessage` types (`vlcm:ready`, `vlcm:cloud-load`, `vlcm:save`) plus the shared
  `vlcm_lang` localStorage key. Resist the urge to reach into the iframe's internals directly.
- Centralize env var access through one module (the reference project's `npcRouter.ts` reading
  `process.env.LLM_*` directly, bypassing its own `api/lib/env.ts`, is the anti-pattern to
  avoid).
- If you add admin-only functionality, use the existing `adminQuery` tRPC procedure builder
  rather than hand-rolling role checks.
- Delete unused scaffolding rather than leaving it half-wired (the reference repo's unused
  `AuthLayout.tsx`, `db/relations.ts` stub, and `api/lib/http.ts` are examples of what not to
  leave behind).
