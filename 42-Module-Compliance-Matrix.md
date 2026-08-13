# 📋 42 Module Compliance Matrix

This document provides the formal **42 Curriculum Module Compliance Matrix** for **`ft_transcendence` (FT_BBS)**, outlining the Major and Minor modules selected, implementation justifications, points tally, and team member responsibilities.

---

## 📑 Module Breakdown & Justifications

### 🌐 1. Web Modules

| Module Name | Type | Justification & Implementation Details | Team Member(s) |
| :--- | :--- | :--- | :--- |
| **Framework for Frontend & Backend** | **Major** | **Frontend**: React 19 + Vite + TypeScript Single Page Application.<br>**Backend**: Rust Actix-web 4 asynchronous web server. | `nspalevi`<br>`voparkan` |
| **Real-Time WebSockets Engine** | **Major** | Implemented using `actix-ws` on the backend and custom `useWebSocket` hook on the client. Manages live presence notifications (`/api/status`) and real-time multiplayer 60 FPS ASCII game frame streaming (`/api/games/play`). | `rnovotny` |
| **User Interaction & Social System** | **Major** | Includes a full Direct Mail messaging system, User Profile page, and Friends list management with real-time online status indicators. | `nspalevi` |
| **Public Secured REST API** | **Major** | Public REST API exposing 10+ endpoints across `/users`, `/games`, `/discussions`, and `/mail`, secured via JWT tokens, subprotocol auth, and strict JSON response formatting. | `nspalevi`<br>`voparkan` |
| **Database ORM Integration** | **Minor** | Uses **Diesel ORM 2.2.0** with PostgreSQL 17, type-safe query builders, model schemas, and embedded database migrations (`diesel_migrations`). | `voparkan` |

---

### 🌐 2. Accessibility & Internationalization Modules

| Module Name | Type | Justification & Implementation Details | Team Member(s) |
| :--- | :--- | :--- | :--- |
| **Accessibility Compliance (WCAG 2.1 AA)** | **Major** | Full WCAG 2.1 AA compliance featuring 100% keyboard navigation, focus trap protection, screen-reader ARIA live regions (`aria-live="polite"`), and high-contrast CRT green/amber terminal themes. | `nspalevi` |
| **Multi-Language Support (i18n)** | **Minor** | Client-side internationalization system supporting **3 complete languages**: English (`en`), Czech (`cs`), and Slovenian (`sl`), with live terminal switching (`lang cs`) and persistent `localStorage` saving. | `nspalevi` |

---

### 🔐 3. User Management Modules

| Module Name | Type | Justification & Implementation Details | Team Member(s) |
| :--- | :--- | :--- | :--- |
| **Standard User & Profile Management** | **Major** | Account registration, profile bio editing, avatar upload handling, and friends management. | `nspalevi` |
| **Game Statistics & Match History** | **Minor** | Database table `ftt_game_history` tracking 1v1 match results, win/loss ratios, player performance metrics, and a Top 10 global leaderboard. | `rnovotny` |
| **Remote OAuth 2.0 Authentication** | **Minor** | Single Sign-On (SSO) login integration supporting 42 Intra, GitHub, and Google OAuth 2.0 flows. | `rludvik` |

---

### 🎮 4. Gaming Modules

| Module Name | Type | Justification & Implementation Details | Team Member(s) |
| :--- | :--- | :--- | :--- |
| **Web-Based Real-Time Multiplayer Game** | **Major** | Interactive 40x20 ASCII terminal gaming engine powered by **Wasmoon (Lua 5.4 in WebAssembly)** on the client and WebSocket room relay on the Rust backend. | `rnovotny` |
| **Game customization** | **Minor** | Ability to upload custom Lua scripts which are compiled into WebAssemby and executed in a safe sandbox environment. | `rnovotny` |

---

## 👥 Individual Team Member Matrix

| Team Member | Login | Primary Role | Assigned Modules & Components |
| :--- | :--- | :--- | :--- |
| **Radim Ludvík** | `rludvik` | Developer | OAuth 2.0, QA & Testing, Documentation |
| **Radek Novotný** | `rnovotny` | Product Owner & Developer | Project Backlog, Wasmoon Lua WASM Engine, Match History & Leaderboards, WebSockets Protocol |
| **Vojtěch Parkán** | `voparkan` | Technical Lead & Developer | Rust Actix-web Architecture, Diesel ORM & PostgreSQL, JWT & Security Engine, Public API Reference |
| **Nikola Spalević** | `nspalevi` | Project Manager & Developer | Team Management, WCAG 2.1 AA Accessibility, i18n Engine, Social & Mail System, Friends Presence, UI Terminal Styling |

---

## 🎯 Next Steps
* Review setup instructions in **[Installation & Setup](Installation-&-Setup)**.
* Explore the system architecture in **[Architecture Overview](Architecture-Overview)**.
* Check out contribution guidelines in **[Contributing Guide](Contributing-Guide)**.
