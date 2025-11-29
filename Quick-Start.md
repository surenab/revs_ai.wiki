# Quick Start Guide

Get StockApp up and running in 5 minutes! This guide covers the fastest path to a working application.

## Prerequisites Check

Before starting, ensure you have:
- **Python 3.13+** - `python --version`
- **Node.js 18+** - `node --version`
- **npm** - `npm --version`
- **Docker** (optional) - `docker --version`

Don't have them? See [Installation Guide](Installation-Guide) for setup instructions.

---

## 🚀 Option 1: Local Development (Fastest)

### Step 1: Clone & Install

```bash
# Clone repository
git clone <your-repository-url>
cd stocks

# Install Python dependencies
pip install uv
uv sync

# Install frontend dependencies
cd frontend
npm install
cd ..
```

### Step 2: Setup Database

```bash
# Run migrations (SQLite is default - no setup needed!)
uv run python manage.py migrate

# Create admin user
uv run python manage.py createsuperuser
# Enter email and password when prompted
```

### Step 3: Start Servers

**Terminal 1 - Backend:**
```bash
uv run python manage.py runserver 0.0.0.0:8080
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

### Step 4: Access Application

- ✅ **Frontend**: http://localhost:3000
- ✅ **Backend API**: http://localhost:8080
- ✅ **Admin Panel**: http://localhost:8080/admin/

**Login with your superuser credentials!**

---

## 🐳 Option 2: Docker Development (Recommended)

### Step 1: Clone & Configure

```bash
# Clone repository
git clone <your-repository-url>
cd stocks

# Copy environment file
cp env.example env.development
```

### Step 2: Start Backend Services

```bash
# Make script executable
chmod +x scripts/docker-dev.sh

# Start all backend services
./scripts/docker-dev.sh up
```

This starts:
- ✅ PostgreSQL database
- ✅ Redis cache
- ✅ Django backend
- ✅ MailHog (email testing)
- ✅ pgAdmin (database management)

### Step 3: Create Admin User

```bash
./scripts/docker-dev.sh createsuperuser
```

### Step 4: Start Frontend

**New Terminal:**
```bash
cd frontend
npm install
npm run dev
```

### Step 5: Access Application

- ✅ **Frontend**: http://localhost:3000
- ✅ **Backend**: http://localhost:8080
- ✅ **Admin**: http://localhost:8080/admin/
- ✅ **pgAdmin**: http://localhost:5050 (admin@stocks.com / admin)
- ✅ **MailHog**: http://localhost:8025

---

## 📊 Populate Stock Data (Optional but Recommended)

Once your app is running, add some stock data:

```bash
# Add popular stocks (~500 stocks)
uv run python manage.py populate_real_stocks --popular

# Sync historical data (last 1 year)
uv run python manage.py sync_historical_data --period 1y

# Sync current day intraday data
uv run python manage.py sync_daily_intraday --interval 5m
```

**Docker users:**
```bash
./scripts/docker-dev.sh manage populate_real_stocks --popular
./scripts/docker-dev.sh manage sync_historical_data --period 1y
./scripts/docker-dev.sh manage sync_daily_intraday
```

> ⏱️ **Note**: Data sync may take 10-30 minutes depending on number of stocks.

---

## ✅ Verify Installation

### Test Backend API

```bash
# Should return stock list (empty if no data yet)
curl http://localhost:8080/api/v1/stocks/stocks/
```

### Test Frontend

1. Open http://localhost:3000
2. Click "Register" to create an account
3. Or login with your superuser credentials
4. Navigate to Dashboard

### Test Admin Panel

1. Open http://localhost:8080/admin/
2. Login with superuser credentials
3. You should see Django admin interface

---

## 🎯 Next Steps

Now that you're up and running:

1. **Explore the Frontend**
   - Browse stocks page
   - Create a watchlist
   - View portfolio

2. **Add Stock Data**
   - Run populate commands (see above)
   - Set up background jobs for automatic updates

3. **Read Documentation**
   - [API Documentation](API-Documentation) - Learn all endpoints
   - [Management Commands](Management-Commands) - Stock data management
   - [Background Jobs](Background-Jobs) - Automated data sync

4. **Customize**
   - Update settings in `.env` or `env.development`
   - Configure trading preferences
   - Set up email notifications

---

## 🆘 Troubleshooting

### Port Already in Use

```bash
# Find process using port 8080
lsof -i :8080

# Kill it or use different port
python manage.py runserver 8001
```

### Database Errors

```bash
# Reset database (development only!)
rm db.sqlite3
uv run python manage.py migrate
uv run python manage.py createsuperuser
```

### Frontend Not Loading

```bash
cd frontend
rm -rf node_modules
npm install
npm run dev
```

### Docker Issues

```bash
# Restart services
./scripts/docker-dev.sh down
./scripts/docker-dev.sh up

# View logs
./scripts/docker-dev.sh logs
```

**Still stuck?** Check the [Troubleshooting](Troubleshooting) wiki or [Installation Guide](Installation-Guide) for detailed solutions.

---

## 📚 Quick Reference

### Useful Commands

```bash
# Backend
uv run python manage.py runserver 0.0.0.0:8080
uv run python manage.py migrate
uv run python manage.py createsuperuser

# Frontend
cd frontend
npm run dev
npm run build

# Docker
./scripts/docker-dev.sh up
./scripts/docker-dev.sh down
./scripts/docker-dev.sh logs
./scripts/docker-dev.sh shell
```

### Important URLs

- Frontend: http://localhost:3000
- Backend API: http://localhost:8080
- Admin Panel: http://localhost:8080/admin/
- API Docs: http://localhost:8080/api/v1/

### Default Credentials

After creating superuser:
- Use the email and password you entered during `createsuperuser`

---

## 🎉 You're Ready!

Your StockApp is now running! Start exploring:

- 📈 Browse stocks and market data
- 💼 Manage your portfolio
- 📊 View charts and indicators
- 🔔 Set up price alerts
- 📝 Place orders

**Happy Trading! 🚀**

---

**Need Help?**
- 📖 [Full Installation Guide](Installation-Guide)
- 🔧 [Troubleshooting](Troubleshooting)
- 📡 [API Documentation](API-Documentation)
- 💬 [GitHub Issues](https://github.com/your-repo/issues)