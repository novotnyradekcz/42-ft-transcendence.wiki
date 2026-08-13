# 🔐 Authentication & Security

This page provides an exhaustive technical breakdown of the security model, JWT token lifecycle, password hashing, token revocation architecture, and transport-layer security in **`ft_transcendence` (FT_BBS)**.

---

## 🛡️ Security Architecture Summary

```mermaid
flowchart TB
    subgraph Client ["🖥️ Client (Browser / SPA)"]
        TokenStore["In-Memory Auth Tokens\n• Access Token (10 min)\n• Refresh Token (24 hr)"]
    end

    subgraph Edge ["🛡️ Nginx Reverse Proxy"]
        SSL["SSL/TLS Termination\n(Self-signed local / Let's Encrypt prod)"]
    end

    subgraph Backend ["🦀 Actix-web Security Middleware"]
        AuthTransform["SecurityTransform\n(AuthMiddleware)"]
        Argon2["Argon2 Hashing Engine"]
        
        subgraph RevocationLayer ["Dual-Layer Token Blacklist"]
            MemBlacklist["In-Memory RwLock<HashSet<String>>\n(O(1) Fast Lookup)"]
            DbBlacklist["PostgreSQL Table ftt_token_blacklist\n(Persistent Volume)"]
        end
    end

    Client -->|HTTPS / WSS| SSL
    SSL -->|Proxies Requests| AuthTransform
    AuthTransform -->|Verifies Hashes| Argon2
    AuthTransform -->|Checks Revocation| MemBlacklist
    MemBlacklist <-->|Boot Sync & Startup Purge| DbBlacklist
```

---

## 🔑 Authentication Scheme & JWT Lifecycle

The system utilizes stateless **JSON Web Tokens (JWT)** issued by `actix-security` with dual Access/Refresh token rotation.

### 1. Token Parameters
* **Access Tokens**: Short-lived (**10 minutes expiry**). Used to authorize API calls via `Authorization: Bearer <base64(jwt)>`.
* **Refresh Tokens**: Long-lived (**24 hours expiry**). Sent to `POST /users/refresh` to mint a new token pair when access tokens expire.

---

### 2. Refresh Token Rotation (Anti-Replay Security)
To prevent token theft and replay attacks, refresh tokens are **single-use only**:

```mermaid
sequenceDiagram
    autonumber
    participant Client as 🖥️ Client
    participant Server as 🦀 Backend Server
    participant Blacklist as 🚫 Token Blacklist

    Client->>Server: POST /users/refresh (Body: { "refresh_token": "RT_123" })
    Server->>Blacklist: Check if RT_123 is revoked
    Blacklist-->>Server: Not revoked
    Server->>Blacklist: Revoke & Blacklist RT_123 (revoke_refresh_token)
    Server->>Server: Mint New Pair (AT_456, RT_789)
    Server-->>Client: Return HTTP 200 (New Access & Refresh Tokens)

    Note over Client, Server: If an attacker tries to re-use stolen RT_123:
    Client->>Server: POST /users/refresh (Body: { "refresh_token": "RT_123" })
    Server->>Blacklist: Check if RT_123 is revoked
    Blacklist-->>Server: REVOKED!
    Server-->>Client: Return HTTP 401 Unauthorized
```

---

## 🚫 Dual-Layer Token Blacklist Architecture

When a user logs out (`POST /users/logout`) or a refresh token is spent, the token is invalidated immediately across both memory and persistent storage ([session/mod.rs](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/server/src/session/mod.rs)).

### 1. In-Memory HashSet (`RwLock<HashSet<String>>`)
* Provides $O(1)$ constant time lookup during request validation inside `AuthMiddleware::get_user()`.
* Avoids hitting PostgreSQL on every single API request.

### 2. Database Persistence (`ftt_token_blacklist`)
* Prevents security bypasses if the backend server container restarts.
* Stores `(token_key, expires_at)`.

### 3. Server Boot Synchronization & Automated Purging
On backend startup, `load_valid_blacklisted_tokens()` executes automatically:
1. Deletes expired blacklisted tokens (`expires_at <= now()`) from PostgreSQL to prevent database bloat.
2. Loads unexpired blacklisted tokens into the in-memory `HashSet`.

---

## 🔒 Password Security (Argon2)

User passwords are encrypted using **Argon2** via `Argon2PasswordEncoder`:

* **Memory-Hard Design**: Resistant to GPU/ASIC brute-force cracking attacks.
* **No Plain-Text Storage**: Plain-text passwords are never logged, cached, or saved to the database.
* **Verification**: `Argon2PasswordEncoder::matches(raw_password, encoded_hash)` is used for credential checks during login and basic auth handshakes.

---

## ⚡ WebSocket Handshake Security

Because native browser WebSockets cannot send `Authorization` headers during HTTP handshake:

1. Credentials are converted to hex-encoded subprotocols (`auth-<hex_credentials>`) passed in `Sec-WebSocket-Protocol`.
2. Backend decodes the subprotocol and executes `validate_credentials()` ([websocket/mod.rs](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/server/src/websocket/mod.rs)).
3. The socket claims are validated against the in-memory token blacklist before upgrading to WebSocket stream.

---

## 🌐 Transport Layer Security (SSL/TLS)

All client-server traffic is forced over encrypted TLS channels:

* **Local Environment (`ENVIRONMENT=local`)**:
  * Docker entrypoint script (`docker-entrypoint.sh`) generates a self-signed X.509 RSA-2048 SSL certificate on container boot using `openssl`.
* **Production Environment (`ENVIRONMENT=production`)**:
  * Nginx mounts production Let's Encrypt certificates directly from host `/etc/letsencrypt/live/transcendence.spaceorange.eu/`.

---

## 🎯 Next Steps
* Learn about i18n & Accessibility in **[Internationalization & Accessibility](Internationalization-&-Accessibility)**.
* Explore the REST API endpoints in **[Public REST API Reference](Public-REST-API-Reference)**.
* Check out the 42 requirements in **[42 Module Compliance Matrix](42-Module-Compliance-Matrix)**.
