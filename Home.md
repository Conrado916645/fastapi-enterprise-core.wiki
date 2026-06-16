# 🚀 Welcome to the Enterprise API Wiki

Welcome to the core documentation for our backend system. This API is built with **FastAPI** and is designed from the ground up to be a highly secure, modular, and enterprise-grade system.

## 🛠 Tech Stack
* **Framework:** FastAPI (Python)
* **Database:** SQLite (Dev) / SQLAlchemy ORM
* **Migrations:** Alembic
* **Configuration:** Pydantic Settings
* **Authentication:** JWT (Human Users) & SHA-256 API Keys (Machine Accounts)

## ⚡️ Quick Start Guide

### 1. Environment Setup
Create a `.env` file in the root directory:
```env
PROJECT_NAME="Your Project Name
SECRET_KEY="my-super-secret-key-change-this-later"
DATABASE_URL="sqlite:///./sql_app.db"
SUPER_ADMIN_USERNAME="super_admin"
SUPER_ADMIN_PASSWORD="Sample_Password"
DOMAIN="*" 
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
ENVIRONMENT="development"
```

### 2. Database Initialization
Do not create the database manually. We use Alembic for version control.
```bash
# Apply the latest schema to your database
alembic upgrade head
```

### 3. Libraries Initialization
Install all libraries using the `requirments.txt`
```bash
pip install requirments.txt
```

### 4. Run the Server
```bash
uvicorn app.main:app --reload
```