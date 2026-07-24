# FastAPI Starter

Production-ready FastAPI application with authentication, database, tests, and Docker.

## Features

- **FastAPI** — Modern Python web framework with auto-generated docs
- **PostgreSQL** — SQLAlchemy ORM with Alembic migrations
- **Authentication** — JWT tokens with refresh, password hashing
- **Testing** — pytest with async support, test database
- **Docker** — Multi-stage build, docker-compose for dev
- **CI/CD** — GitHub Actions with linting, testing, deployment

## Project Structure

```
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models/
│   │   ├── user.py
│   │   └── item.py
│   ├── schemas/
│   │   ├── user.py
│   │   └── item.py
│   ├── routers/
│   │   ├── auth.py
│   │   ├── users.py
│   │   └── items.py
│   └── services/
│       ├── auth.py
│       └── item.py
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   └── test_items.py
├── alembic/
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
└── README.md
```

## Setup

```bash
# With Docker
docker-compose up -d

# Without Docker
pip install -e ".[dev]"
alembic upgrade head
uvicorn app.main:app --reload
```

## API Docs

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## License

MIT
