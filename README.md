# NOVA PARTY

A futuristic multiplayer party arcade for the browser. Start a party, share a 4‑letter code
(or invite link), and play eight games together in real time — no accounts, no downloads.

![Landing page](shots/landing.png)

## What is inside

| Game | Type | Players | What you do |
| --- | --- | --- | --- |
| **Neon Rush** | Racing | 1–6 | Top‑down hover‑car race on a neon circuit. 2 laps. Bots fill empty seats. |
| **Zero‑G Arena** | 3D first‑person shooter | 1–8 | Pointer‑lock laser tag in a floating arena. First to 15 kills. Bots fill to 4 combatants. |
| **Hyper Snap** | Card game | 2–8 | Cards flip onto a pile. When the new card matches the last one in rank or colour, be first to hit SNAP and take the pot. |
| **Neon Hold'em** | Poker | 2–6 | Texas Hold'em with 1,000 chips, 50/100 blinds and up to 8 hands. Check, bet, raise or go all-in. Most chips wins. |
| **Neon UNO** | Card game | 2–8 | Match colour or symbol, use Skip, Reverse, Draw Two and Wild cards, and shout UNO before your last card. |
| **Imposter Protocol** | Social deduction | 3–10 | Everyone gets a secret word except the imposter. Give one clue each, then vote out the fake. |
| **Brain Blast** | Quiz show | 1–10 | Six multiple‑choice questions, 15 seconds each. Faster correct answers score more (up to 1,000). |
| **Sketch Storm** | Draw & guess | 2–10 | One player draws on the canvas, everyone else types guesses. Correct guesses reveal the word and score. |

Party points (5 / 3 / 2 / 1 …) carry across rounds on the party leaderboard.

## Run it

Requirements: Node.js 18+ (tested on Node 24).

```bash
npm install
npm run build      # builds the React client into dist/
npm start          # serves the game + client on http://localhost:3000
```

For development with hot reload:

```bash
npm run dev        # game server on :3000, Vite dev client on :5173 (proxies /socket.io)
```

Open the URL, press **START A PARTY**, share the code, and hit **LAUNCH** when the crew is in.
Friends join from the same page with the 4‑letter code or the invite link (`/?join=CODE`).

## Put it online (so friends on other computers can play)

NOVA PARTY is one Node process with live connections, so it needs a host that runs Node servers
(not a static host such as Netlify, Vercel or Cloudflare Pages). The easiest free way is **Render**,
which reads the included `render.yaml`.

1. **Put the code on GitHub.** Create an empty repository on GitHub, then push this folder:
   ```bash
   git remote add origin https://github.com/YOUR-NAME/nova-party.git
   git push -u origin HEAD:main
   ```
2. **Create the service on Render.** Sign in at [dashboard.render.com](https://dashboard.render.com),
   click **New → Blueprint**, and pick the repository. Render reads `render.yaml` and fills in:
   runtime Node, build `npm ci --include=dev && npm run build`, start `npm start`,
   health check `/api/health`, plan Free. Click **Apply**.
3. **Share the URL.** After the first deploy turns green you get an address like
   `https://nova-party-xxxx.onrender.com`. Open it, start a party, and send the link to your friends.
   Friends open the link on their own computers, enter the code, and play.

No code changes are needed: `server/index.js` already listens on `0.0.0.0` and uses `PORT`.

Good to know on the free plan:

- The service sleeps after 15 minutes without traffic. The first visit after that takes about a minute to wake it.
  Open the link yourself a minute before the party starts.
- Parties live in server memory. A redeploy or a sleep clears open parties; the page then shows the landing
  screen and you start a new party.
- 750 free instance hours per month. A paid instance (a few dollars a month) never sleeps.

Other hosts that work: Railway (`railway up` from this folder after `railway login`), Fly.io (needs a Dockerfile),
or any server with Node (`npm ci --include=dev && npm run build`, then `PORT=3000 npm start` behind a reverse proxy
that supports WebSockets).

## How a party works

1. **Player setup** → pick a name, avatar and signal colour. Your identity is saved in the browser.
2. **Lobby** → the host picks a game; everyone sees the briefing, the crew list, party points and a live chat.
3. **Game** → server‑authoritative state is sent to every player. Some games use a per‑player view so secrets stay secret (imposter word, quiz answers, sketch word, poker hole cards, UNO hands).
4. **Results** → shared podium, party leaderboard and host controls: **Play again** or **Change game**.
5. If you refresh or lose connection, the page rejoins your seat automatically. A disconnected host is replaced after 8 seconds.

## Controls

- **Neon Rush** — `↑/W` accelerate, `↓/S` brake, `←→/A D` steer, `SPACE` nitro. On touch screens, on‑screen buttons appear. Drive over cyan pads for nitro, avoid orange cones.
- **Zero‑G Arena** — click the arena to lock the mouse, `WASD` move, `SPACE` jump, click fire, `ESC` release. Needs keyboard + mouse (touch‑only devices see a notice).
- **Hyper Snap** — `SPACE`, `Enter` or the big SNAP button. A wrong snap costs 2 points and locks you out for ~1.5 s.
- **Neon Hold'em** — on your turn use **Fold**, **Check / Call**, **Raise** (slider or presets) or **All-in**. 25 seconds per decision; idle turns check if possible, otherwise fold.
- **Neon UNO** — tap a playable card, use **Draw** when nothing fits, then **Play** or **Pass** if you draw a card you can play. Tap the **UNO!** button before playing your second‑to‑last card. Wilds open a colour picker.
- **Brain Blast** — click an answer or press `1–4` / `A–D`.
- **Imposter Protocol / Sketch Storm** — keyboard or touch; everything is on screen.

## Tech

- **Client:** React 18 + Vite. Canvas 2D for the race, Three.js for the arena, SVG/CSS for everything else. Fonts bundled through `@fontsource` (Orbitron + Space Grotesk), so the site works offline of CDNs.
- **Server:** Node.js + Express + Socket.IO. Rooms live in memory; the server runs all game logic in a 30 Hz tick loop and broadcasts 30 Hz snapshots for action games.
- **Protocol:** `party:create`, `party:join`, `lobby:select`, `game:start`, `game:action`, `party:rematch`, `party:lobby`, `chat:send`; the server sends `room:sync` (per‑player serialized room + game view) and `notice` toasts.

### Project layout

```
index.html
src/                  React client
  App.jsx             connection, session, routing (landing → lobby → stage)
  screens/            Landing, Lobby, GameStage, Results
  components/         Logo, Background, Toasts
  games/              One component + one CSS file per game, registry.js
  styles.css …        design system + page styles
server/
  index.js            Express + Socket.IO rooms, host logic, timers, results, party points
  games/              One server module per game (8) + index.js
shared/
  games.js            catalog metadata shared by client and server
  racing.js           track geometry shared by racing server and renderer
docs/
  GAME_MODULE_CONTRACT.md   how to add a game
scripts/
  e2e-bots.mjs        dev helper: fake players for automated multiplayer testing
```

### Add a game

Read [`docs/GAME_MODULE_CONTRACT.md`](docs/GAME_MODULE_CONTRACT.md). In short: add `server/games/<id>.js`
(`create`, `onAction`, `onTick`, `onLeave`, `view`) and `src/games/<Name>Game.jsx` with
`XGame.gameId = '<id>'` (auto‑discovered by the registry), add the metadata to `shared/games.js`,
then register the server module in `server/games/index.js`.

## Notes and limits

- Rooms are in memory: restarting the server clears all parties. That is fine for a single‑node party server; add Redis or similar for multi‑instance hosting.
- Zero‑G Arena is desktop‑first (keyboard + mouse required for mouse lock). Other games work on phones; Neon Rush has touch controls.
- No accounts, no database, no external services. Chat messages live only as long as the room.
- If a player drops mid‑game their seat stays open for a reconnect; timers and auto‑plays keep turn‑based games moving.

## Screenshots

| Lobby | Neon Rush | Hyper Snap |
| --- | --- | --- |
| ![Lobby](shots/lobby.png) | ![Neon Rush](shots/racing.png) | ![Hyper Snap](shots/snap.png) |

| Neon Hold'em | Neon UNO | Imposter Protocol |
| --- | --- | --- |
| ![Neon Hold'em](shots/poker.png) | ![Neon UNO](shots/uno.png) | ![Imposter Protocol](shots/imposter-verdict.png) |

| Brain Blast | Sketch Storm | Zero‑G Arena |
| --- | --- | --- |
| ![Brain Blast](shots/trivia-reveal.png) | ![Sketch Storm](shots/sketch-draw.png) | ![Zero-G Arena](shots/arena2.png) |

| Results |
| --- |
| ![Results](shots/results-sketch.png) |
