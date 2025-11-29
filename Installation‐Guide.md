# Installation Guide

Complete guide for setting up StockApp on your local machine or with Docker.

## Prerequisites

### Local Development (Without Docker)
- Python 3.13+
- Node.js 18+
- npm or yarn
- uv (Python package manager)

### Docker Development
- Docker Desktop or Docker Engine
- Docker Compose

## Local Development Setup

### Step 1: Clone Repository
```bash
git clone <your-repository-url>
cd stocks
```

### Step 2: Install Python Dependencies
```bash
# Install uv if not already installed
pip install uv

# Install project dependencies
uv sync
```

### Step 3: Install Frontend Dependencies
```bash
cd frontend
npm install
cd ..
```

### Step 4: Configure Environment
```bash
# Copy environment file
cp env.example .env

# Edit .env with your settings (optional for development)
```

### Step 5: Database Setup

**Option A: SQLite (Default)**
- No additional setup needed, works out of the box

**Option B: PostgreSQL**
```bash
# macOS
brew install postgresql
brew services start postgresql

# Ubuntu/Debian
sudo apt-get install postgresql postgresql-contrib
sudo systemctl start postgresql

# Create database
sudo -u postgres psql
CREATE DATABASE stocks_dev;
CREATE USER stocks_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE stocks_dev TO stocks_user;
\q
```

### Step 6: Run Migrations
```bash
export DJANGO_SETTINGS_MODULE=config.settings.development
uv run python manage.py migrate
uv run python manage.py createsuperuser
```

### Step 7: Start Development Servers

**Backend:**
```bash
uv run python manage.py runserver 0.0.0.0:8080
```

**Frontend (new terminal):**
```bash
cd frontend
npm run dev
```

### Step 8: Access Application
- Frontend: http://localhost:3000
- Backend API: http://localhost:8080
- Admin Panel: http://localhost:8080/admin/

## Docker Development Setup

### Step 1: Clone and Configure
```bash
git clone <your-repository-url>
cd stocks
cp env.example env.development
```

### Step 2: Start Services
```bash
chmod +x scripts/docker-dev.sh
./scripts/docker-dev.sh up
```

### Step 3: Create Superuser
```bash
./scripts/docker-dev.sh createsuperuser
```

### Step 4: Start Frontend (Local)
```bash
cd frontend
npm install
npm run dev
```

### Step 5: Access Services
- Frontend: http://localhost:3000
- Backend: http://localhost:8080
- PostgreSQL: localhost:5432
- Redis: localhost:6379
- MailHog: http://localhost:8025
- pgAdmin: http://localhost:5050

## Verification

After installation, verify everything works:

```bash
# Check backend
curl http://localhost:8080/api/v1/stocks/stocks/

# Check frontend
open http://localhost:3000
```

## Next Steps

1. Populate stock database: `python manage.py populate_real_stocks --popular`
2. Sync historical data: `python manage.py sync_historical_data --period 1y`
3. Set up background jobs: See [Background Jobs](Background-Jobs) wiki