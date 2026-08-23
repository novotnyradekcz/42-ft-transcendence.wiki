# Match History, Leaderboard & Achievements 

---

## Overview

The Game Statistics module tracks player performance across 1v1 multiplayer matches, records match logs into PostgreSQL, calculates global player rankings, and handles real-time achievement badge unlocks.

---

## System Architecture & Achievements Integration

When a match concludes on the WebSocket server (`/games/play/ws`), the backend writes the result to `ftt_game_history` and immediately executes an automated achievements audit.

```mermaid
flowchart TB
    subgraph MatchEnd ["🎮 Match Conclusion"]
        WS["WebSocket Relay Engine"] --> SaveDB["Save Match Record in ftt_game_history"]
    end

    subgraph Audit ["🏅 Achievements Audit Engine"]
        SaveDB --> AuditProc["Evaluate Player Milestones (Wins / Losses / Plays)"]
        AuditProc --> InsertNew["Insert Unlocked Badges into ftt_player_achievements"]
    end

    subgraph Broadcast ["📡 Real-Time Notifications & UI"]
        InsertNew --> WSNotify["Push WS Frame: achievement_unlocked"]
        WSNotify --> ClientToast["Display Toast Notification in Browser"]
        InsertNew --> LeaderboardView["Render Emoji Badges on Global Leaderboard"]
    end
```

---

## Database Schema (`ftt_game_history` & Achievements)

Match records and achievement progression are stored in PostgreSQL using Diesel ORM across three interconnected domain tables:

```mermaid
erDiagram
    ftt_users ||--o{ ftt_game_history : "player1 / player2 / winner"
    ftt_games ||--o{ ftt_game_history : "game_id"
    ftt_users ||--o{ ftt_player_achievements : "user_id"
    ftt_achievements ||--o{ ftt_player_achievements : "achievement_id"

    ftt_game_history {
        int id PK
        int game_id FK
        string game_name
        int player1_id FK
        int player2_id FK
        int winner_id FK "Nullable (NULL on draws)"
        timestamp played_at "Match timestamp"
    }

    ftt_achievements {
        int id PK
        string name
        string description
        string emoji
    }

    ftt_player_achievements {
        int user_id PK, FK
        int achievement_id PK, FK
        timestamp unlocked_at
    }
```

### Table Definitions

#### 1. `ftt_game_history`
* **`id`**: Primary Key integer.
* **`game_id`**: Foreign Key referencing `ftt_games(id)`.
* **`game_name`**: Snapshot of the played game title.
* **`player1_id`**: Foreign Key referencing `ftt_users(id)`.
* **`player2_id`**: Foreign Key referencing `ftt_users(id)`.
* **`winner_id`**: Foreign Key referencing `ftt_users(id)` (set to `NULL` in case of a draw).
* **`played_at`**: UTC Timestamp when the match concluded.

#### 2. `ftt_achievements`
* **`id`**: Primary Key integer.
* **`name`**: Title of the achievement badge.
* **`description`**: Detailed requirement description.
* **`emoji`**: Visual representation emoji icon.

#### 3. `ftt_player_achievements`
* **`user_id`**: Composite Primary Key & Foreign Key referencing `ftt_users(id)` (`ON DELETE CASCADE`).
* **`achievement_id`**: Composite Primary Key & Foreign Key referencing `ftt_achievements(id)` (`ON DELETE CASCADE`).
* **`unlocked_at`**: UTC Timestamp when the player unlocked the badge.

---

## Achievements Catalog & Unlock Triggers

The system includes 9 default achievement badges evaluated automatically upon match completion:

| ID | Emoji | Achievement Name | Description | Backend Unlock Criterion |
| :--- | :--- | :--- | :--- | :--- |
| `1` | 🎮 | **Playa** | Play your first game | Total matches played $\ge 1$ |
| `2` | 🥇 | **Winner** | Win your first game | Total matches won $\ge 1$ |
| `3` | 🩹 | **No shame in losing** | Lose your first game | Total matches lost $\ge 1$ |
| `4` | 🕹️ | **Serial playa** | Play 3 games | Total matches played $\ge 3$ |
| `5` | 🏆 | **Serial winner** | Win 3 games | Total matches won $\ge 3$ |
| `6` | 🗿 | **It builds character** | Lose 3 games | Total matches lost $\ge 3$ |
| `7` | 👑 | **Big Playa** | Play 10 games | Total matches played $\ge 10$ |
| `8` | 💎 | **Big Winner** | Win 10 games | Total matches won $\ge 10$ |
| `9` | 🧂 | **They must be cheating** | Lose 10 games | Total matches lost $\ge 10$ |

---

## API Endpoints Catalog

### 1. User Match History (`GET /api/games/history`)
Returns chronological match history for a specified user ID.

* **Query Parameters**: `?user_id=<user_id>` (Required)
* **Sorting**: `played_at DESC`
* **Response Payload (`200 OK`)**:
  ```json
  [
    {
      "id": 42,
      "game_id": 1,
      "game_name": "Pong Terminal",
      "player1_id": 101,
      "player1_name": "admin",
      "player2_id": 102,
      "player2_name": "guest",
      "winner_id": 101,
      "winner_name": "admin",
      "played_at": "2026-08-12 20:00"
    }
  ]
  ```

---

### 2. Global Leaderboard (`GET /api/games/leaderboard`)
Aggregates match records, calculates player win ratios, fetches up to **3 latest achievement emojis** per player, and returns the **Top 10** ranked users.

* **Response Payload (`200 OK`)**:
  ```json
  [
    {
      "rank": 1,
      "user_id": 101,
      "user_name": "admin",
      "wins": 15,
      "losses": 2,
      "draws": 1,
      "win_loss_ratio": 7.5,
      "latest_achievements": ["💎", "👑", "🏆"]
    },
    {
      "rank": 2,
      "user_id": 102,
      "user_name": "guest",
      "wins": 10,
      "losses": 4,
      "draws": 0,
      "win_loss_ratio": 2.5,
      "latest_achievements": ["👑", "🏆", "🕹️"]
    }
  ]
  ```

---

### 3. User Achievements Catalog (`GET /api/games/achievements`)
Fetches all achievement badges for the authenticated user, evaluating pending unlocks and returning lock/unlock status.

* **Headers**: `Authorization: Bearer <token>`
* **Response Payload (`200 OK`)**:
  ```json
  [
    {
      "id": 1,
      "name": "Playa",
      "description": "Play your first game",
      "emoji": "🎮",
      "unlocked": true,
      "unlocked_at": "2026-08-20 14:30"
    },
    {
      "id": 8,
      "name": "Big Winner",
      "description": "Win 10 games",
      "emoji": "💎",
      "unlocked": false,
      "unlocked_at": null
    }
  ]
  ```

---

## Real-Time WebSocket Achievements Notification

When an active match ends on `/games/play/ws` and triggers a new achievement unlock, the server pushes an `achievement_unlocked` WebSocket message to the winner/loser sessions:

```json
{
  "type": "achievement_unlocked",
  "achievements": [
    {
      "id": 2,
      "name": "Winner",
      "description": "Win your first game",
      "emoji": "🥇"
    }
  ]
}
```

Client browsers display animated toast notifications upon receiving this frame during match execution.

---

## Ranking & Statistics Algorithm

The backend calculates global rankings dynamically in `server/src/model/games.rs`:

1. **Win/Loss Ratio Calculation**:
   $$\text{Ratio} = \begin{cases} \text{wins} & \text{if losses} = 0 \\ \operatorname{round}\left(\frac{\text{wins}}{\text{losses}} \times 100\right) / 100 & \text{otherwise} \end{cases}$$

2. **Sorting Logic**:
   Primary sort by `win_loss_ratio DESC`, secondary tie-breaker sort by total `wins DESC`, tertiary tie-breaker by `user_id ASC`.

3. **Top 10 Truncation & Achievement Enrichment**:
   The sorted list is truncated to 10 entries, assigned 1-indexed `rank` numbers (`1` through `10`), and enriched with up to 3 most recently unlocked achievement emojis per user.

---

## Terminal UI Views & Commands

Three dedicated terminal pages display statistics and achievement progress within the vintage BBS aesthetic:

| Command | Aliases | Terminal Page Component | Route Path | Description |
| :--- | :--- | :--- | :--- | :--- |
| `history` | `gh`, `gamehistory` | `GameHistoryPage.tsx` | `/games/history` | Displays your full chronological 1v1 match history log |
| `leaderboard` | `lb`, `ranking` | `GameLeaderboardPage.tsx` | `/games/leaderboard` | Opens the global Top 10 player rankings table with achievement badges |
| `achievements` | `badges` | `GameAchievementsPage.tsx` | `/games/achievements` | Views all unlocked and locked achievement badges with descriptions |

---

## Next Steps
* Learn about custom Lua game development in **[Writing Custom Lua Games](Writing-Custom-Lua-Games)**.
* Learn about authentication in **[Authentication & Security](Authentication-&-Security)**.
* Learn about internationalization in **[Internationalization & Accessibility](Internationalization-&-Accessibility)**.
* Check out the 42 compliance breakdown in **[42 Module Compliance Matrix](42-Module-Compliance-Matrix)**.
