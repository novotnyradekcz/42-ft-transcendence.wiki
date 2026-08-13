# 🎮 Gaming Engine & Wasmoon

This document details the **`ft_transcendence` (FT_BBS)** retro ASCII gaming engine, WebSockets matchmaking lobby, and client-side **Wasmoon (Lua in WebAssembly)** execution sandbox.

---

## 🕹️ System Architecture Overview

The gaming engine uses a hybrid client/server architecture combining a **Rust Actix-ws Lobby Manager** with a **Client-Side Wasmoon (Lua 5.4 WASM)** execution sandbox.

```mermaid
flowchart TB
    subgraph Client1 ["🖥️ Player 1 Browser"]
        LuaVM1["Wasmoon Engine (Lua 5.4 WASM)\n• Renders 40x20 ASCII Grid\n• Handles User Inputs (Clicks/Keys)"]
    end

    subgraph Backend ["🦀 Rust Backend (Actix-ws)"]
        Lobby["In-Memory Lobby State\n• Room Matching Queue\n• Session Management"]
        Relay["WebSocket Relay Engine\n• Relays GameAction Data\n• Handles Disconnects"]
    end

    subgraph Client2 ["🖥️ Player 2 Browser"]
        LuaVM2["Wasmoon Engine (Lua 5.4 WASM)\n• Renders 40x20 ASCII Grid\n• Handles User Inputs (Clicks/Keys)"]
    end

    Client1 -->|WS /games/play/ws| Backend
    Client2 -->|WS /games/play/ws| Backend
    Backend --- Lobby
    Lobby --- Relay
    Relay <-->|Bidirectional GameAction Data| Client1
    Relay <-->|Bidirectional GameAction Data| Client2
```

---

## 📟 ASCII Grid Renderer

Games render within a retro 1980s 40x20 cell ASCII matrix inside the terminal UI:

```typescript
const GRID_COLS = 40;
const GRID_ROWS = 20;

type Cell = {
  char: string;
  color: string; // Validated color string (e.g. green, amber, #00ff00)
};
```

### Grid Features
* **CRT Screen Emulation**: High-contrast green and amber terminal colors matching retro CRT monitors.
* **Interactive Cells**: Mouse clicks on grid coordinates invoke the Lua engine's `on_click(x, y)` callback.

---

## 🌙 Wasmoon (Lua in WebAssembly) Integration

Each game match initializes an isolated Lua 5.4 virtual machine inside WebAssembly using **Wasmoon** ([GamePlayPage.tsx](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/pages/GamePlayPage.tsx)):

```typescript
import { LuaFactory } from "wasmoon";

const factory = new LuaFactory("/glue.wasm");
const lua = await factory.createEngine();
```

### 1. JavaScript $\rightarrow$ Lua Bindings (Global Functions Exposed to Lua)
When a match begins, JavaScript registers host API functions inside the Lua engine:

| Lua Function | Arguments | Description |
| :--- | :--- | :--- |
| `draw_cell(x, y, text, color)` | `(x: number, y: number, text: string, color: string)` | Draws characters starting at grid coordinate `(x, y)` with designated color |
| `clear_screen()` | None | Flushes and clears the entire 40x20 ASCII canvas |
| `send_message(payload)` | `(payload: string)` | Relays a data payload string over WebSockets to the opponent |
| `player_index` | Global variable (`1` or `2`) | Identifies whether the current client is Player 1 or Player 2 |

### 2. Lua $\rightarrow$ JavaScript Callbacks (Hooks Defined by Game Scripts)
Custom Lua game scripts implement hooks that JavaScript triggers during gameplay:

| Lua Callback Hook | Trigger Condition | Description |
| :--- | :--- | :--- |
| `on_click(x, y)` | User clicks a grid cell | Invoked when the player clicks on coordinates `(x, y)` |
| `on_network_message(data)` | Socket receives `game_action` | Invoked when network data arrives from the opponent |

---

## ⚔️ WebSocket Matchmaking & Lobby Protocol

Matchmaking is managed by `Lobby` ([server/src/games/mod.rs](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/server/src/games/mod.rs)) over `/api/games/play/ws`.

```mermaid
sequenceDiagram
    autonumber
    participant P1 as 👤 Player 1
    participant Lobby as 🦀 Rust Lobby
    participant P2 as 👤 Player 2

    P1->>Lobby: WS Connect (`game_id=1`, `user_id=101`)
    Lobby->>Lobby: Create Room `room_1`, set P1 as Player 1
    Lobby-->>P1: `{"type": "match_waiting"}`

    P2->>Lobby: WS Connect (`game_id=1`, `user_id=102`)
    Lobby->>Lobby: Match P2 into `room_1` as Player 2
    
    Lobby-->>P1: `{"type": "match_start", "player_index": 1, "opponent_name": "P2", "script": "..."}`
    Lobby-->>P2: `{"type": "match_start", "player_index": 2, "opponent_name": "P1", "script": "..."}`

    loop Active Gameplay
        P1->>Lobby: `{"type": "game_action", "data": "MOVE:UP"}`
        Lobby-->>P2: `{"type": "game_action", "data": "MOVE:UP"}`
        P2->>Lobby: `{"type": "game_action", "data": "SCORE:1"}`
        Lobby-->>P1: `{"type": "game_action", "data": "SCORE:1"}`
    end

    P1->>Lobby: Disconnect / Close WS
    Lobby-->>P2: `{"type": "opponent_disconnected"}`
```

---

## 📤 Custom Game Script Uploads

Users can create and upload their own custom ASCII games using Lua 5.4 scripts:

* **Command**: `upload` in the games section (`/games/show`).
* **Endpoint**: `POST /api/games`
* **Payload**:
  ```json
  {
    "name": "Custom Space Invaders",
    "body": "-- Lua 5.4 Script\nfunction on_click(x, y)\n  draw_cell(x, y, '*', 'red')\nend"
  }
  ```

---

## 🎯 Next Steps
* Check out progression & stats in **[Leaderboards & Match History](Leaderboards-&-Match-History)**.
* View REST API reference in **[Public REST API Reference](Public-REST-API-Reference)**.
