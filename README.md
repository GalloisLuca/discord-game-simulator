# Discord Game Simulator

Simulate a game running on your PC so Discord shows "Playing \<Game\>" — without owning (or even installing) the game.

A common use is letting **Discord's play-quests** tick up without actually playing. That use is entirely at **your own risk** (see [Disclaimer](#-disclaimer--responsible-use)) — the author is not responsible for how you use this tool.

Discord's desktop activity works by watching your **Windows process list** and matching it against its public [`/applications/detectable`](https://discord.com/api/applications/detectable) database. This tool exploits that: it writes a tiny dummy executable with the exact name (and folder layout) Discord expects for a given game, keeps it alive, and Discord does the rest — showing **"Playing \<Game\>"** and accruing real `PLAY_ON_DESKTOP` quest time.

Single file. No dependencies. No build step.

| | |
|---|---|
| **Requirements** | Windows · Discord desktop client |
| **Node.js** | Not needed if you use the prebuilt `.exe` (optional if you run from source) |
| **Dependencies** | None — one self-contained `discord-game-simulator.js` |

<p align="center">
  <img src="preview/main.png" alt="Main UI" width="820"><br>
  <em>Live game list, duration + random range, and the queue.</em>
</p>

---

## Quick start

**Option A — prebuilt executable (recommended)**

1. Grab `dist/DiscordGameSimulator.exe`.
2. Double-click it. A console window appears and your browser opens the UI at `http://127.0.0.1:8787`.
3. That console window is the "keep it alive" handle — **closing it stops the simulator.**

> **SmartScreen** will likely flag the exe (it's unsigned). Click **More info → Run anyway**.

**Option B — from source**

```bash
node discord-game-simulator.js
```

Then open `http://127.0.0.1:8787`.

---

## Features

- **Live game list** — pulled from Discord's own `/applications/detectable` endpoint (10,000+ titles). It's the same list Discord's client uses, so it's always in sync. New games appear automatically on each launch; a small offline fallback keeps the UI usable without a connection.
- **Steam-detected games** — some titles (~8,900, e.g. AION 2) register **no process name** with Discord; Discord detects them through the local Steam client instead. The app shows them with a **Steam** badge and, when Steam is installed, simulates them — handling both cases (see [How it works](#how-it-works)): if the game is **installed**, a dummy process runs from its real install folder; if it is **not**, a temporary `appmanifest_<appid>.acf` is written into `steamapps/` and the dummy runs from `steamapps/common/<game>/`. Nothing is downloaded or installed — no game needs to be owned. Some titles (EA SPORTS FC 27) additionally need a Steam + Discord restart — there's a button for that. Everything the app writes is removed when the session ends.
- **One-click simulate** — pick a game, set a duration, hit **Simulate**.
- **Random duration range** — tick **Random** and set a *from / to* range (in minutes). Each run picks a random duration within it, so no two sessions are identical.
- **Queue** — line up several games with the **+ Queue** buttons, then **Start queue**. They run one after another with a **random 1–3 minute gap** between each launch (the first game starts immediately). The whole thing is built to look like a human playing several games in a row.
- **Custom process** — simulate any exe name / folder, even for titles not in the detectable list.
- **Live verification** — each sim shows **✓ running** (confirmed present in your process list) or **⚠ exited early (code N)** (it died — usually antivirus).
- **Stale-server guard** — if the page is newer than the running server (a common source of confusing "not found" errors), a red banner tells you to restart the instance.

<p align="center">
  <img src="preview/queue-ui.png" alt="Queue UI" width="820"><br>
  <em>The queue with a random gap counting down between games.</em>
</p>

---

## How it works

1. `GET https://discord.com/api/applications/detectable` → every game Discord can auto-detect, with its real executable name and folder path.
2. The app writes an embedded ~15 KB GUI `.exe` (a visible window titled with the game name + an idle message loop) to
   `~/.discord-game-sim/games/<id>/<folder>/<exe>` — mirroring the game's real folder layout — and spawns it.
3. Discord sees a matching **process** *and* a **visible window**, registers the game, and its own client fires the quest heartbeats.

**Steam-detected games** (no process name registered) have two paths, chosen automatically by checking the `appmanifest_<appid>.acf` files across all your Steam libraries:

- **Game is installed** (real manifest with `StateFlags` bit 4): Discord cross-checks the registered install path, so a fake manifest in another library is ignored. The app writes a dummy named `<exe>_sim.exe` **next to the real binary** (never overwriting it) and runs it from there.
- **Game is not installed anywhere**: the app writes a fake manifest into the main library (the minimal `StateFlags 4` format that the community verified on r/DiscordQuests) and runs a dummy named exactly like the real exe from `steamapps/common/<game>/` in that same library.

Game metadata (install dir, exe path) comes from Steam's public APIs — no key or credentials required. Two things are *not* taken from the launch entry, because they are not what Discord matches: for games whose Steam launch entry is a protocol (EA App titles like **EA SPORTS FC 27**, whose launch is `steam2ea://…` rather than an `.exe`), the real exe name isn't in any public API — the app uses a small table of verified names (e.g. `fc27.exe`) and falls back to a sensible guess otherwise. And when the launch entry points at a **launcher** instead of the game itself, the verified binary wins: **Marathon** launches through `MarathonLauncher.exe`, but the process Discord has to see is `Marathon\Marathon.exe` — a dummy named after the launcher runs fine and is never detected.

**Naming a game yourself, without rebuilding.** The verified names ship inside the script (and therefore inside the `.exe`), which would make every new game a rebuild. They can also be supplied at runtime through `~/.discord-game-sim/exe-overrides.json` — next to the fake games, never inside the app folder, so replacing the `.exe` cannot erase it:

```json
{
  "3065800": "Marathon.exe",
  "4080220": "fc27.exe"
}
```

Keys are Steam appids (anything else is ignored), values are the exe name Discord looks for. The file is read **once at startup** and wins over the built-in table; restart the app after editing it. A missing file is created with a `_readme` reminder, and a malformed one is logged and ignored — the built-in names still apply. The console prints how many names it loaded, and the page shows the file in the green Steam box.

**Some games need a restart.** Community reports (and a real-machine test of FC 27) show that some titles only start accruing quest time **after Steam and Discord are fully restarted** with the fake manifest in place. The app has a **"↻ Restart Steam & Discord"** button in the green Steam box for exactly that: if the quest doesn't move within ~30 seconds, click it — it kills and relaunches both apps (you'll drop out of any voice channel), and the dummy process keeps running throughout.

All of this is verified on a real machine: in every passing case the quest ring progresses, and everything the app writes (dummy, fake manifest, created folders) is removed when the session ends.

Because a real process with the right name and a real window exist, Discord's own client does the reporting — nothing is forged at the API layer.

### Anti-detection measures

The goal is to make a session look like a human playing several games in a row, not a bot firing identical runs back-to-back. Two mechanisms do that:

- **Random gap between queued games** — when running a queue, each launch is preceded by a **random 1–3 minute wait** (drawn independently each time). The **first game starts immediately** — no artificial delay before it. So a queue of 3 games produces a timeline like:
  `Game A (23m) → 2m07s pause → Game B (17m) → 1m33s pause → Game C (28m)`
- **Random duration per game** — tick **Random** and set a *from / to* range (in minutes); **every game picks its own duration** within that range at queue start. Combined with the random gaps, no two runs in a session share the same shape, so there's no repeating pattern to fingerprint.

What is *not* randomized (kept deterministic on purpose): the gap range itself (1–3 min, fixed in code), the order of games (exactly the order of your queue), and the absence of a trailing pause at the end of the session.

### Why the window stays visible

Discord's Windows detection registers a game from a **visible top-level window** whose owning process matches the detectable list. A fully hidden process never registers. The fake window is therefore kept on your desktop by design — **minimize it** and leave it be. Only tick **Hide window** if you don't care about detection.

---

## Usage

1. **Accept the quest** in Discord (Quest Bar / Discover → Quests). This is on you — the tool can't and shouldn't.
2. Pick a game, set a duration (or a random range), hit **Simulate** (or build a queue and **Start queue**).
3. Leave the fake process alive for the required time (e.g. 15 min for a 15-min quest).
4. **Claim the reward** when the quest flips to complete.

---

## Troubleshooting

**"⚠ exited early" under a game**
The dummy exe was killed after launching — almost always **Windows Defender / antivirus quarantining the unsigned exe**. Add the folder to your exclusions:
Windows Security → Virus & threat protection → Manage settings → **Exclusions** → Add a folder → the `~/.discord-game-sim` folder. Then re-run.

**Discord shows "Playing" but the quest doesn't progress**
- Make sure **Activity Privacy** → *Share detected activities with others* is **on** for the logged-in account.
- Wait ~10–15 seconds after launching before checking — Discord polls the process list on an interval.

**A Steam game is never detected — no "Playing" at all, quest frozen**
The dummy is named after Steam's *launch* entry, which for some games is a launcher
rather than the game itself (Marathon launches `MarathonLauncher.exe`, but the
process Discord looks for is `Marathon.exe`). Discord matches the game binary, so a
launcher-named dummy is invisible to it. The console prints the exact path the app
wrote, so one look tells you which name was used — then give it the right one in
`~/.discord-game-sim/exe-overrides.json` (see *Naming a game yourself*) and restart
the app; no rebuild needed.

**A Steam game (badge "Steam") is greyed out**
The app couldn't find Steam. Install it (or start it once so the registry entry exists) and refresh the page. The green **Steam detected** box at the top of the page shows where Steam was found — a Steam game only needs Steam to be installed, not the game itself.

**A "not found" error on an action (e.g. queue Stop)**
You're likely talking to a **stale server** — an instance started before the code on disk. A running Node server only loads its routes at startup. Stop the running instance (Ctrl+C in its console, or end it in Task Manager) and start it again. The red **Stale server detected** banner appears automatically in this case.

**Double-clicking the `.exe` shows a window that does nothing**
The port is already in use because a previous instance is still running. The app now opens the existing instance in your browser and closes the second window — but if you still see a stuck console, end the old `DiscordGameSimulator.exe` in Task Manager first.

**Orphan process left in Task Manager**
Stopping a sim (or the queue) force-kills the process tree via `taskkill /F /T`. If you ever see a leftover, the dummy exe also exits itself when its window is closed.

---

## Quest compatibility

- **Playtime-based quests** ✅ — the core use case: the fake session accrues real playtime toward `PLAY_ON_DESKTOP`-type quests (e.g. "play for 15 minutes"). Works for both process-detected games **and** Steam-detected games (see above).
- **Stream quests** ❌ — require a real Go Live with a second person in the voice channel.
- **Achievement / in-game-action quests** ❌ — those need the game's own completion data, out of scope.

---

## Project structure

```
discord-game-simulator/
├── discord-game-simulator.js   # the entire app (server + inlined UI + inlined dummy exe)
├── dist/
│   └── DiscordGameSimulator.exe  # standalone Windows build (Node runtime embedded)
└── preview/
    ├── main.png
    └── queue-ui.png
```

The HTML UI and the dummy `.exe` are inlined into `discord-game-simulator.js` as string constants, so the app is genuinely a single file. The `.exe` is built from that same file with `pkg` (Node SEA), embedding the Node runtime so the target machine needs nothing installed.

---

## Rebuilding the `.exe`

`dist/DiscordGameSimulator.exe` is not maintained by hand: it is `discord-game-simulator.js`
packed by [`@yao-pkg/pkg`](https://github.com/yao-pkg/pkg) with the Node runtime embedded.
**A change to the script does not reach the prebuilt exe** — rebuild it, or run from source.

```bash
npm i -g @yao-pkg/pkg                                    # once
cd discord-game-simulator
pkg discord-game-simulator.js --targets node22-win-x64 --no-bytecode --public \
    --output dist/DiscordGameSimulator.exe
```

- **`--no-bytecode --public` are not optional** — without them the exe is built and looks fine,
  then dies the moment it is launched. See *Why those two flags* below.
- The build host can be any OS — this cross-compiles `win-x64`. The first run downloads the
  base Node binary for that target, so it needs network access.
- Keep `node22` in `--targets`: the committed build embeds Node `v22.x`.
- No `package.json` and no assets to list: the UI and the dummy `.exe` are inlined in the
  script, so that one command produces the whole app (~58 MB).

### Why those two flags

pkg compiles a V8 bytecode cache with the V8 of the Node that **runs pkg**, and embeds that cache
in a binary carrying the prebuilt Node runtime it downloaded — two different V8 builds. A
patch-level gap is enough to break it; building on Node `22.23.3` for the `22.23.5` prebuilt
produces an exe that crashes before it ever listens:

```
Error: [pkg] V8 rejected the bytecode cache for C:\snapshot\discord-game-simulator\discord-game-simulator.js
```

Exit code 1, nothing on the port, no window to read — from the user's side that is just
*"I double-clicked and nothing happens"*. `--no-bytecode` ships the script as plain JS instead,
which removes the build-host/runtime coupling for good. The only costs: 245 KB of JS parsed at
startup instead of precompiled bytecode, and a source readable in the binary — harmless here,
since the file holds no secret. (Size is not a cost: the plain-source build measured 57,888,415
bytes against 57,942,809 for the bytecode one.)

`--public` is what makes that possible: pkg only keeps a file's source in the archive when it is
marked public, so with bytecode off and a private toplevel file it refuses to build at all
(`--no-bytecode and no source breaks final executable`).

### Before building — bump **both** version constants

`VERSION` (served by `/api/health`) and `UI_VERSION` (baked into `UI_HTML`) must hold the
**same** value: one process serves both, and the page flags *"Stale server detected"* whenever
they differ. Bumping only the server one makes every fresh page cry wolf.

```bash
grep -oE "const (UI_)?VERSION = '[^']+'" discord-game-simulator.js   # two lines, same value
```

### After building — check the payload, then smoke-test on Windows

With `--no-bytecode` the script sits in the PE as plain text, so any literal unique to your
change is greppable — and its absence from an older build is what proves the payload moved:

```bash
python3 -c "print(open('dist/DiscordGameSimulator.exe','rb').read().count(b'2026-12-10-1'))"
```

Compare what the server answers with what the page carries, from source:

```bash
node discord-game-simulator.js &                              # binds 127.0.0.1:8787
curl -s localhost:8787/api/health                             # "version":"…"
curl -s localhost:8787/ | grep -o "UI_VERSION = '[^']*'"      # same value
```

**That is not enough: a build can pass both checks above and still die on Windows** (that is
exactly how the bytecode bug shipped). The exe must be run — on Windows, detached, with its
output captured, because a failed start shows nothing:

```cmd
powershell -NoProfile -Command "Start-Process -FilePath '<repo>\dist\DiscordGameSimulator.exe' -WorkingDirectory '<repo>\dist' -RedirectStandardOutput out.log -RedirectStandardError err.log -WindowStyle Hidden"
timeout /t 6
netstat -ano | findstr :8787                                   :: LISTENING, with that PID
type out.log & type err.log                                    :: running at http://… / empty
taskkill /IM DiscordGameSimulator.exe                          :: when done testing
```

A healthy start prints `Discord Game Simulator running at http://…` and the port listens; a dead
build leaves `err.log` holding the crash and the port free. The exe is unsigned — SmartScreen
warns on first run (**More info → Run anyway**).

---

## Environment

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8787` | Port for the local UI server |
| `HOST` | `127.0.0.1` | Bind address (localhost only) |

The server binds to `127.0.0.1` by default and only serves on your own machine.

---

## ⚠️ Disclaimer & responsible use

This tool automates the **completion of Discord's play-quests** by faking game activity. It does **not** touch your account's API layer, and Discord's own client performs the heartbeats — which is why it's the least invasive approach available.

That said, quest automation is a gray area:

- It is **against Discord's Terms of Service** in spirit (automating / falsifying activity). Use it on your own account, at your own risk.
- Discord has been **tightening enforcement** on quest automation. The risk is low but not zero — prefer small, realistic durations over farming dozens of quests at once.
- This project is for **educational purposes** (how Discord's game detection works) and personal use.

### No liability

The author provides this software **as-is, without any warranty of any kind**, express or implied. **You are solely responsible** for how you use it. The author is **not liable, in any way**, for the consequences of its use, including but not limited to:

- Account **suspension or termination** by Discord
- Loss of rewards, badges, or any account data
- Any damage to your system, or to any third party

By using this tool, you accept all associated risks.

---

## License

MIT — do whatever you want with it, no warranty of any kind.
