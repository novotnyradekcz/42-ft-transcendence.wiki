# 📟 Welcome to the FT_BBS (ft_transcendence) Wiki

> **FT_BBS (Forty-Two Bulletin Board System)** is a full-stack social gaming platform inspired by the classic Bulletin Board Systems of the 1980s. Built for the 42 curriculum, it features a retro UNIX terminal interface, real-time multiplayer ASCII gaming powered by WebSockets and Lua/WASM, direct messaging, user discussions, OAuth2/2FA authentication, and full WCAG 2.1 AA accessibility compliance.

---

## 🗺️ Wiki Navigation

Welcome to the official technical documentation and developer wiki for **`ft_transcendence`**. Use the links below to navigate through the wiki pages:

### 🚀 Getting Started
* **[Installation & Setup](Installation-&-Setup)** — Prerequisites, Docker Compose execution, environment variables, local HTTPS setup, and seeded test accounts.
* **[Quickstart Guide](Quickstart-Guide)** — Rapid developer setup, building, and basic troubleshooting commands (`make up`, `make full`, `make fclean`).

### 🏗️ Architecture & Core Engine
* **[Architecture Overview](Architecture-Overview)** — System architecture, container topology, Nginx reverse proxy, and data flow.
* **[Backend Architecture](Backend-Architecture)** — Rust Actix-web server structure, routing layer, Diesel ORM, PostgreSQL schema, and security middleware.
* **[Frontend Architecture](Frontend-Architecture)** — React 19 + TypeScript frontend, custom UNIX terminal engine, router setup, and component hierarchy.
* **[Real-Time & WebSockets](Real-Time-&-WebSockets)** — Actix-ws implementation, event broadcasting, connection state handling, and online user status tracking.

### 🎮 Gaming & AI Systems
* **[Gaming Engine & Wasmoon](Gaming-Engine-&-Wasmoon)** — ASCII game engine architecture, Wasmoon (Lua in WASM) execution sandbox, and game state sync.
* **[AI Opponent Implementation](AI-Opponent-Implementation)** — Heuristic algorithm, simulation of human-like behavior, and difficulty level configurations.
* **[Leaderboards & Match History](Leaderboards-&-Match-History)** — Match tracking, player progression, achievements system, and global leaderboards.

### 🔐 Security & Features
* **[Authentication & Security](Authentication-&-Security)** — Session management, JWT integration, Argon2 password hashing, OAuth 2.0 (42, GitHub, Google), and 2FA (TOTP).
* **[Discussions & Messaging](Discussions-&-Messaging)** — Public Bulletin Board discussions, direct messaging system, and real-time notification engine.
* **[Internationalization & Accessibility](Internationalization-&-Accessibility)** — Multi-language engine (3 languages switcher) and WCAG 2.1 AA accessibility implementation.

### 🛠️ Developer & API Reference
* **[Public REST API Reference](Public-REST-API-Reference)** — Public API key authorization, rate limiting, request/response models, and endpoint catalog (`/api/*`).
* **[42 Module Compliance Matrix](42-Module-Compliance-Matrix)** — Complete breakdown of Major/Minor modules, point calculations, implementation justifications, and team member matrix.
* **[Contributing & Development Workflow](Contributing-Guide)** — Development guidelines, linting with ESLint/Clippy, testing with Vitest/Cargo, and PR workflow.

---

## ⚡ Tech Stack At a Glance

| Layer | Technology | Key Capabilities & Libraries |
| :--- | :--- | :--- |
| **Frontend** | **React 19 + TypeScript** | Vite, React Router DOM v7, Wasmoon (Lua WASM runtime), Custom Terminal UI |
| **Backend** | **Rust** | Actix-web 4, Actix-ws (WebSockets), `actix-security` (Argon2, JWT), OpenSSL, Serde |
| **Database** | **PostgreSQL 17** | Diesel ORM, Diesel Migrations, connection pooling, automated migrations |
| **Proxy / Web Server** | **Nginx** | Reverse proxy, SSL/TLS termination (Self-signed local / Let's Encrypt prod) |
| **DevOps / Container** | **Docker & Docker Compose** | Multi-stage Docker builds, Makefile orchestration, volume persistence |

---

## 🚀 Quick Execution

Run the complete stack locally with a single command from the project root:

```bash
# Launch stack in background (Local HTTPS)
make up
```

### Stack Endpoints
- **Frontend App**: [https://localhost](https://localhost)
- **Backend API**: [http://localhost:8080](http://localhost:8080)

### Default Seeded Accounts
On startup, the system seeds the following test accounts:
| Username | Password | Role |
| :--- | :--- | :--- |
| `admin` | `admin` | Administrator |
| `test` | `test` | Standard User |
| `guest` | `guest` | Guest User |

---

## 👥 Team Information

| Member | Login | Role & Responsibilities |
| :--- | :--- | :--- |
| **Radim Ludvík** | `rludvik` | Developer — Core Engineering, QA & Testing, Documentation |
| **Radek Novotný** | `rnovotny` | Product Owner, Developer — PRD, Backlog, Core Backend & Features |
| **Vojtěch Parkán** | `voparkan` | Technical Lead, Developer — Architecture, Technical Specifications, Core Engineering |
| **Nikola Spalević** | `nspalevi` | Project Manager, Developer — Project Management, Deadlines, Full-Stack |

---

## 📄 License & Credits

Created as part of the **42 Curriculum**. Inspired by 1980s Bulletin Board Systems and vintage UNIX terminals.
