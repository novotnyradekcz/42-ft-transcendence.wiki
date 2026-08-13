# 🤝 Contributing & Development Workflow

This document outlines the development guidelines, code standards, testing practices, and Git workflow for **`ft_transcendence` (FT_BBS)**.

---

## 🛠️ Local Development & Quick Execution

```bash
# Clone the repository
git clone https://github.com/your-org/42-ft-transcendence.git
cd 42-ft-transcendence

# Run full project compilation, type check, linting, and docker build
make full

# Start the stack locally (HTTPS)
make up
```

---

## 🧪 Testing & Code Quality Standards

Before submitting a Pull Request, verify that all automated checks pass cleanly.

### 1. Frontend Checks (React / TypeScript)
```bash
cd frontend

# Run ESLint linter
npm run lint

# Run Vitest test suite
npm test
```

### 2. Backend Checks (Rust / Cargo)
```bash
cd server

# Verify compilation & strict type checks
cargo check

# Run Cargo Clippy linter
cargo clippy --all-targets --all-features
```

---

## 🌿 Git Branching Strategy & PR Workflow

1. **Main Branch (`master`)**: Production-ready, stable codebase.
2. **Feature Branches (`feature/<feature-name>`)**: All new features or refactors must be developed in dedicated feature branches (e.g. `feature/game-statistics`, `feature/online-status`).
3. **Pull Requests**:
   * Open a PR targeting `master`.
   * Ensure code builds cleanly without warnings (`make full`).
   * Require review and approval from team members before merging.
