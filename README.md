# Python Development Standards Template

A comprehensive Python development template with modern tooling, security best practices, and standardized workflows. This template provides everything you need to quickly bootstrap professional Python projects.

## 🚀 Features

- **UV Package Manager** - 3-5x faster than pip/poetry
- **Python 3.12** - Latest stable version with exact pinning
- **Modern Code Quality** - Ruff, Pyright, Bandit, Safety
- **Comprehensive Testing** - pytest with coverage and async support
- **SOPS Encryption** - Secure environment variable management
- **Pre-commit Hooks** - Automated quality checks
- **Comprehensive Makefile** - 25+ development commands
- **Flexible Dependencies** - Optional groups for web, database, HTTP
- **Documentation Ready** - Sphinx setup included

## 🎯 Quick Start

### Prerequisites

- Python 3.12.10 (exact version)
- [UV Package Manager](https://docs.astral.sh/uv/getting-started/installation/)
- [Make](https://www.gnu.org/software/make/#download) (optional, but recommended)

### Create New Project

1. **Use this template:**
   ```bash
   # Clone this template
   git clone https://github.com/Rizz-Buzz/python-dev-standards.git my-new-project
   cd my-new-project
   
   # Remove git history to start fresh
   rm -rf .git
   git init
   ```

2. **Customize for your project:**
   ```bash
   # Update pyproject.toml
   # - Change name from "python-dev-standards" to your project name
   # - Update description
   # - Uncomment dependencies you need (web, database, etc.)
   
   # Update README.md with your project details
   ```

3. **Install UV** (if not already installed):
   ```bash
   make install-uv
   # or manually:
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

4. **Complete project setup:**
   ```bash
   make setup
   ```
   This will:
   - Create a virtual environment with UV
   - Install all dependencies
   - Set up pre-commit hooks

5. **Activate the virtual environment:**
   ```bash
   source .venv/bin/activate
   ```

6. **Set up environment variables:**
   ```bash
   # Copy example environment file
   cp env.example .env
   # Edit .env with your actual values
   ```
   
   **For team members with SOPS access:**
   ```bash
   make decrypt  # Decrypt .env.sops to .env
   ```

7. **Start developing:**
   ```bash
   # For web projects (after uncommenting web dependencies):
   # make dev
   
   # For other projects:
   make test     # Run tests
   make lint     # Check code quality
   ```

## 🧰 Development with UV

### Package Management

**Add dependencies:**
```bash
make add PACKAGE=package-name           # Runtime dependency
make add-dev PACKAGE=package-name       # Development dependency
```

**Use optional dependency groups:**
```bash
uv add --group web fastapi uvicorn      # Web development
uv add --group database sqlalchemy      # Database support
uv add --group http httpx requests      # HTTP clients
```

**Sync dependencies:**
```bash
make sync  # Update lock file and install dependencies
```

### Development Commands

**Code quality:**
```bash
make lint             # Linting
make format           # Code formatting
make type-check       # Type checking
make security         # Security analysis
make pre-commit       # All checks
```

**Testing:**
```bash
make test             # All tests
make test-unit        # Unit tests only
make test-integration # Integration tests only
make test-watch       # Watch mode
```

**Cleanup:**
```bash
make clean            # Clean build artifacts
make clean-all        # Clean everything including venv
```

## 📁 Project Structure

```
your-project/
├── src/                 # Source code
│   ├── __init__.py
│   ├── core/            # Core functionality
│   ├── models/          # Data models
│   ├── services/        # Business logic
│   └── utils/           # Utilities
├── tests/               # Tests
│   ├── unit/            # Unit tests
│   └── integration/     # Integration tests
├── docs/                # Documentation
├── scripts/             # Utility scripts
├── migrations/          # Database migrations (if using databases)
├── pyproject.toml       # Project configuration
├── Makefile             # Development commands
├── env.example          # Environment template
├── .sops.yaml           # SOPS configuration
└── README.md            # Project documentation
```

## 🔧 Customization

### For Web APIs
Uncomment in `pyproject.toml`:
```toml
dependencies = [
    "fastapi>=0.104.0",
    "uvicorn[standard]>=0.24.0",
    # ... other web dependencies
]

[tool.poe.tasks]
dev = { cmd = "uvicorn src.main:app --reload --host 0.0.0.0 --port 8000" }
```

### For Database Projects
Uncomment in `pyproject.toml`:
```toml
dependencies = [
    "sqlalchemy>=2.0.0",
    "alembic>=1.13.0",
    "psycopg2-binary>=2.9.7",
    # ... other database dependencies
]

[tool.poe.tasks]
migrate = { cmd = "alembic upgrade head" }
migrate-create = { cmd = "alembic revision --autogenerate -m" }
```

### For CLI Applications
Add to `pyproject.toml`:
```toml
dependencies = [
    "click>=8.1.0",
    "typer>=0.9.0",  # Alternative to click
]

[project.scripts]
my-cli = "src.cli:main"
```

## 🔒 SOPS Encryption (Recommended)

This template uses [SOPS (Secrets OPerationS)](https://github.com/mozilla/sops) with [Age](https://github.com/FiloSottile/age) encryption for secure environment variable management.

### For New Developers:

1. **Install SOPS and Age:**
   ```bash
   make install-sops
   ```

2. **Generate and initialize your Age key:**
   ```bash
   make init-key
   source ~/.zshrc  # or source ~/.bashrc for bash users
   ```
   This will generate your Age key pair and configure your shell. Your public key will be displayed - **share it with your team lead**.

3. **Team lead adds your key:**
   ```bash
   make add-recipient KEY=<your-public-key>
   ```

4. **Re-encrypt with all keys (after your key is added):**
   ```bash
   make encrypt
   ```

5. **Decrypt secrets for development:**
   ```bash
   make decrypt
   ```

#### Team Members with Access:

**⚠️ CUSTOMIZE FOR YOUR TEAM**: Replace this section with your actual team members.

**For Rizz-Buzz developers**: See [secure-secrets-example](https://github.com/Rizz-Buzz/secure-secrets-example) repo for current team member public keys and detailed SOPS setup instructions.

Example format:
- John Doe (john.doe@yourcompany.com): `age1abc123...`
- Jane Smith (jane.smith@yourcompany.com): `age1def456...`
- CI/CD Pipeline: `age1xyz789...`

#### Managing Team Access:
**Add new team member:**
```bash
make add-recipient KEY=age1abc123...
```

**Remove team member access:**
1. Delete their public key from `.sops.yaml`
2. Re-encrypt secrets: `make encrypt`
3. Commit the updated `.sops.yaml` and `.env.sops`

**View current team members:**
```bash
cat .sops.yaml  # Shows all authorized public keys
```


#### Managing Team Access:

**Add new team member:**
```bash
make add-recipient KEY=age1abc123...
```

**Remove team member access:**
1. Delete their public key from `.sops.yaml`
2. Re-encrypt secrets: `make encrypt`
3. Commit the updated `.sops.yaml` and `.env.sops`

**View current team members:**
```bash
cat .sops.yaml  # Shows all authorized public keys
```