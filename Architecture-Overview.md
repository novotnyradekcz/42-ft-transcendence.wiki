# 🏗️ Architecture Overview

This page provides an in-depth breakdown of the **`ft_transcendence` (FT_BBS)** system architecture, container topology, data flow, real-time messaging, and core security design.

---

## 📐 System Topology & Container Architecture

The application is built using a microservices-inspired multi-container topology orchestrated via **Docker Compose** and **Nginx**.

```mermaid
flowchart TB
    Client["🌐 Client Browser\n(HTTPS / WSS)"]

    subgraph Docker ["🐳 Docker Compose Stack"]
        subgraph NginxContainer ["Reverse Proxy Container (Nginx:1.29)"]
            Nginx["Nginx Web Server\n(Ports 80 & 443)\n• SSL/TLS Termination\n• Static File Serving\n• Reverse Proxy Router"]
        end

        subgraph FrontendBuild ["Static Web Assets"]
            ViteApp["React 19 + TypeScript App\n• Vintage Terminal UI Engine\n• Wasmoon Lua Engine (WASM)"]
        end

        subgraph ServerContainer ["Backend Container (Rust)"]
            ActixServer["Actix-web 4 Server\n(Port 8080)"]
            
            subgraph ActixServices ["Actix Core Services"]
                REST["REST API Router\n(/users, /discussions, /mail)"]
                WSGames["Games WS Handler\n(/games/play)"]
                WSStatus["Presence WS Handler\n(/status)"]
                Auth["SecurityTransform\n(Argon2 + JWT Auth)"]
            end
            
            subgraph AppState ["Shared App State (Arc<AppState>)"]
                LobbyState["Lobby & Game Engine"]
                StatusState["StatusRegistry (Presence)"]
                BlacklistState["Token Blacklist (RwLock)"]
            end
        end

        subgraph DBContainer ["Database Container (PostgreSQL 17)"]
            Postgres["PostgreSQL 17 Database\n(Port 5432)\n• Diesel ORM Migrations\n• User & Game Data\n• Persistent Docker Volume"]
        end
    end

    Client -->|HTTPS / WSS| Nginx
    Nginx -->|Serves Static Dist| ViteApp
    Nginx -->|Proxy /api/* to :8080| ActixServer
    Nginx -->|WS Upgrade /api/games/play| WSGames
    Nginx -->|WS Upgrade /api/status| WSStatus
    ActixServer -->|Diesel Connection Pool| Postgres
    ActixServer --- AppState
```

---

## 🔌 Core Components Breakdown

### 1. Reverse Proxy & Edge Layer (Nginx)
* **Ports**: `80` (HTTP redirect) and `443` (HTTPS)
* **Responsibilities**:
  * **TLS Termination**: Handles local self-signed SSL certificates (`ENVIRONMENT=local`) or Let's Encrypt certificates (`ENVIRONMENT=production`).
  * **Static File Server**: Serves compiled Vite + React single-page application assets and WebAssembly binaries (`glue.wasm`).
  * **API & WS Routing**: Proxies all `/api/*` requests to the Rust backend container (`server:8080`).
  * **WebSocket Upgrade**: Handles HTTP `Upgrade` and `Connection` headers for real-time multiplayer and presence streams.

---

### 2. Frontend Layer (React 19 + TypeScript)
* **Technologies**: React 19, TypeScript, Vite, React Router DOM v7, Wasmoon (Lua in WebAssembly).
* **Key Architecture Elements**:
  * **UNIX Terminal Shell Engine**: Custom command interpreter ([commands.ts](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/commands.ts), [Terminal.tsx](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/components/Terminal.tsx)) rendering a retro 1980s BBS terminal interface.
  * **Wasmoon Sandbox**: Runs Lua scripts in WebAssembly inside the client browser to execute ASCII game logic dynamically.
  * **Internationalization Engine**: Client-side switcher supporting 3 languages (`en`, `cs`, `es`).
  * **WCAG 2.1 AA Compliance**: Keyboard navigation traps, screen reader friendly DOM structure, high contrast terminal colors.

---

### 3. Backend Layer (Rust / Actix-web 4)
* **Technologies**: Rust (edition 2021, toolchain 1.95.0), `actix-web`, `actix-ws`, `actix-security`, `diesel`.
* **Key Architecture Elements**:
  * **Stateful Shared Memory (`Arc<AppState>`)**:
    * `database`: Thread-safe database initializer and Diesel connection manager.
    * `lobby`: In-memory matchmaking queue, active game rooms, and paddle/ball tick loop.
    * `status`: Real-time presence registry (`StatusRegistry`) tracking connected socket clients and online user status.
    * `token_blacklist`: Thread-safe `RwLock<HashSet<String>>` storing revoked JWT IDs (JTIs) synced with the database.
  * **Security Middleware (`SecurityTransform`)**: Wraps protected HTTP route scopes, enforcing JWT validation and Argon2 password authorization.

---

### 4. Database Layer (PostgreSQL 17 + Diesel ORM)
* **Technologies**: PostgreSQL 17.10 (Debian Trixie container), Diesel ORM 2.2.0, `diesel_migrations`.
* **Responsibilities**:
  * Persistent storage for users, authentication tokens, discussions, messages, game stats, and match history.
  * Container health checks using `pg_isready` before starting backend services.
  * Persistent named volume (`postgres-data`).

---

## 🔄 Data Flow & Communication Patterns

### A. REST API Communication Flow
```mermaid
sequenceDiagram
    autonumber
    participant Client as 🖥️ Client (Browser)
    participant Nginx as 🛡️ Nginx Proxy
    participant Actix as 🦀 Actix-web Server
    participant Auth as 🔐 SecurityTransform
    participant DB as 🐘 PostgreSQL 17

    Client->>Nginx: POST /api/users/login (JSON credentials)
    Nginx->>Actix: Forward request to :8080/users/login
    Actix->>DB: Query user record via Diesel ORM
    DB-->>Actix: Return encoded password hash & user details
    Actix->>Actix: Verify Argon2 password hash
    Actix->>Actix: Mint Access JWT & Refresh Token
    Actix-->>Nginx: Return HTTP 200 (Tokens in JSON body)
    Nginx-->>Client: Deliver response to browser
```

---

### B. Real-Time WebSocket Communication Flow
```mermaid
sequenceDiagram
    autonumber
    participant Client as 🖥️ Client (Browser)
    participant Nginx as 🛡️ Nginx Proxy
    participant WS as ⚡ Actix WS Handler (/games/play)
    participant Lobby as 🎮 Lobby Engine (In-Memory)

    Client->>Nginx: GET /api/games/play (Upgrade: websocket, Sec-WebSocket-Protocol: auth_token)
    Nginx->>WS: Forward WS Handshake Upgrade
    WS->>WS: Authenticate Token from Subprotocol
    WS-->>Client: HTTP 101 Switching Protocols
    
    loop Live Game Tick Loop (60 FPS / Event Driven)
        Client->>WS: Send Player Input (e.g. Move Paddle Up/Down)
        WS->>Lobby: Update Paddle Position in Shared Lobby State
        Lobby->>Lobby: Calculate Ball Trajectory & Collision Physics
        Lobby-->>WS: Broadcast Updated Game Frame State
        WS-->>Client: Stream ASCII Canvas / Game Frame Data
    end
```

---

## 🔐 Security Architecture

1. **Stateless JWT + Revocation Blacklist**:
   * Short-lived Access Tokens (10 minutes expiry).
   * Long-lived Refresh Tokens (1 day expiry).
   * Server-side DB-backed token revocation list (`load_valid_blacklisted_tokens`) loaded into memory on server boot.

2. **Argon2 Password Hashing**:
   * Uses `actix-security`'s `Argon2PasswordEncoder` for secure, memory-hard password storage.

3. **WebSocket Subprotocol Authentication**:
   * Native browser WebSockets cannot send `Authorization: Bearer <token>` headers during initial HTTP handshake.
   * Authentication is passed safely via the `Sec-WebSocket-Protocol` header and validated server-side prior to establishing the socket.

---

## 🎯 Next Steps
* Detailed backend breakdown in **[Backend Architecture](Backend-Architecture)**.
* Detailed frontend breakdown in **[Frontend Architecture](Frontend-Architecture)**.
* WebSocket details in **[Real-Time & WebSockets](Real-Time-&-WebSockets)**.
