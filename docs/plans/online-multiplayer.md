# Online 3-Player Multiplayer Rooms

Plan for [issue #4](https://github.com/Redexing/shangdaren/issues/4). This document is the review copy. No game code changes with it.

## 1. Goals & Requirements

- **No account system.** Any player can create a room with a **4-digit passcode** (`0000`–`9999`), share the room ID/link and passcode offline, and let two other players join until the table reaches 3 seats.
- **Per-seat identity on join.** Each player chooses a **nickname** and picks one of the three existing voice personas (`xiaoxiao` / 晓晓, `xiaoxuan` / 晓萱, `yunyang` / 云扬) to speak their calls.
- **Header `Rooms` link.** A `Rooms` (`房间`) link in the header opens the active rooms directory (`rooms.html`) where players can browse live rooms, create a room, join with a passcode, or rejoin their current seat.
- **Auto-start at 3 players.** Once Seat 2 fills, the server shuffles and deals 15 cards per seat and starts the hand using the exact existing Shangdaren rules.
- **1-hour inactivity garbage collection.** Any room with no gameplay or lobby activity for more than 1 hour is automatically closed and deleted.
- **Brief disconnect tolerance (30s+).** Dropping Wi-Fi, locking a phone screen, or refreshing the tab does not kick the player or end the hand; reconnecting restores their exact seat and table state.
- **Minimal server state & preserve `github.io` hosting.** The PWA stays a zero-dependency, zero-build static site published from `release` to `https://redexing.github.io/shangdaren/`. Offline single-player (`New Game (Play)`) and `Watch Bot Game` continue to work unchanged without network access.

---

## 2. Hosting & Storage Backend Research

### Can the game still be hosted on `github.io`?

**Yes — the frontend PWA stays on `github.io`.** GitHub Pages only serves static files, so it cannot by itself store a shared room list, validate passcodes, hold WebSocket connections, or keep each player's 15-card `HAND` (`暗牌`) hidden from the other two browsers. However, a static PWA hosted on `https://redexing.github.io/shangdaren/` can talk cross-origin (HTTPS + WSS with CORS) to a tiny external backend using native browser `fetch()` and `WebSocket` — keeping zero frontend dependencies and the existing `docs/plans/auto-publish.md` release flow intact.

### Backend Options Comparison

| Option | PWA on `github.io`? | Free Tier (2026) | Authoritative Secret Hands? | 1-Hour GC | Operational Simplicity |
|---|---|---|---|---|---|
| **A. Cloudflare Workers + SQLite Durable Objects (Recommended)** | Yes (CORS + WSS) | **$0/mo** (Workers Free): 100k req/day, 13,000 GB-s/day, 5M SQL reads/day, 100k SQL writes/day, 5 GB storage. Never pauses. | **Yes.** Worker imports `src/js/rules.js` & `deck.js` directly; each seat only receives its own hand. | **Built-in** (`storage.setAlarm` + `storage.deleteAll`). | **Highest.** Single `wrangler deploy`, zero VMs, zero DB servers, native WebSocket Hibernation. |
| **B. Firebase Realtime Database (Spark Plan)** | Yes | **$0/mo**: 100 concurrent connections, 1 GB storage, 10 GB/mo downloads. Never pauses. | **No** (without paid Blaze Cloud Functions). One browser acts as host and can inspect all hands; game stalls if host drops. | **Weak.** No server cron on Spark; requires lazy client filtering/deletes. | Medium, but requires Firebase SDK (breaks zero-dependency client) or custom REST/SSE plumbing. |
| **C. Minimal Node.js Server + Local SQLite w/ AES-256-GCM at Rest** (Fly.io / Render / AWS Lightsail) | Yes (or same host) | Free tiers spin down after ~15m idle (breaks live WS); always-on is ~$3–5/mo. | **Yes.** Node ESM imports `src/js/rules.js` directly. | Simple `setInterval` sweep over SQLite rows. | Medium. Own a VM/container, persistent disk volume, TLS, and master key secret. |
| **D. Supabase Free / WebRTC P2P** | Yes | Supabase Free: 200 WS conns, **pauses DB after 7 days of inactivity**. WebRTC still needs signaling + TURN servers. | Supabase: No without Edge Functions. WebRTC: No (host sees all cards). | Manual / external cron. | Poor fit for a casual low-traffic hobby card game. |

### Why Option A (Cloudflare Workers + SQLite Durable Objects) Is Recommended

1. **Zero-ops SQLite per room with native WebSocket Hibernation.** Every room maps to one isolated SQLite-backed Durable Object (`GameRoom`). Using the WebSocket Hibernation API, idle connected players stay connected at Cloudflare's edge while accruing **zero** duration billing. Incoming WebSocket messages count at a 20:1 ratio (~250 messages for a full 3-player hand ≈ ~15 billed requests), so the 100,000 requests/day free tier covers thousands of games per day.
2. **Direct reuse of existing pure ESM domain code.** Because `src/js/card.js`, `src/js/deck.js`, `src/js/player.js`, `src/js/rules.js`, and `src/js/voice_lines.js` have zero DOM dependencies, the Cloudflare Worker imports them directly. There is only one copy of the rules engine.
3. **True hidden-information enforcement.** The server holds the shuffled `Deck` and all three `hand` arrays in SQLite and sends each WebSocket a seat-sanitized snapshot where opponents' hands are reduced to `{ handCount }`.
4. **Native 1-hour GC.** Durable Object Alarms (`ctx.storage.setAlarm`) wake a hibernated room right at `lastActivityAt + 3600_000`, close any open sockets, unregister from the directory, and call `ctx.storage.deleteAll()`.
5. **Encryption at rest without extra infrastructure.** Cloudflare encrypts Durable Object SQLite storage at rest automatically, and the backend stores no user accounts or PII — only ephemeral nicknames, voice IDs, salted passcode hashes, seat token hashes, and live hand state wiped after 1 hour. If defense-in-depth application-level encryption is also wanted, a ~25-line Web Crypto `AES-GCM` wrapper using `wrangler secret put ROOM_MASTER_KEY` can encrypt the serialized `game_state` blob before writing to SQLite.

### Fallback Scheme (Option C): Self-Managed Node.js + Encrypted Local SQLite

If Cloudflare is ever avoided in favor of a single-process Node.js server (Fly.io, AWS Lightsail, or a VPS), the exact same shared engine (`src/js/multiplayer_engine.js`) and HTTP/WS protocol work unchanged:

- **Runtime**: Node.js 22+ native ESM (`node:http`, `node:sqlite`, `node:crypto`) + minimal WebSocket upgrade handler.
- **Encryption at rest**: Load a 32-byte `ROOM_MASTER_KEY` from the hosting platform's secret store (Fly Secrets / AWS Secrets Manager / env var). Encrypt each room's JSON state blob with `AES-256-GCM` (fresh 12-byte random IV per write, authenticated tag) before storing it in the local SQLite file (`rooms.db`). Passcodes are stored only as salted SHA-256 hashes.
- **GC**: A `setInterval` every 5 minutes deletes rows where `last_activity_at < Date.now() - 3600_000` and closes their sockets with code `4001`.
- **Trade-off**: Because the core game engine (`src/js/multiplayer_engine.js`) and client protocol are completely backend-agnostic, switching between Option A and Option C later only swaps the thin transport adapter under `server/`.

---

## 3. System Architecture & Data Model

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ GitHub Pages (https://redexing.github.io/shangdaren/)                    │
│ Static PWA — Zero build, zero npm runtime dependencies                   │
│                                                                          │
│  rooms.html + src/js/rooms.js         index.html + src/js/main.js        │
│   - Active rooms list (fetch)          - Offline: Game (local bots)      │
│   - Create / Join (4-digit passcode)   - Online (?room=ID):              │
│   - Nickname + Voice selector            OnlineGameClient (WebSocket)    │
└──────────────────────────┬───────────────────────────┬───────────────────┘
                           │ HTTPS (CORS)              │ WSS (native WS)
                           ▼                           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Cloudflare Worker (`server/`, excluded from GitHub Pages allowlist)      │
│                                                                          │
│  ┌────────────────────────────────┐  ┌────────────────────────────────┐  │
│  │ RoomDirectory (Singleton DO)   │  │ GameRoom (1 DO per roomId)     │  │
│  │ SQLite table: active_rooms     │◄─┤ SQLite tables:                 │  │
│  │  - room_id, label, status      │  │  - room_meta (passcode_hash,   │  │
│  │  - player_count, seats_summary │  │    last_activity_at, phase)    │  │
│  │  - created_at, last_activity   │  │  - seats (0..2: nickname,      │  │
│  │  - Alarm / lazy 1h sweep       │  │    voice, token_hash, stats)   │  │
│  └────────────────────────────────┘  │  - game_state (JSON snapshot)  │  │
│                                      │ Imports:                       │  │
│                                      │  src/js/multiplayer_engine.js  │  │
│                                      │  src/js/rules.js, deck.js, ... │  │
│                                      │ Alarm: 1h inactivity GC        │  │
│                                      └────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

### Room Identifiers & Security Rules

- **`roomId`**: 6-character uppercase code from an unambiguous alphabet (`ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, e.g. `K7M3P9`). Validated strictly before DO lookup so arbitrary input cannot spawn empty Durable Objects.
- **`passcode`**: Exactly 4 ASCII digits (`/^\d{4}$/`). Never stored in plaintext and never returned in any API response. Stored inside `GameRoom` SQLite as `salt` (16 random bytes) + `SHA-256(salt || ":" || passcode || ":" || pepper)`.
- **Brute-force protection**: Because a 4-digit passcode has only 10,000 combinations, `GameRoom` tracks failed join attempts in memory/SQLite and enforces a simple cooldown (e.g., max 5 wrong passcodes per IP or 15 per room within 60 seconds → HTTP `429 Too Many Requests`).
- **`seatToken`**: 32 random bytes (base64url) issued once on create/join, stored on the server only as `SHA-256(seatToken)` and persisted in the player's browser `localStorage` under `shangdaren_seat_<roomId>` (wrapped in `try/catch`).
- **CORS**: Worker allows `https://redexing.github.io` plus `http://localhost:8000` / `http://127.0.0.1:8000` for local development.
- **Nickname validation**: Trimmed, 1–20 Unicode code points, rendered strictly via `textContent` in the DOM (never interpolated into `innerHTML`).

### SQLite Schema

**`RoomDirectory` Durable Object:**
```sql
CREATE TABLE IF NOT EXISTS active_rooms (
  room_id          TEXT PRIMARY KEY,
  label            TEXT NOT NULL,
  status           TEXT NOT NULL, -- 'WAITING' | 'PLAYING' | 'GAME_OVER'
  player_count     INTEGER NOT NULL,
  seats_json       TEXT NOT NULL, -- [{ seatIndex, nickname, voice, connected }]
  created_at       INTEGER NOT NULL,
  last_activity_at INTEGER NOT NULL
);
```

**`GameRoom` Durable Object:**
```sql
CREATE TABLE IF NOT EXISTS room_meta (
  id               INTEGER PRIMARY KEY CHECK (id = 1),
  room_id          TEXT NOT NULL,
  label            TEXT NOT NULL,
  passcode_salt    TEXT NOT NULL,
  passcode_hash    TEXT NOT NULL,
  phase            TEXT NOT NULL, -- 'WAITING' | 'PLAYING' | 'GAME_OVER'
  created_at       INTEGER NOT NULL,
  last_activity_at INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS seats (
  seat_index       INTEGER PRIMARY KEY, -- 0, 1, 2
  nickname         TEXT NOT NULL,
  voice            TEXT NOT NULL,       -- 'xiaoxiao' | 'xiaoxuan' | 'yunyang'
  token_hash       TEXT NOT NULL,
  connected        INTEGER NOT NULL DEFAULT 0,
  disconnected_at  INTEGER,
  ready_next       INTEGER NOT NULL DEFAULT 0,
  wins             INTEGER NOT NULL DEFAULT 0,
  total_games      INTEGER NOT NULL DEFAULT 0,
  total_rewards    INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE IF NOT EXISTS game_state (
  id               INTEGER PRIMARY KEY CHECK (id = 1),
  snapshot_json    TEXT NOT NULL, -- serialized MultiplayerEngine state (optionally AES-GCM wrapped)
  version          INTEGER NOT NULL DEFAULT 0
);
```

---

## 4. HTTP & WebSocket Protocol

### REST Endpoints (Lobby)

| Method & Path | Request Body | Response | Notes |
|---|---|---|---|
| `GET /api/rooms` | — | `{ rooms: [{ roomId, label, status, playerCount, seats, createdAt, lastActivityAt }] }` | Lazily purges rows idle > 1 hour before returning. Never includes passcodes or tokens. |
| `POST /api/rooms` | `{ nickname, voice, passcode, label? }` | `201 { roomId, seatIndex: 0, seatToken }` | Validates 4-digit passcode, nickname, and voice (`xiaoxiao`/`xiaoxuan`/`yunyang`). Creates `GameRoom` DO, registers in `RoomDirectory`, schedules 1-hour alarm. |
| `POST /api/rooms/:roomId/join` | `{ nickname, voice, passcode }` | `200 { roomId, seatIndex, seatToken }` | Verifies passcode (rate-limited), assigns lowest open seat (`1` or `2`), updates `RoomDirectory`. Errors: `404` not found/expired, `403` wrong passcode, `409` room full, `429` rate limited. |

### WebSocket Messages (`GET /api/rooms/:roomId/ws`)

The client opens `wss://<worker-host>/api/rooms/<roomId>/ws` and immediately sends `HELLO` with its `seatToken` (avoiding placing `seatToken` in URL query logs). The server attaches `{ seatIndex }` to the hibernatable WebSocket via `ws.serializeAttachment({ seatIndex })`.

**Client → Server:**
- `{ type: 'HELLO', seatToken }` — authenticate socket, mark seat `connected = true`, receive immediate `STATE_SNAPSHOT`.
- `{ type: 'DRAW' }` — current seat draws the next card from the deck during `DRAWING`.
- `{ type: 'ACTION', actionId, discardCardId? }` — submit a decision from this seat's `pendingActions` (`HARMONY`, meld + optional discard card ID, or `PASS`).
- `{ type: 'READY_NEXT' }` — vote ready for the next hand when `phase === 'GAME_OVER'`.
- `{ type: 'LEAVE' }` — explicitly vacate seat (in `WAITING`, frees the seat and deletes the room if empty; mid-game, notifies table).
- `{ type: 'PING' }` — heartbeat keepalive (handled by `ctx.setWebSocketAutoResponse` so it does not wake the Durable Object or extend `lastActivityAt`).

**Server → Client:**
- `{ type: 'STATE_SNAPSHOT', state }` — full seat-sanitized state (see below), sent on connect/reconnect and after every state transition.
- `{ type: 'VOICE_CALL', playerIndex, lineId, persona }` — triggers `enqueueVoiceCall` using that seat's chosen `persona`.
- `{ type: 'ACTION_ANNOUNCE', playerIndex, actionType }` — triggers the `.speech-bubble` over `.player-${playerIndex}`.
- `{ type: 'PRESENCE', seatIndex, connected, disconnectedAt }` — lightweight connection indicator update without rebuilding cards.
- `{ type: 'GAME_OVER', result }` — `{ winnerSeat, winnerName, rewards, special, triggerSeat, triggerName }`.
- `{ type: 'ERROR', code, message }` — non-fatal validation feedback (e.g., stale `actionId` or illegal discard).

### Per-Seat State Sanitization

Every `STATE_SNAPSHOT` sent to `seatIndex = S` includes:
- `room`: `{ roomId, label, phase, localSeatIndex: S, lastActivityAt }`
- `players[0..2]`: for each seat `i`:
  - Public fields: `seatIndex`, `nickname`, `voice`, `connected`, `readyNext`, `wins`, `totalGames`, `totalRewards`, `handCount`, `exposed`, `discards`, `passedCards`
  - Private field `hand`: full serialized `Card` list **only when `i === S`** (or empty `[]` on Harmony reveal when cards moved into `exposed`); `null` for other seats
  - Private field `points`: computed `calculatePoints(Rules)` **only for `i === S`**
- `deckRemaining`: integer count only (never the remaining deck order!)
- `currentPlayerIndex`, `turnPhase`, `activeCard`, `activeCardSource`, `highlightedCards`
- `myPendingActions`: serialized list of legal actions **only for seat `S`**, each with `{ actionId, type, cardIds, meldIndex, mergeMeldIndex, needsDiscard }`
- `waitingOnSeats`: array of seat indices still expected to respond (so the UI can show `"Waiting for <Nickname>..."` without revealing *what* meld they hold!)

---

## 5. Authoritative Multiplayer Engine & Shangdaren Edge Cases

Rather than mutating `src/js/game.js` (which drives offline single-player and bot-watch mode and already has full test coverage), we add a dedicated headless module **`src/js/multiplayer_engine.js`** that shares `Card`, `Deck`, `Player`, `Rules`, and `voice_lines.js` and has zero DOM or Cloudflare dependencies.

### Key Differences from Single-Player `game.js`

1. **Multi-human interrupt resolution (`[RULE-INTERRUPT-PRIORITY]`).**
   When drawer `D` draws card `C`:
   - The engine runs the same `Rules.getActions` + `ensureHarmonyAction` + `applyPassPolicy` logic for all three seats.
   - **Auto-skip non-drawers with no legal interrupt.** Unlike single-player (where Seat 0 gets a `DECLINE` button on every bot draw to pace the bots), in 3-human play a non-drawer with no `HARMONY`, trip, or quad is immediately marked declined. Only seats with an actual decision see buttons.
   - **Simultaneous claim collection with strict priority.** Prompted seats see their buttons simultaneously and submit `{ actionId, discardCardId? }`. The engine resolves strictly in `[RULE-INTERRUPT-PRIORITY]` order:
     1. `HARMONY` in seat offset order `[1, 2, 0]` relative to drawer `D` (`(D+1)%3`, `(D+2)%3`, `D`).
     2. Non-drawer Trip/Quad interrupts (`SAO`, `PENG`, `XIA-CE`, `KAI-ZAO`, `DRAGON`, `SNAKE`, `HALF-DRAGON`, `HALF-SNAKE`, `TWO-DRAGONS-TUSSLING`) in seat offset order `[1, 2]`.
     3. Drawer `D`'s own meld (`CHI`, `KOU`, `SAO`, quads, etc.) or `PASS`.
   - If a lower-priority player submits first (e.g., drawer clicks `PASS` while an interrupter is deciding on `PENG` or `HARMONY`), the server stores the drawer's intent and broadcasts `waitingOnSeats` (`"Waiting for other players..."`) until all higher-priority seats resolve. As soon as the highest-priority seat claims `HARMONY` (or claims a meld once no higher-priority `HARMONY` remains possible), the engine executes immediately without waiting on lower-priority seats.

2. **Serializable action references (no object pointers over JSON).**
   In local `game.js`, upgrade actions carry `meldRef` and `mergeMeldRef` object references into `player.exposed`. `MultiplayerEngine` maps those to integer indices (`meldIndex`, `mergeMeldIndex`) and assigns a monotonic `turnSeq` + `actionId` per draw/pass step, rejecting duplicate or stale client messages idempotently.

3. **Manual Draw in online mode.**
   At the start of each turn (`turnPhase = 'DRAWING'`), the engine waits for `currentPlayerIndex` to send `DRAW` (clicking `#btn-draw` or the deck pile). This avoids burning cards while a player is briefly disconnected and lets players pace the table naturally.

4. **Passing & Voice Calls.**
   Passing follows the exact two-stage rule in `game.js` and `docs/plans/voice-announcements.md`:
   - Drawer `D` passes a fresh deck card → silent, card enters `D`'s `passedCards`, offered to `(D+1)%3`.
   - Downstream `(D+1)%3` sees their legal `HARMONY` / `CHI` / `KOU` / `PASS` options. If they decline (`PASS`), the server emits `ACTION_ANNOUNCE` (`PASS`) and `VOICE_CALL` (`bu-yao`, with `(D+1)%3`'s chosen voice), pauses briefly (`GAME_SPEEDS.PASS_ACTION_DELAY`), then begins `(D+1)%3`'s `DRAWING` phase.
   - `handleHarmony`, meld execution, naked quad reveal (`[RULE-NAKED-QUAD-REVEAL]`), third-KOU baozi (`[RULE-KOU-MAX-EXPOSED]`), passed-card reclamation (`[RULE-PASSED-RECLAMATION]`), and meld card sorting (`sortMeldCards`) all follow the exact invariants in `src/js/game.js`.

5. **Highlight timing without long blocking server sleeps.**
   After a meld or pass executes, the server can either emit a short `ANIMATING` snapshot (carrying `highlightedCards`) followed by a `setTimeout` / DO alarm for `GAME_SPEEDS.HUMAN_MELD_HIGHLIGHT` / `PASS_ACTION_DELAY` before transitioning to `DRAWING`, OR apply the next `DRAWING` state immediately while attaching `lastHighlightCardIds` for the client to highlight for `GAME_SPEEDS.HUMAN_MELD_HIGHLIGHT`. Using a brief client-side highlight timer on `lastHighlightCardIds` keeps the server 100% synchronous and hibernation-friendly (zero `setTimeout` timers keeping the Durable Object awake!).

6. **Full serialization (`toJSON()` / `fromJSON()`).**
   Every card, hand, exposed meld (including `quadTypes`), `discards`, `passedCards`, `declinedKouCards`, `brokenKouSuits`, `deck` remaining cards + PRNG `seed`, `activeCard`, `activeCardSource`, `currentPlayerIndex`, `turnPhase`, `turnSeq`, `pendingDecisions`, and `declinedPlayers` round-trip cleanly through JSON into SQLite after every move.

---

## 6. Reconnection, Presence & 1-Hour Garbage Collection

### Tolerating 30s+ Network Interruptions

- **Client auto-reconnect**: `OnlineGameClient` reconnects on WebSocket `close` (except terminal close codes `4001` Room Expired / `4003` Invalid Token / `4004` Room Not Found) using exponential backoff (`1s → 2s → 4s → 8s → 15s cap`), and also triggers an immediate reconnect attempt on browser `online` and `document.visibilitychange` (`visible`) events.
- **Heartbeat**: Client sends `PING` every 15s (answered via Cloudflare `setWebSocketAutoResponse` with `PONG` without waking the DO). If no `PONG` arrives within 30s, the client forces a socket recycle. On the server, `webSocketClose` / `webSocketError` sets `connected = false` and `disconnected_at = Date.now()` and broadcasts `PRESENCE`.
- **Zero forced eviction**: A disconnected seat stays reserved for the room's lifetime (up to the 1-hour inactivity GC). Other players see a subtle `Reconnecting...` (`重新连接中...`) badge next to that player's name. When the player returns — whether 5 seconds, 30 seconds, or 5 minutes later, or after reloading the page — `HELLO` with their saved `seatToken` immediately delivers a fresh `STATE_SNAPSHOT` and gameplay resumes from the exact point it paused.

### 1-Hour Inactivity Garbage Collection

- Constant: `ROOM_TTL_MS = 60 * 60 * 1000` (1 hour).
- **What refreshes `lastActivityAt`**: room creation, player join, seat reconnect (`HELLO`), `DRAW`, `ACTION`, `READY_NEXT`, and starting a new hand. Passive `PING`/`PONG` heartbeats do **not** refresh `lastActivityAt`, so forgotten open browser tabs still expire cleanly after 1 hour.
- **Expiration path**:
  1. `GameRoom` resets `ctx.storage.setAlarm(now + ROOM_TTL_MS)` on every activity update.
  2. When `alarm()` runs and `Date.now() - lastActivityAt >= ROOM_TTL_MS`:
     - Close every connected socket with code `4001` (`ROOM_EXPIRED`).
     - Call `RoomDirectory` DO to delete `roomId`.
     - Call `await ctx.storage.deleteAll()` so the room's SQLite database is completely reclaimed.
  3. As defense-in-depth, `RoomDirectory` filters out and deletes any entry older than `ROOM_TTL_MS` on `GET /api/rooms` and via its own hourly cleanup alarm whenever `active_rooms` is non-empty.

---

## 7. Frontend & UI Integration

### 7.1 Header Navigation (`Rooms` / `房间`)

Add a `Rooms` link to `.breadcrumb` across all pages so players can jump to the lobby from anywhere:
- `index.html`: `<a href="rooms.html" id="link-rooms">Rooms</a>` (translated in `setupHeader()` via `t('Rooms')`).
- `about.html`, `how-to.html`, `versions.html`, and `rooms.html`: add `<a href="rooms.html" lang="en">Rooms</a><a href="rooms.html" lang="zh">房间</a>` matching the existing static bilingual toggle pattern.

### 7.2 New Rooms Lobby Page (`rooms.html` + `src/js/rooms.js`)

Styled with the same glassmorphism palette (`src/css/style.css` design tokens) and bilingual toggle (`localStorage.getItem('language')`):

1. **Active Rooms List**
   - Polls/refreshes `GET /api/rooms` on load and via a `Refresh` (`刷新`) button.
   - Each room card shows: Room label + 6-char code, status pill (`Waiting 1/3` / `Waiting 2/3` / `Playing 3/3`), seated players' nicknames with their voice persona tag (`晓晓`/`晓萱`/`云扬`), relative last-activity time (e.g., `Active 2m ago`), and:
     - **`Rejoin` (`重连`)** button if `localStorage` has a `seatToken` for that `roomId` (works even when the room is `3/3 Playing`!).
     - **`Join` (`加入`)** button when `playerCount < 3`.
   - Clean empty state (`No active rooms. Create one below!`) and offline/unreachable state (`Online rooms unavailable offline — you can still play against bots.`).
2. **Create Room Form**
   - **Nickname** (pre-filled from `localStorage.getItem('shangdaren_nickname')`, 1–20 chars).
   - **Voice** (`晓晓` / `晓萱` / `云扬`, pre-filled from `soundVoice`, with a small preview button that plays a sample clip like `4e0a.mp3` via `voice.js`!).
   - **4-Digit Passcode** (`inputmode="numeric"`, `pattern="[0-9]{4}"`, `maxlength="4"`, with a `"Random"` generator button so creating a room takes one tap).
   - **Room Name (optional)** (defaults to `"<Nickname>'s Room"` / `"<昵称>的房间"`).
   - On submit → `POST /api/rooms` → save `{ roomId, seatIndex, seatToken, nickname, voice }` → navigate to `index.html?room=<roomId>`.
3. **Join Room Dialog / Inline Panel**
   - Triggered by clicking `Join` on a room card or opening a shared invite link (`rooms.html?join=K7M3P9`).
   - Shows which voices are already picked in that room and defaults the voice selector to the first unused persona.
   - Prompts for Nickname, Voice, and 4-digit Passcode → `POST /api/rooms/:roomId/join` → save `seatToken` → navigate to `index.html?room=<roomId>`.

### 7.3 Unified Game Board (`index.html` + `src/js/main.js` + `src/js/online_client.js`)

To avoid duplicating board rendering, card styling, or mobile carousel logic:

- **Mode selection on load**:
  - If `window.location.search` has `?room=<roomId>`:
    - If `localStorage` has a `seatToken` for `<roomId>`, instantiate `OnlineGameClient(roomId, seatToken)` as `activeGame`.
    - Otherwise, redirect to `rooms.html?join=<roomId>` so the player can enter their nickname, voice, and passcode.
  - Otherwise, instantiate local `new Game()` as `activeGame` (100% identical to today).
- **Adapter contract (`OnlineGameClient`)**:
  - Exposes the same events (`STATE_CHANGE`, `LOG`, `GAME_OVER`, `VOICE_CALL`, `'ACTION_ANNOUNCE'`) and properties (`players`, `deck`, `activeCard`, `currentPlayerIndex`, `turnPhase`, `pendingActions`, `highlightedCards`, `localSeatIndex`, `isOnline`, `roomMeta`) as `Game`.
  - Action methods (`handlePlayerDraw`, `handleHarmony`, `handlePass`, `confirmHumanMeld`) send WebSocket messages to the Worker instead of mutating local state.
- **Seat-perspective rotation**:
  - Replace hardcoded seat `0` checks in `main.js` with `const me = activeGame.localSeatIndex ?? 0`.
  - Compute display seat order `[me, (me + 1) % 3, (me + 2) % 3]` on desktop and `[upstream, me, downstream, upstream, me]` on the 5-slot mobile carousel so every human sees their own face-up hand in the primary position while counter-clockwise turn order matches single-player.
- **Online-specific UI elements**:
  - **Waiting Lobby Banner** (`phase === 'WAITING'`): shows room code, Copy Invite Link button, seated players (`1/3` or `2/3`), and Leave Room button.
  - **Connection Badge** on each player header (`●` green when connected, `Reconnecting...` / `重新连接中...` amber when offline) + top banner if the local socket is reconnecting.
  - **Non-blocking Game Over Modal** in online mode (replacing `alert()` so WebSocket heartbeats never stall) with winner, rewards, session stats, `Next Hand (Ready X/3)` (`下一局`), and `Leave Room` (`退出房间`).
  - Hide `New Game (Play)` / `Watch Bot Game` buttons while in an online room and show `Leave Room` (`退出房间`) instead.
- **Voice integration (`src/js/voice.js`)**:
  - Update `enqueueVoiceCall({ playerIndex, lineId, persona })` so if an explicit `persona` is supplied (online rooms), it plays that player's chosen persona whenever `currentSoundVoice() !== 'none'`; otherwise it falls back to `personaForSeat(currentSoundVoice(), playerIndex)` (offline single-player/bot-watch).
  - In online mode, the header `Sound on` (`声音`) dropdown remains the local mute control (`Off` / `关闭` silences your device without affecting other players).
- **XSS safety & `playerFingerprint()`**:
  - Refactor `main.js` player info header rendering (currently `info.innerHTML = ...`) to DOM nodes using `textContent` so arbitrary player nicknames cannot inject HTML.
  - Extend `playerFingerprint()` to include each player's `name`, `connected` flag, `readyNext`, and `roomPhase` so lobby joins, disconnects, and rematch readiness trigger clean re-renders.

### 7.4 PWA Service Worker & Publish Allowlist

- **`sw.js`**:
  - Update the `fetch` handler to bypass cache for non-GET requests and cross-origin URLs (`new URL(event.request.url).origin !== self.location.origin`), ensuring live `/api/rooms` requests never hit cache.
  - Add `./rooms.html`, `./src/js/rooms.js`, `./src/js/online_client.js`, `./src/js/multiplayer_config.js` to `ASSETS_TO_CACHE` and bump `CACHE_NAME`.
- **`docs/plans/auto-publish.md`**:
  - Add `rooms.html`, `src/js/rooms.js`, `src/js/online_client.js`, and `src/js/multiplayer_config.js` to the GitHub Pages allowlist.
  - Keep `server/` off the allowlist so backend Worker files stay on `main` and are not published to `release`.

---

## 8. File Layout & Implementation Phases

### Planned Files

```text
rooms.html                       # New bilingual Rooms lobby page
src/js/multiplayer_config.js     # Backend API/WS base URL (prod Worker URL + localhost override)
src/js/multiplayer_engine.js     # Pure headless 3-human authoritative engine (shared by server & tests)
src/js/online_client.js          # Native WebSocket + REST client adapter matching Game interface
src/js/rooms.js                  # Rooms lobby controller (list, create, join, rejoin, voice preview)
server/
├── wrangler.toml                # Cloudflare Worker + SQLite Durable Objects config
├── index.js                     # HTTP router, CORS, roomId validation, WS upgrade
├── room_directory.js            # Singleton RoomDirectory DO (SQLite active rooms + 1h sweep)
└── game_room.js                 # Per-room GameRoom DO (SQLite state, WS Hibernation, 1h Alarm GC)
test/
└── test_multiplayer_engine.js   # Headless Node unit tests for 3-human engine & sanitization
```

Modified existing files:
- `index.html`, `about.html`, `how-to.html`, `versions.html` (add `Rooms` header link)
- `src/js/main.js` (`OnlineGameClient` wiring, seat rotation, lobby/game-over overlays, `textContent` nickname rendering, `playerFingerprint` update)
- `src/js/voice.js` (optional `persona` override on `enqueueVoiceCall`)
- `src/js/translations.js` (bilingual strings for lobby, passcodes, presence, errors, rematch)
- `src/js/constants.js` (network heartbeat/reconnect timing constants under `NETWORK_DELAYS`)
- `src/css/style.css` (rooms lobby styles, waiting/game-over modal, presence badges)
- `sw.js` & `docs/plans/auto-publish.md` (cross-origin fetch bypass, cache list, publish allowlist)
- `test/test.js` (register `runMultiplayerEngineTests()`)

### Phased Rollout

1. **Phase 1 — Shared Authoritative Engine & Tests (`src/js/multiplayer_engine.js`, `test/test_multiplayer_engine.js`)**
   - Implement 3-human deal, manual draw, multi-human interrupt priority collection & resolution, passing, harmony/baozi scoring, per-seat state sanitization, and `toJSON()`/`fromJSON()`.
   - Verify with `npm test`: concurrent `HARMONY` vs `PENG` vs drawer `KOU` priority races, hidden-hand leak checks, serialization round-trip mid-turn, and rematch resets.
2. **Phase 2 — Cloudflare Worker Backend (`server/`)**
   - Implement `RoomDirectory` and `GameRoom` SQLite Durable Objects with WebSocket Hibernation, salted SHA-256 passcode verification + rate limiting, `seatToken` auth, and 1-hour Alarm GC.
   - Verify locally with `npx wrangler dev` using a Node script simulating 3 WebSocket clients, disconnect/reconnect after 30s+, and accelerated TTL expiration.
3. **Phase 3 — Frontend Lobby & Online Board (`rooms.html`, `rooms.js`, `online_client.js`, `main.js`, `voice.js`, `translations.js`, `sw.js`)**
   - Wire header `Rooms` link across all pages, lobby create/join/rejoin flows, seat-rotated board rendering, per-seat voice playback, connection badges, and rematch modal.
   - Verify offline single-player and bot-watch mode remain completely intact (`npm test` + browser test with backend offline).
4. **Phase 4 — Deployment & End-to-End Verification**
   - Deploy Worker to Cloudflare Workers Free plan (`wrangler deploy`), configure production URL in `src/js/multiplayer_config.js` (and CORS origin for `https://redexing.github.io`).
   - Run 3-browser-tab E2E walkthrough (desktop + mobile viewport): create room with 4-digit passcode, join with 2 more players choosing distinct nicknames & voices, play turns including interrupts and pass, simulate a 30s+ disconnect/refresh and rejoin, complete a hand + rematch, and verify 1-hour room GC.

---

## 9. Open Decisions Before Implementation

Proposed defaults are listed first; confirm or adjust before Phase 1 starts:

1. **Backend platform**: Confirm **Option A (Cloudflare Workers + SQLite Durable Objects Free Tier)** with PWA staying on `github.io`, or prefer **Option C (self-managed Node.js + encrypted local SQLite)**.
2. **App-level SQLite encryption**: Rely on Cloudflare's platform encryption at rest + hashed passcodes/tokens (recommended for simplicity since rooms hold no PII and expire in 1 hour), or also add the ~25-line `AES-256-GCM` wrapper with a `ROOM_MASTER_KEY` Worker secret?
3. **Voice uniqueness within a room**: Default joiners to an untaken voice and label taken voices as `"taken"` while still allowing duplicates (recommended), or strictly enforce 3 distinct voices per room?
4. **Seat reclaim without `seatToken`**: Keep reconnection strictly bound to the browser's `seatToken` (simplest, prevents seat hijacking), or allow reclaiming a seat that has been disconnected > 60s by supplying the same nickname + valid 4-digit passcode?
5. **Mid-game explicit Leave**: If a player clicks `Leave Room` mid-hand, end the room cleanly for all 3 players (recommended for simplicity), or keep the room alive waiting for them to return?
