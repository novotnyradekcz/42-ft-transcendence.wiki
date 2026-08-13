# ⚡ Real-Time & WebSockets

This page documents the real-time messaging architecture, WebSocket authentication handshake, exponential backoff reconnects, and event channels in **`ft_transcendence` (FT_BBS)**.

---

## 🛰️ Architecture Overview

The system uses **Actix-ws** (`actix-ws`) on the Rust backend and custom React hooks (`useWebSocket`) on the frontend to provide low-latency, bidirectional real-time streaming.

```mermaid
sequenceDiagram
    autonumber
    participant Client as 🖥️ React Client (`useWebSocket`)
    participant Nginx as 🛡️ Nginx Proxy
    participant WS as 🦀 Actix WebSocket Service
    participant Registry as 🧠 State Registry (Lobby / Presence)

    Client->>Nginx: GET /api/status (Upgrade: websocket, Sec-WebSocket-Protocol: auth-626561726572...)
    Nginx->>WS: Forward WS Handshake Upgrade
    WS->>WS: Extract & Decode `Sec-WebSocket-Protocol`
    WS->>WS: Validate JWT / Basic Credentials & Token Blacklist
    WS-->>Nginx: HTTP 101 Switching Protocols
    Nginx-->>Client: Connection Established (OPEN)

    loop Event Streaming & Interactive Ticks
        Client->>WS: Send JSON Frame (e.g. `{"type": "MOVE", "dir": "UP"}`)
        WS->>Registry: Mutate Shared State (Player Position / Online Status)
        Registry-->>WS: Broadcast Updated State
        WS-->>Client: Stream Response Frame (e.g. `{"type": "FRAME", ...}`)
    end

    Client->>WS: WS Close / Network Drop
    WS->>Registry: Disconnect Handler (Remove Client, Set Offline)
    Client->>Client: Exponential Backoff Reconnect Triggered
```

---

## 🔐 Subprotocol Authentication Handshake

### The Challenge
The standard HTML5 `WebSocket` browser API does not permit adding custom HTTP headers (such as `Authorization: Bearer <token>`) during the initial HTTP upgrade handshake.

### The Solution: Hex-Encoded Subprotocols
Credentials ride along inside the standard `Sec-WebSocket-Protocol` header formatted as a hex-encoded string:

1. **Frontend ([useWebSocket.ts](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/hooks/useWebSocket.ts))**:
   ```typescript
   // Convert Authorization header ("Bearer <jwt>") into hex subprotocol
   const creds = authHeader(); // e.g. "Bearer eyJhbGci..."
   const hex = Array.from(new TextEncoder().encode(creds))
     .map(b => b.toString(16).padStart(2, "0"))
     .join("");
   
   const ws = new WebSocket(wsUrl, [`auth-${hex}`]);
   ```

2. **Backend Handshake Extraction ([websocket/mod.rs](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/server/src/websocket/mod.rs))**:
   * `extract_auth_from_protocols()` scans the `Sec-WebSocket-Protocol` header for the `auth-<hex>` prefix.
   * Hex bytes are decoded back into the original credential string.
   * `validate_credentials()` verifies the Bearer JWT (or Basic Auth) against the database and checks for revocation in `token_blacklist`.

---

## 🔁 Exponential Backoff & Reconnection Engine

The client uses a custom React hook `useWebSocket` that handles connection drops, unexpected socket teardowns, and automatic retries using **Exponential Backoff**:

```typescript
// Reconnection delay calculation
const delay = Math.min(
  reconnectMaxDelayMs,
  RECONNECT_BASE_DELAY_MS * 2 ** (attemptCount - 1)
);
```

### Reconnection Features
* **Base Delay**: `500ms`
* **Cap**: Configurable `reconnectMaxDelayMs` (default max `10,000ms`).
* **Backoff Reset**: A successful `ws.onopen` event resets the retry counter back to `0`.
* **Clean Teardown**: Component unmounting sets an internal `tornDown` flag to prevent background timers from running after navigation.

---

## 📡 WebSocket Endpoint Channels

### 1. User Online Presence Channel (`/api/status`)
* **Backend Handler**: `status_ws` ([server/src/status/mod.rs](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/server/src/status/mod.rs))
* **Frontend Context**: `StatusProvider` ([frontend/src/context/status/StatusContext.tsx](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/context/status/StatusContext.tsx))
* **Query Parameters**: `?user_id=<user_id>`
* **Responsibilities**:
  * Registers client connection with `StatusRegistry`.
  * Pushes live presence notifications when friends connect, disconnect, or enter games.
  * Periodically heartbeats active connections.

### 2. Real-Time Multiplayer Gaming Channel (`/api/games/play`)
* **Backend Handler**: `play_game_ws` ([server/src/games/mod.rs](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/server/src/games/mod.rs))
* **Frontend Page**: `GamePlayPage` ([frontend/src/pages/GamePlayPage.tsx](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/pages/GamePlayPage.tsx))
* **Query Parameters**: `?user_id=<user_id>&game_id=<game_id>`
* **Responsibilities**:
  * Places players into the in-memory `Lobby` matchmaking queue.
  * Streams real-time game state frames (paddle coordinates, ball velocity, score).
  * Processes key input commands (`UP`, `DOWN`, `PAUSE`).

---

## 🎯 Next Steps
* Learn about the Lua game sandbox in **[Gaming Engine & Wasmoon](Gaming-Engine-&-Wasmoon)**.
* Check out the security details in **[Authentication & Security](Authentication-&-Security)**.
* View REST API reference in **[Public REST API Reference](Public-REST-API-Reference)**.
