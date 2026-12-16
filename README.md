# Django API starter

Django 6.1, Django REST Framework, JWT authentication and Swagger UI. The only project app is `apps.user`. Both workflows use PostgreSQL. Run Django in Docker or directly with uv.

## Configure once

From the repository root, create `.env.local` if you do not already have one.

```powershell
Copy-Item .env.example .env.local
```

On macOS or Linux use `cp .env.example .env.local`. Replace DB_PASS with a private local database password and set SECRET_KEY to a fresh random key for each project. With uv installed, generate one using `uv run python -c "import secrets; print(secrets.token_urlsafe(50))"`. Keep the local file private.

| Setting | Purpose |
| --- | --- |
| SECRET_KEY | Signs Django data and JWTs |
| DEBUG | Enable only during development |
| ALLOWED_HOSTS | Comma-separated hostnames without ports |
| DB_NAME | PostgreSQL database name |
| DB_USER | PostgreSQL role |
| DB_PASS | PostgreSQL password |
| DB_HOST | Host used by local Django, normally 127.0.0.1 |
| DB_PORT | Host port published by Compose, 55439 by default |
| JWT_AUDIENCE | Identifier for the API accepting tokens |
| JWT_ISSUER | Identifier for the service issuing tokens |

Compose uses the internal address `db:5432` for the web container. PostgreSQL initializes the database and credentials only on the first start of a fresh volume. Changing the file later does not change an existing role's password. Use a fresh database for each project.

## Run with Docker

Start Docker Desktop or Docker Engine with Compose v2, then run

```sh
docker compose --env-file .env.local up --build
```

Compose waits for PostgreSQL to become healthy, then applies migrations before starting Django. Source edits reload automatically. Rebuild after dependency changes and recreate the container after configuration changes. In another terminal run

```sh
docker compose --env-file .env.local exec web python -m pytest
docker compose --env-file .env.local down
```

The named PostgreSQL volume persists after shutdown.

## Run directly with uv

Install [uv](https://docs.astral.sh/uv/getting-started/installation/). It manages Python 3.12 and the project virtual environment.

```sh
docker compose --env-file .env.local up -d --wait db
uv sync --locked
uv run python manage.py migrate
uv run python manage.py runserver
```

If you already have PostgreSQL running, skip the Compose step and configure `DB_*` for your existing database. The role needs permission to create a test database for pytest. Run one Django server at a time. Both serve [Swagger UI](http://127.0.0.1:8000/api/docs/) and the [OpenAPI schema](http://127.0.0.1:8000/api/schema/).

- POST `/api/v1/user/register` with email, password, first_name, last_name and phone.
- POST `/api/v1/user/login` with email and password.

## Develop

```sh
uv run pytest
uv run python manage.py check
uv run python manage.py makemigrations
uv run python manage.py migrate
```

Use `uv add PACKAGE` or `uv add --dev PACKAGE` and commit both pyproject.toml and uv.lock. When starting a new project, update the package name, API title and JWT identifiers. The included server is for local development only.
