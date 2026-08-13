# 🎨 Frontend Architecture

This document details the **`ft_transcendence` (FT_BBS)** client-side architecture built with **React 19**, **TypeScript**, **Vite**, and **Wasmoon (Lua WebAssembly)**.

---

## 🛠️ Technology Stack

| Library / Tool | Version | Purpose |
| :--- | :--- | :--- |
| **React** | `19.2.6` | Component-based UI library |
| **TypeScript** | `6.0.2` | Static type checking and interface contracts |
| **Vite** | `8.0.12` | Next-generation frontend bundler & dev server |
| **React Router DOM** | `7.11.0` | Client-side routing and URL state management |
| **Wasmoon** | `1.16.0` | Lua 5.4 runtime running in WebAssembly (`glue.wasm`) |
| **Vitest** | `3.0.0` | Unit & hook testing engine |

---

## 📂 Source Code Layout (`frontend/src`)

```text
frontend/src/
├── main.tsx                  # Root entrypoint & Context Provider hierarchy
├── App.tsx                   # Thin wrapper mounting the main Terminal UI
├── router.ts                 # Page routes, path mapping, and parent/child navigation tree
├── commands.ts               # Terminal CLI command definitions, aliases, and page permissions
├── api.ts                    # Centralized HTTP client, JWT header injection, token refresh
├── terminalTypes.ts          # Terminal state types and command definitions
├── types.ts                  # Domain models (User, Game, Discussion, Mail)
├── index.css                 # Vintage BBS CSS design system (tokens, green/amber CRT theme)
├── context/                  # React Context state layers
│   ├── session/              # User authentication, JWT tokens, login/logout context
│   ├── status/               # Real-time user online presence WebSocket context
│   ├── data/                 # Data caching & state store (users, mail, games, discussions)
│   ├── language/             # Internationalization (i18n) switcher (EN, CS, ES)
│   └── terminal/             # Terminal command execution log, history & prompt state
├── pages/                    # Terminal page view renderers
│   ├── WelcomePage.tsx       # Landing page (Guests / Logged out)
│   ├── HomePage.tsx          # Main BBS BBS menu
│   ├── GamesPage.tsx         # Games catalog & selection
│   ├── GamePlayPage.tsx      # Real-time ASCII game canvas & WebSocket handler
│   ├── DiscussionsPage.tsx   # Public Bulletin Board threads
│   ├── MailPage.tsx          # Personal messaging inbox
│   ├── UsersPage.tsx         # User directory
│   ├── ProfilePage.tsx       # Current user profile management
│   └── FriendsPage.tsx       # Friends list & real-time online status
├── components/               # Modular UI components
│   ├── Terminal.tsx          # Main vintage terminal shell interface
│   ├── TerminalSection.tsx   # Structured terminal UI panel wrapper
│   ├── UserDetail.tsx        # User profile summary view
│   └── AuthPrompt.tsx        # Command-line login/register flow modal
└── hooks/                    # Custom React hooks
    └── useWebSocket.ts       # Reusable WebSocket connection management hook
```

---

## 🏗️ State Architecture & Context Provider Hierarchy

The frontend architecture uses a strict, layered Context Provider chain in `main.tsx`. Dependencies flow downward:

```mermaid
graph TD
    Root["createRoot(document.getElementById('root'))"]
    Lang["🌐 LanguageProvider\n(i18n System: EN, CS, ES)"]
    Router["🚦 BrowserRouter\n(URL Routing)"]
    Session["🔑 SessionProvider\n(JWT Tokens & User Credentials)"]
    Status["⚡ StatusProvider\n(Real-Time Online Presence WS)"]
    Data["📦 DataProvider\n(Users, Games, Discussions, Mail Store)"]
    TerminalContext["📟 TerminalProvider\n(Command Engine, Logs, Prompt History)"]
    App["💻 App Component"]
    TerminalUI["📺 Terminal UI Component"]

    Root --> Lang
    Lang --> Router
    Router --> Session
    Session --> Status
    Status --> Data
    Data --> TerminalContext
    TerminalContext --> App
    App --> TerminalUI
```

### Context Layer Responsibilities
1. **`LanguageProvider`**: Manages active language state (`en`, `cs`, `es`) and provides translation dictionaries.
2. **`SessionProvider`**: Holds authenticated user session details, JWT access/refresh tokens, and token refresh scheduling.
3. **`StatusProvider`**: Establishes `/api/status` WebSocket connection to track online users in real-time.
4. **`DataProvider`**: Fetches, caches, and updates backend entities (discussions, mail, game lists).
5. **`TerminalProvider`**: Controls terminal history, prompt input buffer, current page route, and command execution pipeline.

---

## 🖥️ Terminal Shell Engine & Page Routing

The user interface operates as an interactive UNIX terminal shell. Page navigation operates via a dual system: standard URL routes and a hierarchical breadcrumb navigation tree (`PAGE_PARENTS`).

```mermaid
flowchart TD
    WelcomePage["Welcome Page (/)"]
    HomePage["BBS Main Menu (/menu)"]
    
    subgraph SubPages ["Section Pages"]
        GamesPage["Games List (/games/show)"]
        GamePlayPage["Game Play (/games/play)"]
        DiscussionsPage["Discussions (/discussions/show)"]
        MailPage["Mail (/mail/show)"]
        UsersPage["Users Directory (/users/show)"]
        ProfilePage["My Profile (/users/me)"]
        FriendsPage["Friends List (/friends/show)"]
    end

    WelcomePage -->|login / register| HomePage
    HomePage -->|games| GamesPage
    GamesPage -->|enter <id>| GamePlayPage
    HomePage -->|discussions| DiscussionsPage
    HomePage -->|mail| MailPage
    HomePage -->|users| UsersPage
    HomePage -->|profile| ProfilePage
    HomePage -->|friends| FriendsPage

    GamePlayPage -->|back / Esc| GamesPage
    GamesPage -->|back / Esc| HomePage
    DiscussionsPage -->|back / Esc| HomePage
    MailPage -->|back / Esc| HomePage
    UsersPage -->|back / Esc| HomePage
    ProfilePage -->|back / Esc| HomePage
    FriendsPage -->|back / Esc| HomePage
```

### Command Execution Pipeline
When a user submits a command into the terminal prompt:
1. Input is parsed into command name and arguments (`parseCommand` in [commands.ts](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/commands.ts)).
2. Command is checked against `getAvailableCommands(activePage, isLoggedIn)` to enforce page-level permissions.
3. Aliases are resolved (e.g. `g` $\rightarrow$ `games`, `d` $\rightarrow$ `discussions`, `b` $\rightarrow$ `back`).
4. Handler updates state or triggers navigation via `parentPath()`.

---

## 🌙 Wasmoon Lua WASM Engine

The frontend integrates **Wasmoon** (`wasmoon`), allowing Lua 5.4 code to run directly inside WebAssembly within the browser.

```mermaid
sequenceDiagram
    participant UI as 🎮 GamePlayPage
    participant Wasmoon as 🌙 Wasmoon Engine (WASM)
    participant Glue as 🧩 glue.wasm
    participant WS as ⚡ Actix WS Server

    UI->>Wasmoon: Initialize Lua State with glue.wasm
    UI->>Wasmoon: Load ASCII Game Lua Script
    
    loop Game Render Loop
        WS-->>UI: Receive Server Game Frame / State
        UI->>Wasmoon: Pass Game Variables & Inputs to Lua Engine
        Wasmoon->>Glue: Execute Lua 5.4 Bytecode inside WASM
        Wasmoon-->>UI: Return Rendered ASCII Frame Matrix
        UI->>UI: Draw ASCII Frame to CRT Terminal Display
    end
```

During build, Vite copies `glue.wasm` to the public directory:
```bash
cp -f node_modules/wasmoon/dist/glue.wasm public/glue.wasm
```

---

## ♿ Accessibility (WCAG 2.1 AA) & Internationalization (i18n)

### WCAG 2.1 AA Compliance
* **Keyboard Focus Management**: Automatic focus restoration to terminal input line, preventing focus traps.
* **Screen Reader Accessibility**: ARIA live regions (`aria-live="polite"`) announce output updates when commands execute.
* **High Contrast Theme**: High contrast amber/green text options meeting WCAG contrast ratios.

### Internationalization (i18n)
* Supports 3 complete language packs: **English (`en`)**, **Czech (`cs`)**, **Slovenian (`sl`)**.
* Switched dynamically via terminal command (`lang cs`) or UI menu.

---

## 🎯 Next Steps
* Learn about WebSockets in **[Real-Time & WebSockets](Real-Time-&-WebSockets)**.
* Learn about the Lua game sandbox in **[Gaming Engine & Wasmoon](Gaming-Engine-&-Wasmoon)**.
* View REST API reference in **[Public REST API Reference](Public-REST-API-Reference)**.
