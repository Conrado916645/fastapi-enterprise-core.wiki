# 📂 Project Structure

Our application follows a modular, domain-driven folder structure. This ensures that as the application grows, the codebase remains easy to navigate, test, and maintain. We enforce a strict separation between database models, business logic (services), and HTTP routing (API).

## 🌳 Directory Tree

```text
.
├── alembic/                # 🗄️ Database Migration Engine
│   ├── versions/           # Migration history scripts (Do not edit manually)
│   ├── env.py              # Alembic config (Connects to .env and DB)
│   ├── script.py.mako      # Template for new migrations
│   └── README
├── app/                    # 🚀 Core Application Code
│   ├── api/                # The "Reporting Layer" (Endpoints & Bouncers)
│   ├── core/               # App-wide settings and configurations
│   ├── models/             # SQLAlchemy Database Models (Tables)
│   ├── schemas/            # Pydantic Models (Data validation & API payloads)
│   ├── services/           # The "Business Logic Layer" (Pure Python functions)
│   ├── __init__.py
│   └── main.py             # FastAPI Application instance & server entry point
├── logs/                   # 📝 System and Audit Logs
│   ├── api_xxxx-xx-xx.log
│   └── ...
├── .env                    # 🔒 Environment Variables (Ignored by Git)
├── .gitignore              # Files to exclude from version control
├── alembic.ini             # Alembic execution configuration
├── README.md               # Quickstart guide
├── requirements.txt        # Python dependencies (pip install -r requirements.txt)
└── sql_app.db              # Local SQLite Databass