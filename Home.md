
🎯 Goal

Set up the Recipe Service microservice with FastAPI.
This service manages recipes (add, list, retrieve by ID) and stores data in a SQLite database.

📂 Project Structure (Phase 1)
microservice-project/
│
├── backend/
│   ├── recipe_service.py    # Core FastAPI service
│   ├── recipes.db           # SQLite database
│   └── requirements.txt     # Python dependencies
│
├── menu.html                # Simple frontend to interact with service

🛠️ Tech Stack

FastAPI – Web framework

SQLite – Database

Uvicorn – ASGI server

HTML + JS – Minimal frontend for testing

📦 Installation & Setup

Create virtual environment

python -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows


Install dependencies

pip install fastapi uvicorn sqlite3


Run Recipe Service

uvicorn backend.recipe_service:app --reload --port 4000


Service runs at:
👉 http://127.0.0.1:4000

📖 API Endpoints
1. Get All Recipes
GET /recipes


Response

[
  {
    "id": 1,
    "title": "Pasta Carbonara",
    "description": "Classic Italian dish"
  }
]

2. Get Recipe by ID
GET /recipes/{id}


Response

{
  "id": 1,
  "title": "Pasta Carbonara",
  "description": "Classic Italian dish"
}

3. Add New Recipe
POST /recipes


Body

{
  "title": "Fried Rice",
  "description": "Rice with veggies and egg"
}


Response

{
  "id": 2,
  "title": "Fried Rice",
  "description": "Rice with veggies and egg"
}

🌐 Frontend (menu.html)

A minimal menu.html is used to interact with the Recipe Service API.
It lets you list all recipes and add new ones through a form.

Open it in browser:
👉 http://localhost:5500/menu.html

✅ Summary

Setup a FastAPI Recipe Service

Connected it to SQLite

Built basic CRUD endpoints

Added a simple frontend for interaction