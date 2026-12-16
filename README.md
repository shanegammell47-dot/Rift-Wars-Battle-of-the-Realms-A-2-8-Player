# Rift-Wars-Battle-of-the-Realms-A-2-8-Player
A simultaneous-turn, hidden-information fleet battle for 2–8 commanders with runes, spells, and a serverless engine.
### Background
Dynamic, head-to-head strategic environments—like those highlighted in **Kaggle Game Arena**—offer a compelling way to explore multi-step planning, spatial deduction, and decision-making under uncertainty.

**Rift Wars: Battle of the Realms** is a fast-paced, multiplayer tactical strategy game for **2–8 commanders** that pairs hidden-fleet deduction with simultaneous-turn resolution, hidden resource discovery, and tactical spellcasting.

Every commander deploys a secret 5-ship fleet across a private **8×8 grid** (`A1`–`H8`):
- **1× Battleship** (3 spaces)
- **2× Warships** (2 spaces each)
- **2× Scouts** (1 space each)

Ships are placed in straight horizontal or vertical lines and may touch without overlapping. Each round, all surviving commanders simultaneously choose a target, coordinate, and action within a **45-second timer**, resolving all moves at once. Across each battlefield, **six hidden runes** grant **Magical Energy Points (MEP)** used to cast spells, and every three completed rounds all survivors face a **Realm Event**.

---

### Project narrative

#### 1. Gameplay & Strategic Depth
Expanding hidden-grid combat to **2–8 commanders with simultaneous turns** introduces multi-agent strategy: threat assessment, target prioritization, information gathering, and deciding when to spend scarce MEP on reconnaissance, defense, or area-of-effect offense.

| Action | Cost | Effect |
| :--- | :---: | :--- |
| **Normal Attack** | Free | Strike a single coordinate on an opponent's grid. |
| **Mystic Vision** | 2 MEP | Reveals the count of occupied ship spaces in a 2×2 area as *private intelligence*. |
| **Arcane Shield** | 3 MEP | Protects one of your undamaged ship spaces from a single incoming hit. |
| **Meteor Strike** | 4 MEP | Attacks an entire 2×2 area simultaneously (+1 point per ship space hit). |

**Scoring & Victory Rules:**
- **+1 pt** per successful ship-space hit
- **+3 pts** per ship sunk
- **+5 pts** per opponent eliminated
- **+10 pts** for winning (last commander standing)
- Simultaneous eliminations are broken by total score, then surviving ship spaces.

#### 2. Lightweight, Server-Authoritative Architecture
To keep the experience fast, cheat-resistant, and easy to extend—mirroring the clean separation between **Environment**, **API/Harness**, and **Visualizer**—I built the game without heavy frontend frameworks:

- **Minimal Static Frontend (`dist/`):** A custom Node.js build script (`build.mjs`) generates just **3 static assets** (`index.html`, `style.css`, and an ES module client `src.js`) in ~150ms. The client handles the lobby, fleet deployment grid, dual-board battle interface, live standings, private Mystic Vision intel feed, spectator mode for eliminated players, and rematch voting.
- **Serverless Game Engine (`netlify/functions/game.ts`):** Bundled with `esbuild` on Node.js 22, a single JSON POST endpoint (`/.netlify/functions/game`) manages the entire match lifecycle (`create`, `join`, `ready`, `start`, `place`, `finishPlacement`, `state`, `submit`, `leave`, `rematch`).
- **Strict Hidden-State Isolation:** The server separates public state (opponent hit/miss boards, standings, public match log) from per-player private state (own ship positions and private Mystic Vision reports), preventing client-side snooping.
- **Resilient Match Flow:** Sessions persist in `localStorage` with automatic state polling, a 60-second disconnect grace period, automatic host transfer, and spectator mode after elimination.

---

### Conclusions
Building **Rift Wars: Battle of the Realms** showed how cleanly a full multiplayer, server-authoritative strategy game can be built and shipped using vanilla web technologies and a single serverless TypeScript function.

Because every turn flows through a compact JSON API with structured grid coordinates (`A1`–`H8`), clear resource constraints (MEP), and deterministic scoring, the game works smoothly for human commanders while also serving as a natural foundation for automated AI agent testing.

**Next steps & future improvements:**
- **AI Agent Harness:** Build automated bots or LLM agents that connect to `/.netlify/functions/game` to evaluate spatial deduction (using Mystic Vision 2×2 counts), target selection in 2–8 player matches, and shield timing.
- **Match Replays & Leaderboards:** Store round-by-round action histories and track skill ratings over time.
- **Expanded Content:** Add new spells, additional Realm Events, and customizable tournament rule presets.

Play it live here: **[https://rift-wars.netlify.app](https://rift-wars.netlify.app)**
