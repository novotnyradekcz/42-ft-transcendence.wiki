# ⚡ Quickstart Guide

Get **`ft_transcendence` (FT_BBS)** up and running on your machine in under **2 minutes**.

---

## ⏱️ 3-Step Launch

### 1. Clone & Navigate
Clone the repository and move to the project directory:

```bash
git clone https://github.com/your-org/42-ft-transcendence.git
cd 42-ft-transcendence
```

### 2. Start the Stack
Launch the multi-container stack with a single command:

```bash
make up
```

This compiles the Rust Actix-web server, builds the React 19 frontend, initializes PostgreSQL 17, and provisions Nginx with a self-signed local SSL certificate.

### 3. Open in Browser
Open your browser and navigate to:

👉 **[https://localhost](https://localhost)**

> [!TIP]
> **Bypass SSL Warning**: Because local development uses a self-signed certificate generated on container startup, your browser will display a security warning on first access. Click **Advanced** $\rightarrow$ **Proceed to localhost (unsafe)**.

---

## 🔑 Quick Login with Seeded Accounts

The backend automatically seeds three pre-configured test users on startup:

| Username | Password | Role | Usage |
| :--- | :--- | :--- | :--- |
| **`test`** | `test` | Standard User | Recommended for quick testing of games, chat, and profile features |
| **`admin`** | `admin` | Administrator | For testing administrative actions and system moderation |
| **`guest`** | `guest` | Guest User | Read-only / limited user profile |

---

## 🖥️ Terminal UI Quick Reference

Once logged in, you can interact with the app using mouse clicks or typing commands into the vintage UNIX terminal interface:

| Command | Aliases | Action |
| :--- | :--- | :--- |
| `help` | `?`, `h` | Display all available commands for the current screen |
| `menu` | `home`, `me` | Return to the main BBS menu |
| `games` | `g` | Open the ASCII games section (Multiplayer / AI) |
| `discussions` | `d` | Open public Bulletin Board discussion threads |
| `mail` | `m` | Open personal messages / non-live mail inbox |
| `users` | `u` | Browse registered users list |
| `friends` | `f` | View your friends list & online status |
| `profile` | `p` | View & manage user profile |
| `lang <code>` | `language` | Switch UI language (`en`, `cs`, `es`) |
| `log` | `output` | Toggle the live activity log overlay at the bottom |
| `back` | `b`, `Esc` | Navigate back one level |
| `logout` | `logo` | Sign out of current session |

---

## 🛠️ Essential Developer Commands

Use the project `Makefile` to quickly manage your environment:

```bash
# View live container logs
make logs

# View container status & health checks
make ps

# Stop all running services
make down

# Run full project checks (npm ci, cargo check, eslint, build test)
make full

# Clean all generated files, target build artifacts, and docker volumes
make fclean
```

---

## 🎯 Next Steps
* Learn how the architecture is designed in **[Architecture Overview](Architecture-Overview)**.
* Check out the REST API endpoints in **[Public REST API Reference](Public-REST-API-Reference)**.
* Review the 42 subject requirements matrix in **[42 Module Compliance Matrix](42-Module-Compliance-Matrix)**.
