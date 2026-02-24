# rlmupgradesdontgetconfusedplez — ClaudeBox Dashboard with RLM Integration and AI-Powered Project Management

## Tech Stack

- **Python (65%)** — Backend API servers, automation scripts, DevContainer orchestration
- **Shell Script (15%)** — Docker container lifecycle management, service initialization
- **JavaScript (10%)** — Frontend dashboard UI
- **HTML/CSS (5%)** — Single-page application interface
- **JSON/YAML (5%)** — Configuration files, language definitions, deployment tracking

## Architecture

### Multi-Container DevEnvironment
The project uses a containerized architecture with isolated development environments:

- **Main Development Container** — Primary workspace with Claude Code integration, Pommel semantic search, PostgreSQL database, and Redis cache
- **Dashboard Headless Sub-project** — API-only server for programmatic project management
- **RLM+GLM 4.7 Container** — Isolated environment for Recursive Language Models integration with ZAI's Anthropic-compatible API

### Core Components

**Dashboard API Server** (`server_headless.py`) — REST API providing project management operations including container lifecycle (start/stop), Docker statistics monitoring, Pommel cross-project search, Git operations (status, commit, push, pull, branches, subtrees), and health check endpoints

**Web UI Server** (`server.py`) — Full-featured dashboard with single-page frontend interface for interactive project management

**Pommel Semantic Search** — Code search engine using Ollama embeddings (nomic-embed-text) supporting 13 programming languages with isolated containers per project

**DevContainer Configuration** — Multi-language development environment based on Debian 12 (bookworm) with Python 3.13, Node.js 20, Go, and Rust support

### Network Architecture
- Shared Docker network (`claudebox-shared`) for cross-container communication
- Project-isolated network (`claudebox-rlmupgradesdontgetconfusedplez-net`) for security
- Internal Pommel port (7420) with unique external ports (7421-7434) for host access

### Security Layer
- GitHub OAuth authentication for git operations
- git-crypt encryption for sensitive files
- Pre-commit hooks for secret scanning
- Pommel access controls to prevent cross-project context contamination

## Key Features

- **RLM Integration** — Complete Recursive Language Models framework from alexzhang13/rlm combined with GLM 4.7 via ZAI's Anthropic-compatible API in an isolated container environment
- **Project Management API** — Start/stop containers, launch Claude Code sessions, monitor Docker statistics
- **Cross-Project Semantic Search** — Pommel integration enables code discovery across multiple ClaudeBox projects
- **Git Operations** — Status, commit, push, pull, branch management, and subtree operations via dashboard
- **Multi-Language Support** — Pommel indexing for Python, JavaScript, TypeScript, Go, Rust, Java, C#, Kotlin, Swift, Dart, Elixir, PHP, and Solidity
- **Headless Mode** — API-only server variant for test clones without external ports
- **Health Monitoring** — Service availability checks across all containers
- **Credential Management** — Separate credential directory with proper SSH permissions and OAuth fallback

## Development Activity

Recent work focused on infrastructure improvements and developer experience enhancements:

- **Native Claude Code Migration** — Upgraded to native installer with auto-update capability
- **CodePro Quality Tools** — Added ruff and mypy to Dockerfile for code quality enforcement
- **Memory and TDD APIs** — Implemented Memory API for persistent project context and TDD Status Monitor API for test framework detection
- **OAuth Configuration** — Fixed GitHub OAuth integration for seamless git authentication
- **DevContainer Base Updates** — Migrated to Debian bookworm with improved Git credential handling
- **Docker Socket Access** — Enabled direct container management across all services
- **Network Configuration** — Fixed isolated container networking for RLM+GLM 4.7 environment
- **Headless Mode Support** — Added capability for test clones without external port exposure

---

*Auto-generated portfolio view by ClaudeBox*
