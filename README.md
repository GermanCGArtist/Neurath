# Neurath (ARCHIVED)

> **Archived:** Neurath has been merged into **[Liskov (`liskov-extras`)](https://github.com/GermanCGArtist/Liskov)**.
> All transit network planning, JourneyMap integration, and Spectate features (including `/spectate` and `/return` commands for non-OP players without the client mod) now live under `dev.liskov.extras.neurath.*` inside `liskov-extras`.
> This repository is kept read-only for historical reference.

---

Octilinear & geographic transit network planner, smooth JourneyMap vector overlay, and Spectate mode for **Minecraft 26.3** (Fabric, Java 25), built on [Liskov](https://github.com/GermanCGArtist/Liskov).

## Features

- **Transit Diagram Window (`N`):** 3-pane Liskov ImGui workspace with folder-organized Lines & ordered Stops outliner, interactive Octilinear (45°/90°) and Geographic canvas, A* Route Finder, Network Statistics dashboard, and Station Inspector.
- **JourneyMap Integration (`J`):**
  - Pixel-locked, anti-aliased vector transit lines rendered directly over JourneyMap's fullscreen map (including live drag offset and exact `blockSize` scaling, dotted planned extensions, dashed ferry/air modes, and configurable line thickness).
  - Compact top-left tool strip (`SELECT`, `+ STN`, `LINK`, `SPEC`, `LAYERS`, `DIAGRAM`) and right-click map context menu.
  - Non-degenerate minimap line ribbons and crisp `U`/mode station sign pictograms.
- **Spectate Mode (`V`):** Freely inspect stations or map areas with a saved return anchor, previous gamemode restoration, and a compact top-center HUD pill.
- **Easy Diagram Sharing & Import (`SHARE`):** Copy compact `NEURATH1:...` clipboard share codes, send diagrams directly to online players with Neurath installed (`neurath:share`), export/import `.ntransit` files (with Liskov `F8` Explorer actions), and auto-sync shared team maps over `liskov:sync`.
- **Liskov Drives, VCS & Server Sync:** Stores `.ntransit` networks per world/server in Liskov Drives with automatic VCS snapshots and live `liskov:sync` reloads.

## Requirements

- **Minecraft:** `26.3`
- **Fabric Loader:** `>=0.20.1` and **Fabric API**
- **Java:** `25+`
- **[Liskov](https://github.com/GermanCGArtist/Liskov):** `0.2.4+mc26.3`
- **Recommended:** JourneyMap `26.x` (for fullscreen/minimap overlay integration)

## Controls & Shortcuts

| Key | Scope | Action |
|---|---|---|
| `N` | Global | Toggle Transit Diagram window |
| `V` | Global | Toggle Spectate mode / return to saved anchor |
| `Ctrl+P` | Global | Open unified Liskov Command Palette (`Neurath` commands included) |
| `F8` | Global | Open Liskov File Explorer |
| `Ctrl+F` | Diagram | Focus station search box |
| `F` or `0` | Diagram | Fit view to transit network |
| `G` | Diagram | Toggle Octilinear 45°/90° vs. Geographic view |
| `L` | Diagram | Toggle station labels |
| `=` / `-` | Diagram | Zoom in / out (mouse wheel zooms to cursor) |
| `Esc` | Diagram / Modal | Close active modal → clear search → close diagram and return to gameplay |
| `Ctrl+Z` / `Ctrl+Y` | Diagram | Undo / redo the last transit-network edit |

## Editing and Sync Workflow

- Click a station to select it. Hold `Ctrl` and click additional stations to build a multi-selection; the Inspector shows bulk add/remove actions for each line.
- Undo and redo cover saved network edits for the current world or server session. A station drag is recorded as one edit; switching contexts starts a fresh history.
- When a server map differs from the local map, Neurath opens the diagram and keeps both versions available until you choose **USE SERVER MAP** or **KEEP LOCAL + PUBLISH**.
- Server sync choices replace or publish a complete map. Use the existing VCS snapshots when you need durable history across sessions.

## Spectate & Teleport Permissions

Everything except Spectate and Teleport works for every player. By default those two need OP level 2. Without Neurath on the server, the client falls back to vanilla `/gamemode` and `/tp`, which always need OP.

With Neurath installed on the server, an admin can open them up in `config/neurath-server.json`, which is created on first start. Changes take effect after a server restart.

```json
{
  "opLevel": 2,
  "spectate": { "access": "everyone", "allowlist": [] },
  "teleport": { "access": "allowlist", "allowlist": ["Alice", "0f3c...-uuid"] },
  "usePermissionNodes": true
}
```

- **`access`:** `op` (default) means only players with `opLevel`. `allowlist` adds the listed names or UUIDs. `everyone` lets any player use it.
- **`spectate`:** enter spectator mode, fly around and hop to players or favorites while spectating, and change spectator speed. **`teleport`:** move your real body to a player or a saved location.
- **Permission nodes:** if the Fabric Permissions API is installed (for example with LuckPerms), `neurath.spectate` and `neurath.teleport` also grant access.
- Returning from Spectate is always allowed, so a player whose access is removed can still get back. Players who are already in spectator mode for some other reason can't use Neurath's Spectate unless they have `opLevel`.
- Note that spectator mode lets players see through walls and scout the whole world.

## Building from Source

```bash
# Windows (JDK 25)
build.bat test build

# Linux / macOS (JDK 25)
./gradlew test build
```

Output JAR: `build/libs/neurath-<version>.jar`

## Related Suite Mods

- **[Liskov](https://github.com/GermanCGArtist/Liskov)** — Shared ImGui UI host, Drives filesystem, `.liskov-vcs/`, and `liskov:sync`
- **[Manhattan](https://github.com/GermanCGArtist/Manhattan)** — Automation scripting, Midtown path engine, and fleet client
- **[Manhattan Fleet Server](https://github.com/GermanCGArtist/manhattan-fleet-server)** — Server-side multi-bot fleet coordinator
- **[Vitruvius](https://github.com/GermanCGArtist/Vitruvius)** — Blender-style 3D schematic scene editor (`F6`)
