# Writing Custom Lua Games

This guide explains how to write, test, and upload custom 2-player ASCII games for **`ft_transcendence` (FT_BBS)** using **Lua 5.4** compiled into WebAssembly via **Wasmoon**.

---

## Overview & Execution Sandbox

All games on `ft_transcendence` are written in **Lua 5.4** and run client-side inside a sandboxed WebAssembly virtual machine in the browser. 

```mermaid
flowchart LR
    subgraph Browser ["🖥️ Wasmoon Execution Environment"]
        Init["Lua 5.4 VM Initialized"] --> Script["Script Loaded & Executed"]
        Script --> Hooks["Listen for Event Hooks\n• on_click(x, y)\n• on_network_message(payload)"]
        Hooks --> HostCalls["Invoke Host Functions\n• draw_cell(x, y, text, color)\n• send_message(payload)\n• clear_screen()"]
    end
```

### Key Execution Properties
* **Client-Side Sandbox**: Each player runs their own isolated instance of your Lua script inside the browser.
* **Deterministic Dual-Client Logic**: The server relays raw data payloads between clients but does not execute the game logic. Your Lua script uses the global `player_index` variable (1 or 2) to determine player identity and render the correct view.
* **Event-Driven Architecture**: The script executes top-to-bottom on match start, then responds asynchronously to user mouse clicks (`on_click`) and incoming network data (`on_network_message`).

---

## Grid System & ASCII Canvas

Games are rendered on a retro 1980s **40x20 ASCII matrix**:

```
(x=1, y=1)  +--------------------------------------+  (x=40, y=1)
            |                                      |
            |            40 COLUMNS WIDE           |
            |                                      |
            |             20 ROWS HIGH             |
            |                                      |
(x=1, y=20) +--------------------------------------+  (x=40, y=20)
```

### Coordinate Rules
* **1-Based Indexing**: Coordinates start at `(1, 1)` (top-left corner) and range up to `(40, 20)` (bottom-right corner).
* **Column (`x`)**: Horizontal position from `1` (leftmost column) to `40` (rightmost column).
* **Row (`y`)**: Vertical position from `1` (top row) to `20` (bottom row).

### Color Palette & Formatting
Text can be styled using CRT monitor standard terminal colors or standard CSS format strings:
* **Preset Colors**: `"green"` (default), `"amber"`, `"cyan"`, `"yellow"`, `"red"`, `"white"`, `"blue"`, `"magenta"`.
* **Hex / RGB Colors**: CSS hex codes (e.g. `"#ff0000"`, `"#00ffaa"`) or RGB strings.
* **Safety Validation**: Colors are validated against safe CSS patterns (`/^[a-zA-Z0-9#,-]+$/`). Invalid colors automatically fallback to `"green"`.

---

## Host API Reference (JavaScript $\rightarrow$ Lua)

When a match starts, the game container exposes four global bindings to your Lua script:

### Global Functions

| Lua Function | Parameters | Description |
| :--- | :--- | :--- |
| `draw_cell(x, y, text, color)` | `x`: `number`<br>`y`: `number`<br>`text`: `string`<br>`color`: `string` | Draws text starting at coordinate `(x, y)` with the specified color. Multi-character strings write horizontally across columns. |
| `clear_screen()` | None | Flushes the grid canvas, filling all 40x20 cells with blank space characters (`" "`). |
| `send_message(payload)` | `payload`: `string` | Relays a data payload string over WebSockets to the opponent's browser. Maximum length: 2,000 characters. |

#### `draw_cell(x, y, text, color)`
Draws text starting at column `x`, row `y`.
* If `text` contains multiple characters (e.g. `"TIC-TAC-TOE"`), characters fill sequentially to the right starting at `x`.
* Characters extending past column 40 or row 20 are automatically clipped.
* Maximum string length per `draw_cell` call is 40 characters.

```lua
-- Examples:
draw_cell(10, 2, "PLAYER 1 TURN", "yellow")
draw_cell(5, 5, "[X]", "cyan")
draw_cell(1, 1, "+--------------------------------------+", "white")
```

#### `clear_screen()`
Resets the entire 40x20 playfield. Call this before redrawing the scene to avoid visual artifacts from previous states.

```lua
clear_screen()
draw_cell(1, 1, "Canvas Refreshed", "green")
```

#### `send_message(payload)`
Transmits data to the opponent player's client via the WebSocket relay server.

```lua
-- Send move coordinates to opponent
send_message("MOVE:3,4")
```

### Global Variables

| Global Variable | Type | Value | Description |
| :--- | :--- | :--- | :--- |
| `player_index` | `number` | `1` or `2` | Injected by the host. `1` indicates Player 1 (Match Host), `2` indicates Player 2 (Joiner). |

```lua
if player_index == 1 then
    my_symbol = "X"
else
    my_symbol = "O"
end
```

---

## Callback Hooks Reference (Lua $\rightarrow$ JavaScript)

Your Lua script defines event handlers that the host calls when player actions or network events occur:

| Callback Hook | Signature | Invocation Trigger |
| :--- | :--- | :--- |
| `on_click(x, y)` | `function on_click(x, y)` | Triggered when the local player clicks a cell on the grid at column `x`, row `y`. |
| `on_network_message(payload)` | `function on_network_message(payload)` | Triggered when a WebSocket payload sent by the opponent via `send_message()` arrives. |

### `on_click(x, y)`
Invoked whenever the player clicks anywhere within the 40x20 terminal window.
* `x`: Column index (`1` to `40`) of the clicked cell.
* `y`: Row index (`1` to `20`) of the clicked cell.

```lua
function on_click(x, y)
    -- Check if click falls inside a button region at x: 10..20, y: 15
    if x >= 10 and x <= 20 and y == 15 then
        send_message("CLICKED_BUTTON")
    end
end
```

### `on_network_message(payload)`
Invoked when network data sent by the opponent arrives.
* `payload`: The exact `string` passed into `send_message()` by the opponent.

```lua
function on_network_message(payload)
    if payload:sub(1, 5) == "MOVE:" then
        local move_data = payload:sub(6)
        -- Process opponent's move
    end
end
```

---

## Match Lifecycle & Game Over Protocol

The server automatically monitors network payloads for match completion messages to record game history, update leaderboards, and process achievements.

### Declaring a Winner
To complete a match, call `send_message()` with the `game_over:` protocol prefix:

| Payload | Result | Action Taken |
| :--- | :--- | :--- |
| `send_message("game_over:1")` | Player 1 Victory | Records Player 1 as winner in DB, checks victory achievements. |
| `send_message("game_over:2")` | Player 2 Victory | Records Player 2 as winner in DB, checks victory achievements. |
| `send_message("game_over:0")` | Draw / Tie | Records match as a draw. |

```lua
local function declare_winner(winner_player_index)
    clear_screen()
    if winner_player_index == player_index then
        draw_cell(10, 10, "YOU WON THE MATCH!", "green")
    elseif winner_player_index == 0 then
        draw_cell(10, 10, "MATCH ENDED IN A DRAW!", "yellow")
    else
        draw_cell(10, 10, "YOU WERE DEFEATED!", "red")
    end

    -- Send game_over notification if this player identified the end condition
    send_message("game_over:" .. winner_player_index)
end
```

---

## Complete Starter Template

Here is a full, ready-to-run turn-based mini-game script demonstrating screen setup, click handling, networking, and victory declarations:

```lua
-- ===================================================================
-- FT_TRANSCENDENCE LUA GAME STARTER TEMPLATE
-- Simple Grid Target Capture Game
-- ===================================================================

-- 1. Game State Setup
local current_turn = 1  -- Player 1 starts
local p1_score = 0
local p2_score = 0
local target_x = 20
local target_y = 10

-- Determine player role
local my_role = "Player 1 (Host)"
local my_color = "cyan"
if player_index == 2 then
    my_role = "Player 2 (Guest)"
    my_color = "yellow"
end

-- 2. Render Function
local function draw_game()
    clear_screen()

    -- Title & Status Bar
    draw_cell(1, 1, "========================================", "white")
    draw_cell(1, 2, " ASCII TARGET CAPTURE - 2 PLAYER MATCH  ", "green")
    draw_cell(1, 3, "========================================", "white")
    
    draw_cell(2, 5, "You are: " .. my_role, my_color)
    draw_cell(2, 6, "Scores -> P1: " .. p1_score .. " | P2: " .. p2_score, "white")

    -- Turn Indicator
    if current_turn == player_index then
        draw_cell(2, 8, ">>> YOUR TURN! Click the target [*] <<<", "yellow")
    else
        draw_cell(2, 8, "Waiting for opponent move...", "red")
    end

    -- Draw Target Object
    draw_cell(target_x, target_y, "[*]", "magenta")

    -- Footer / Instructions
    draw_cell(2, 18, "First player to score 3 points wins!", "white")
    draw_cell(1, 20, "========================================", "white")
end

-- 3. Win Condition Checker
local function check_game_over()
    if p1_score >= 3 then
        draw_game()
        draw_cell(10, 12, "*** PLAYER 1 VICTORY! ***", "green")
        if player_index == 1 then send_message("game_over:1") end
        return true
    elseif p2_score >= 3 then
        draw_game()
        draw_cell(10, 12, "*** PLAYER 2 VICTORY! ***", "green")
        if player_index == 2 then send_message("game_over:2") end
        return true
    end
    return false
end

-- 4. User Click Handler
function on_click(x, y)
    -- Ignore click if game is over or not local player's turn
    if p1_score >= 3 or p2_score >= 3 then return end
    if current_turn ~= player_index then return end

    -- Check if player clicked near the target (target spans columns target_x..target_x+2)
    if y == target_y and x >= target_x and x <= target_x + 2 then
        -- Update score locally
        if player_index == 1 then
            p1_score = p1_score + 1
        else
            p2_score = p2_score + 1
        end

        -- Move target to a new position
        target_x = (target_x + 7) % 30 + 5
        target_y = (target_y + 3) % 8 + 9

        -- Pass turn
        current_turn = (player_index == 1) and 2 or 1

        -- Broadcast move to opponent: "SCORE:<target_x>,<target_y>"
        send_message("SCORE:" .. target_x .. "," .. target_y)

        draw_game()
        check_game_over()
    end
end

-- 5. Network Message Receiver
function on_network_message(payload)
    if payload:sub(1, 6) == "SCORE:" then
        local coords = payload:sub(7)
        local new_x, new_y = coords:match("([^,]+),([^,]+)")
        new_x = tonumber(new_x)
        new_y = tonumber(new_y)

        -- Update opponent score
        if player_index == 1 then
            p2_score = p2_score + 1
        else
            p1_score = p1_score + 1
        end

        if new_x and new_y then
            target_x = new_x
            target_y = new_y
        end

        -- Pass turn back to local player
        current_turn = player_index

        draw_game()
        check_game_over()
    end
end

-- 6. Initial Render
draw_game()
```

---

## Uploading & Publishing Custom Games

Once your Lua script is written and tested, you can publish it to the `ft_transcendence` platform so other players can join your matches.

### Uploading via UI
1. Navigate to the **Games Section** (`/games/show`).
2. Click the **Upload Custom Game** button.
3. Provide a game title and paste your Lua 5.4 script body.
4. Submit to create your public game entry.

### Uploading via REST API
You can also programmatically upload games using the `POST /api/games/create` endpoint:

* **Endpoint**: `POST /api/games/create`
* **Headers**: `Content-Type: application/json`, `Authorization: Bearer <token>`
* **Payload Constraints**:
  * `name`: String (1 to 100 characters).
  * `body`: Lua 5.4 source code string (Maximum size: **100 KB**).

```json
{
  "name": "Custom Target Capture",
  "body": "-- Lua 5.4 Script\nfunction on_click(x, y)\n  draw_cell(x, y, '*', 'yellow')\nend"
}
```

---

## Best Practices & Security Limits

To ensure high performance and prevent abuse, the sandboxed environment enforces several runtime limits:

* **Canvas Grid Bounds**: The playfield is strictly 40x20 cells. Coordinates outside `1..40` for `x` and `1..10` for `y` are safely clamped/discarded.
* **Draw Character Limits**: Individual `draw_cell()` strings are capped at 40 characters.
* **Network Payload Limit**: Calls to `send_message()` are capped at **2,000 characters** per frame.
* **Memory Limits**: Each game runs in its own isolated WebAssembly heap that is reclaimed immediately when the match finishes or disconnects.
* **State Synchronization**: Always make your Lua logic deterministic or exchange state updates explicitly via `send_message()` so both clients maintain synchronized views of the board.

---

## Next Steps
* Learn about Wasmoon engine integration and socket handling in **[Gaming Engine & Wasmoon](Gaming-Engine-&-Wasmoon)**.
* View REST API reference details in **[Public REST API Reference](Public-REST-API-Reference)**.
* Track player stats and game results in **[Leaderboards & Match History](Leaderboards-&-Match-History)**.

