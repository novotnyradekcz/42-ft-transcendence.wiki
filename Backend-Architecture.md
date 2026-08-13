# ⚙️ Backend Architecture

This document provides a comprehensive overview of the **`ft_transcendence` (FT_BBS)** backend architecture built with **Rust** and **Actix-web 4**.

---

## 🛠️ Technology Stack

| Library / Tool | Version | Purpose |
| :--- | :--- | :--- |
| **Rust Toolchain** | `1.95.0` (Edition 2021) | Safe, high-performance system runtime |
| **Actix-web** | `4.x` | Asynchronous web framework & HTTP routing |
| **Actix-ws** | `0.3.0` | High-performance WebSocket connection management |
| **Diesel ORM** | `2.2.0` | Type-safe PostgreSQL ORM & query builder |
| **Diesel Migrations** | `2.2.0` | Embedded database migration runner |
| **actix-security** | `0.2.3` | Argon2 password hashing & JWT token engine |
| **PostgreSQL** | `17.10` | Relational database engine |
| **Serde** | `1.0` | JSON serialization and deserialization |

---

## 📂 Source Code Layout (`server/src`)

```text
server/src/
├── main.rs                   # Entrypoint, AppState setup, server binding, route scopes
├── schema.rs                 # Auto-generated Diesel database table definitions
├── authenticator/            # AuthMiddleware, Argon2 password matching, JWT verification
│   └── mod.rs
├── router/                   # REST API route handlers (JSON endpoints)
│   └── mod.rs
├── model/                    # DB initializers, migrations, and Diesel query models
│   ├── database_initializer.rs
│   ├── database_migrations.rs
│   ├── users.rs
│   ├── discussions.rs
│   ├── games.rs
│   ├── mails.rs
│   └── session.rs
├── websocket/                # WebSocket connection handlers & protocol upgrade logic
│   └── mod.rs
├── games/                    # In-memory multiplayer Lobby, rooms, tick loop & game logic
│   ├── mod.rs
│   └── scripts/              # ASCII game scripts & assets
├── status/                   # User online presence registry & event broadcasting
│   └── mod.rs
└── session/                  # JWT token blacklist management & DB persistence
    └── mod.rs
```

---

## 🧠 Shared Application State (`Arc<AppState>`)

The server uses a thread-safe shared state object wrapped in `Arc<AppState>` and registered with Actix-web via `.app_data(Data::new(state.clone()))`.

```rust
struct AppState {
    database: Mutex<DatabaseInitializer>,
    lobby: Mutex<Lobby>,
    status: Mutex<StatusRegistry>,
    encoder: Argon2PasswordEncoder,
    jwt_authenticator: JwtAuthenticator,
    jwt_token_service: JwtTokenService,
    token_blacklist: RwLock<HashSet<String>>,
}
```

### State Components
1. **`database`**: Holds the active Diesel database connection pool and environment settings.
2. **`lobby`**: In-memory multiplayer game manager containing player queues, active game rooms, and ball/paddle physics tick loops.
3. **`status`**: Presence registry tracking active WebSocket connection channels to broadcast online user status updates in real-time.
4. **`encoder`**: Argon2 password hashing instance for memory-hard credential verification.
5. **`jwt_authenticator` & `jwt_token_service`**: Generates, signs, and validates Access and Refresh JWT tokens.
6. **`token_blacklist`**: Thread-safe `RwLock<HashSet<String>>` keeping invalidated token IDs (JTIs) in memory, backed by the database.

---

## 🔐 Security & Authentication Engine

Authentication is powered by custom middleware (`AuthMiddleware`) enforcing stateless JWT token validation wrapped in Actix-web's `SecurityTransform`.

```mermaid
flowchart TD
    Req["Incoming HTTP Request"] --> ScopeCheck{"Is Route Public?\n(/register, /refresh, /games/play, /status)"}
    
    ScopeCheck -->|Yes| PublicHandler["Execute Public Route Handler"]
    ScopeCheck -->|No| AuthCheck["AuthMiddleware::get_user()"]
    
    AuthCheck --> HeaderType{"Auth Header Type?"}
    
    HeaderType -->|Bearer JWT| ValidateJWT["Validate JWT Signature & Claims"]
    HeaderType -->|Basic Base64| ValidateBasic["Validate Argon2 Password Hash"]
    HeaderType -->|None| Reject401["Return HTTP 401 Unauthorized"]
    
    ValidateJWT --> BlacklistCheck{"Is Token JTI in Blacklist?"}
    BlacklistCheck -->|Yes| Reject401
    BlacklistCheck -->|No| AcceptUser["Attach User to Request Context"]
    
    ValidateBasic -->|Hash Match| AcceptUser
    ValidateBasic -->|Hash Mismatch| Reject401
    
    AcceptUser --> Handler["Execute Protected Controller"]
```

### Token Lifecycle & Expiration
* **Access Tokens**: Expire in **10 minutes**.
* **Refresh Tokens**: Expire in **24 hours**.
* **Logout / Revocation**: When a user logs out (`POST /users/logout`), the token's JTI is inserted into table `ftt_token_blacklist` and added to `token_blacklist` in-memory set.
* **Boot Synchronization**: On server startup, `load_valid_blacklisted_tokens` pre-loads all non-expired blacklisted tokens from PostgreSQL into memory.

---

## 🗄️ Database ORM & Schema (`schema.rs`)

The system uses **Diesel ORM** with automatic migrations executed on startup via `diesel_migrations::embed_migrations!`.

```mermaid
erDiagram
    ftt_users ||--o{ ftt_games : "authors"
    ftt_users ||--o{ ftt_posts : "authors"
    ftt_users ||--o{ ftt_mail : "sends/receives"
    ftt_discussions ||--o{ ftt_posts : "contains"

    ftt_users {
        int id PK
        string name
        string email
        string password "Argon2 Hash"
        string bio
        string avatar_url
        string friends "Comma-separated IDs"
    }

    ftt_discussions {
        int id PK
        int n_posts
        string name
        string info
        string image
    }

    ftt_posts {
        int id PK
        int author FK
        int discussion_id FK
        string name
        string perex
        string body
        string images
    }

    ftt_games {
        int id PK
        int author FK
        string name
        string body "ASCII / Lua Game Source"
    }

    ftt_mail {
        int id PK
        int sender FK
        int recipient FK
        string title
        string body
        string images
    }

    ftt_token_blacklist {
        int id PK
        string token_key "JTI or Token string"
        int8 expires_at "Unix Timestamp"
    }
```

---

## ⚡ WebSocket Services

The backend exposes two real-time WebSocket endpoints:

### 1. Games WS (`/api/games/play`)
* Handler: `play_game_ws`
* Upgrades HTTP requests to WebSocket frames using `actix-ws`.
* Authenticates connection via `Sec-WebSocket-Protocol` header (`auth_token`).
* Pipes player movement inputs (`UP`, `DOWN`) to the shared `Lobby` state and streams game frames back to clients.

### 2. Presence & Status WS (`/api/status`)
* Handler: `status_ws`
* Maintains active connection channels in `StatusRegistry`.
* Broadcasts real-time events when users log in, log out, or switch online status.

---

## 🎯 Next Steps
* Detailed frontend architecture in **[Frontend Architecture](Frontend-Architecture)**.
* Detailed WebSocket engine in **[Real-Time & WebSockets](Real-Time-&-WebSockets)**.
* REST API endpoints catalog in **[Public REST API Reference](Public-REST-API-Reference)**.
