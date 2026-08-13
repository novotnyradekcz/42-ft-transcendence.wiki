# 🏆 Leaderboards & Match History

---

## 📊 Overview

The Game Statistics module tracks player performance across 1v1 multiplayer matches, records detailed match logs into PostgreSQL, and generates dynamic global player rankings.

---

## 🗄️ Database Schema (`ftt_game_history`)

Match records are stored in table `ftt_game_history` via Diesel ORM:

```mermaid
erDiagram
    ftt_users ||--o{ ftt_game_history : "player1 / player2 / winner"
    ftt_games ||--o{ ftt_game_history : "game_id"

    ftt_game_history {
        int id PK
        int game_id FK
        string game_name
        int player1_id FK
        int player2_id FK
        int winner_id FK "Nullable (NULL on draws)"
        timestamp played_at "Match timestamp"
    }
```

### Table Columns
* **`id`**: Primary Key integer.
* **`game_id`**: Foreign Key referencing `ftt_games(id)`.
* **`game_name`**: Snapshot of the played game title.
* **`player1_id`**: Foreign Key referencing `ftt_users(id)`.
* **`player2_id`**: Foreign Key referencing `ftt_users(id)`.
* **`winner_id`**: Foreign Key referencing `ftt_users(id)` (set to `NULL` in case of a draw).
* **`played_at`**: UTC Timestamp when the match concluded.

---

## 🌐 API Endpoints Catalog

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
Aggregates all match records across the platform, calculates statistics per player, and returns the **Top 10** ranked users.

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
      "win_loss_ratio": 7.5
    },
    {
      "rank": 2,
      "user_id": 102,
      "user_name": "guest",
      "wins": 10,
      "losses": 4,
      "draws": 0,
      "win_loss_ratio": 2.5
    }
  ]
  ```

---

## 🧮 Ranking & Statistics Algorithm

The backend calculates global rankings dynamically in `server/src/model/games.rs`:

1. **Win/Loss Ratio Calculation**:
   $$\text{Ratio} = \begin{cases} \text{wins} & \text{if losses} = 0 \\ \operatorname{round}\left(\frac{\text{wins}}{\text{losses}} \times 100\right) / 100 & \text{otherwise} \end{cases}$$

2. **Sorting Logic**:
   Primary sort by `win_loss_ratio DESC`, secondary tie-breaker sort by total `wins DESC`.

3. **Top 10 Truncation**:
   The sorted list is truncated to 10 entries and assigned 1-indexed `rank` numbers (`1` through `10`).

---

## 🖥️ Terminal UI Views & Commands

Two dedicated terminal pages display statistics within the vintage BBS aesthetic:

| Command | Aliases | Terminal Page | Route Path | Description |
| :--- | :--- | :--- | :--- | :--- |
| `history` | `gh`, `gamehistory` | `GameHistoryPage.tsx` | `/games/history` | Displays your full chronological 1v1 match history log |
| `leaderboard` | `lb`, `ranking` | `GameLeaderboardPage.tsx` | `/games/leaderboard` | Opens the global Top 10 player rankings table |

---

## 🎯 Next Steps
* Learn about authentication in **[Authentication & Security](Authentication-&-Security)**.
* Learn about internationalization in **[Internationalization & Accessibility](Internationalization-&-Accessibility)**.
* Check out the 42 compliance breakdown in **[42 Module Compliance Matrix](42-Module-Compliance-Matrix)**.
