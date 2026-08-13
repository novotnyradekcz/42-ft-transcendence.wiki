# 🚀 Installation & Setup

This guide provides step-by-step instructions for installing, configuring, and running **`ft_transcendence` (FT_BBS)** in both local development and production environments.

---

## 📋 Prerequisites

Before running the application, ensure your environment meets the following software requirements:

### Required Software
| Tool | Minimum Version | Purpose |
| :--- | :--- | :--- |
| **Docker** | `20.10+` | Container runtime engine |
| **Docker Compose** | `v2.0+` (or legacy `v1.29+`) | Multi-container orchestration |
| **GNU Make** | `3.81+` | Build & stack management commands |

### Optional Software (for local host development outside Docker)
* **Node.js**: `v24.x` (or `v22.x` LTS)
* **npm**: `v10.x+`
* **Rust**: `v1.95.0` toolchain (`rustup`)
* **PostgreSQL Client**: `v17.x` (`libpq` headers)

---

## ⚙️ Environment Configuration

The application uses environment variables for database connections, authentication secrets, and SSL/TLS configuration.

### 1. Server Environment Setup (`server/.env`)
Copy `server/.env.example` to `server/.env` or configure the following keys:

```ini
# Database Connection URL (used by Actix-web server and Diesel ORM)
DATABASE_URL=database_url_here
DATABASE_PASSWORD=secure_db_password_here

# Secret keys for password hashing & JWT session verification
SECRET_HASH=your_secure_random_secret_hash_string_here
JWT_HASH=your_secure_random_jwt_secret_hash_here
```

### 2. Frontend Environment Setup (`frontend/.env`)
Copy `frontend/.env.example` to `frontend/.env`:

```ini
# Environment mode: "local" (self-signed SSL) or "production" (Let's Encrypt)
ENVIRONMENT=local
```

---

## 🐳 Running with Docker (Recommended)

The entire application stack—Nginx Reverse Proxy, React 19 Frontend, Rust Actix-web Backend, and PostgreSQL 17 Database—can be managed using `make` targets from the project root.

### 1. Launch Local Stack (HTTPS Self-Signed)
Run the following command to build images and launch all containers in detached mode:

```bash
make up
```

*(Equivalent Docker command: `docker compose up --build -d`)*

Nginx will automatically generate a self-signed TLS certificate for local HTTPS serving.

### 2. Access the Application
Once the containers report healthy status:
* **Frontend Web Application (HTTPS)**: [https://localhost](https://localhost)
* **Backend API Server (HTTP)**: [http://localhost:8080](http://localhost:8080)
* **PostgreSQL Database**: `localhost:5432`

> [!NOTE]
> When accessing `https://localhost` in your web browser, you will see a self-signed certificate warning. You can safely accept the risk and proceed to the site during local testing.

---

## 🔑 Default Seeded Test Accounts

Upon backend container startup, database migrations are run automatically and default test accounts are seeded into the database if they do not already exist:

| Username | Password | Access Role | Description |
| :--- | :--- | :--- | :--- |
| `admin` | `admin` | Administrator | Full administrative rights & moderation |
| `test` | `test` | Standard User | Pre-populated user profile for quick testing |
| `guest` | `guest` | Guest User | Read-only / limited privilege test account |

---

## 🛠️ Stack Management Commands

The project includes a helper `Makefile` to simplify common operations:

| Command | Action |
| :--- | :--- |
| `make up` | Builds containers and starts the stack in local HTTPS mode (`-d`) |
| `make up-prod` | Starts the production stack using Let's Encrypt certificates |
| `make down` | Stops and removes all running containers and networks |
| `make logs` | Streams live logs from all containers (`docker compose logs -f`) |
| `make ps` | Displays container status and health check state |
| `make build` | Rebuilds Docker images without starting containers |
| `make full` | Installs frontend dependencies, runs Rust `cargo check`, builds frontend bundle, lints with ESLint, and builds Docker images |
| `make fclean` | Stops stack, removes volumes & orphan containers, deletes `node_modules`, `dist`, and Rust target build artifacts |

---

## 🌐 Production Deployment (Let's Encrypt SSL)

For production deployment on a remote server with a valid domain name (e.g. `transcendence.spaceorange.eu`):

### 1. Issue Let's Encrypt Certificate on Host
Before launching the production stack, obtain an SSL certificate using Certbot:

```bash
sudo certbot certonly --standalone -d transcendence.spaceorange.eu
```

Ensure the certificates are created at `/etc/letsencrypt/live/transcendence.spaceorange.eu/`.

### 2. Update Frontend Environment
Set `ENVIRONMENT=production` in `frontend/.env`:

```ini
ENVIRONMENT=production
```

### 3. Launch Production Stack
Run the production compose target:

```bash
make up-prod
```

*(Equivalent Docker command: `docker compose -f docker-compose.yml -f docker-compose.production.yml up --build -d`)*

In production mode, Nginx uses `nginx.production.conf` and mounts the host `/etc/letsencrypt` directory directly into the Nginx container.

---

## 🧪 Local Host Development (Without Docker)

If you prefer developing natively on your host machine:

### Frontend
```bash
cd frontend

# Install node dependencies
npm ci

# Run development server with Vite (Hot Reload)
npm run dev

# Run frontend tests
npm test
```

### Backend
```bash
cd server

# Verify Rust compilation & dependencies
cargo check

# Run Rust Actix-web server (requires local PostgreSQL instance running)
cargo run
```

---

## ❓ Troubleshooting & Common Issues

### 1. Database Connection Failure on Startup
* **Symptom**: Server container crashes or retries connection.
* **Cause**: PostgreSQL container is still initializing.
* **Solution**: `docker-compose.yml` includes a health check (`pg_isready`). Wait 5–10 seconds or check container status with `make ps`.

### 2. SSL/TLS Browser Certificate Warning
* **Symptom**: Browser flags `https://localhost` as "Not Secure".
* **Cause**: Local development uses self-signed SSL generated by Nginx at startup.
* **Solution**: Click "Advanced" $\rightarrow$ "Proceed to localhost (unsafe)".

### 3. Port Conflicts (`80`, `443`, `8080`, `5432`)
* **Symptom**: Error stating `bind: address already in use`.
* **Solution**: Ensure no local Nginx, Apache, PostgreSQL, or web servers are occupying ports `80`, `443`, `8080`, or `5432`.
