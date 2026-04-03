# ns-py-project-setup

Set up a production-ready FastAPI Python project from scratch using the NS (Nisarg Soni) project template.

## What this skill does

Scaffolds a complete FastAPI project with:
- uv package manager + pyproject.toml with all standard deps
- Full layered folder structure: controllers → services → db/services → db/models
- Pydantic settings with env vars
- Loguru-based logging with trace IDs
- PostgreSQL async setup (SQLAlchemy 2.x + asyncpg) as singleton
- Redis async client as singleton
- Error middleware (catches all exceptions → JSON responses)
- Auth middleware (JWT/Cognito token validation, skip-auth paths, M2M support)
- Permission middleware (RBAC via EndpointACL table + Redis cache)
- Base exception class + domain-specific exception pattern
- Response message constants pattern (classes with string constants)
- Route constants pattern (centralized route strings)
- Enum constants
- Alembic setup with `users` and `enterprise` starter tables (each model defines its own columns + `to_dict`/`update` — no shared base columns)
- Health check endpoint (`/_healthz`)
- One complete example API flow: controller → service → db_service → schema
- FastAPI app class with startup/shutdown events
- uvicorn runserver entry point
- pre-commit hooks (ruff, black, isort, mypy)
- mypy.ini strict config
- docker-compose.yml with postgres + redis
- Dockerfile (multi-stage, non-root user)
- pytest + pytest-asyncio test setup with conftest

## Instructions

When invoked, follow these steps exactly:

### Step 1 — Collect project info

Ask the user (if not provided as `$ARGUMENTS`):
1. **Project name** (kebab-case, e.g. `my-api`)
2. **App class name** (PascalCase, e.g. `MyAPI`) — default: PascalCase of project name
3. **Python package name** (snake_case, e.g. `my_api`) — default: project name with `-` → `_`
4. **Description** — short one-liner
5. **API prefix** (e.g. `/api/myapp`) — default: `/api/{project-name}`
6. **Author/org name** — for copyright headers
7. **Port** — default: `8000`

Parse these from `$ARGUMENTS` if provided in format: `<project-name> [app-class] [description]`

### Step 2 — Initialize the project

Run these shell commands in the target directory:
```bash
# If directory doesn't exist, create it; then cd into it
mkdir -p <project-name>
cd <project-name>
uv init --python 3.12 --no-workspace
```

### Step 3 — Generate all files

Create every file below with the exact content shown. Replace:
- `{PROJECT_NAME}` → kebab-case project name (e.g. `my-api`)
- `{APP_CLASS}` → PascalCase app class (e.g. `MyAPI`)
- `{PKG}` → snake_case package name (e.g. `my_api`)
- `{DESCRIPTION}` → project description
- `{API_PREFIX}` → e.g. `/api/myapp`
- `{AUTHOR}` → author/org name
- `{PORT}` → server port
- `{YEAR}` → current year

---

#### `pyproject.toml`

```toml
[project]
name = "{PROJECT_NAME}"
version = "0.1.0"
description = "{DESCRIPTION}"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "alembic>=1.16.4",
    "asyncpg>=0.30.0",
    "cryptography>=45.0.5",
    "email-validator>=2.2.0",
    "fastapi>=0.116.1",
    "fastapi-utils>=0.8.0",
    "greenlet>=3.2.3",
    "httpx>=0.26.0",
    "jinja2>=3.1.6",
    "loguru>=0.7.3",
    "psycopg2-binary>=2.9.10",
    "pydantic==2.11.3",
    "pydantic-settings>=2.10.1",
    "python-jose>=3.5.0",
    "python-multipart>=0.0.20",
    "redis>=6.2.0",
    "sqlalchemy>=2.0.42",
    "typing-extensions>=4.14.1",
    "uvicorn>=0.35.0",
    "aiohttp>=3.12.0",
]

[dependency-groups]
dev = [
    "black>=25.1.0",
    "httpx==0.26.0",
    "isort>=6.0.1",
    "mypy>=1.17.0",
    "mypy-extensions>=1.1.0",
    "pre-commit>=4.2.0",
    "pytest>=8.4.1",
    "pytest-asyncio>=1.1.0",
    "pytest-cov>=6.2.1",
    "pyyaml>=6.0.2",
    "ruff>=0.12.7",
]

[tool.uv]
required-version = ">=0.5.0"

[tool.black]
line-length = 88
target-version = ['py312']
include = '\.pyi?$'

[tool.isort]
profile = "black"
multi_line_output = 3
include_trailing_comma = true
force_grid_wrap = 0
use_parentheses = true
ensure_newline_before_comments = true
line_length = 88

[tool.mypy]
python_version = "3.12"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
disallow_incomplete_defs = true

[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "lf"

[tool.ruff.lint]
select = ["E", "W", "F", "I", "UP", "C90", "B"]
ignore = ["E501", "B008", "C901", "B006"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

---

#### `mypy.ini`

```ini
[mypy]
python_version = 3.12
warn_return_any = True
warn_unused_configs = True
disallow_untyped_defs = True
disallow_incomplete_defs = True
ignore_missing_imports = True
```

---

#### `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.12.7
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/psf/black
    rev: 25.1.0
    hooks:
      - id: black

  - repo: https://github.com/pycqa/isort
    rev: 6.0.1
    hooks:
      - id: isort

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.17.0
    hooks:
      - id: mypy
        additional_dependencies: [pydantic, sqlalchemy]
```

---

#### `.env.example`

```env
# Application
APP_NAME={PROJECT_NAME}
ENVIRONMENT=dev
DEBUG=true

# Server
HOST=0.0.0.0
PORT={PORT}
RELOAD=true

# Database
POSTGRES_DATABASE_HOST=localhost
POSTGRES_DATABASE_USER=postgres
POSTGRES_DATABASE_PASSWORD=postgres
POSTGRES_DATABASE_NAME={PKG}_db
POSTGRES_DATABASE_PORT=5432

# JWT
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Cognito
COGNITO_USER_POOL_ID=
COGNITO_ACCESS_KEY=
COGNITO_SECRET_KEY=
M2M_CLIENT_ID=

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0
REDIS_USER=default
REDIS_PASSWORD=
REDIS_MAX_CONNECTIONS=10

# Logging
LOG_LEVEL=INFO

# Internal API
INTERNAL_API_PASSWORD=
```

---

#### `docker-compose.yml`

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:14
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: {PKG}_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

---

#### `Dockerfile`

```dockerfile
FROM python:3.12-slim AS base

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc libpq-dev curl && rm -rf /var/lib/apt/lists/*

RUN pip install uv

COPY pyproject.toml uv.lock* ./
RUN uv sync --frozen --no-dev

FROM base AS runtime

RUN useradd -m -u 1000 appuser
USER appuser

COPY --chown=appuser:appuser . .

EXPOSE {PORT}

CMD ["uv", "run", "python", "runserver.py"]
```

---

#### `runserver.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Run the FastAPI application using uvicorn server."""

import uvicorn

from {PKG}.settings import settings


def main() -> None:
    """Run the FastAPI application."""
    uvicorn.run(
        "{PKG}.application:{APP_CLASS}.get_app",
        host=settings.HOST,
        port=settings.PORT,
        reload=settings.RELOAD,
        factory=True,
        access_log=False,
    )


if __name__ == "__main__":
    main()
```

---

#### `alembic.ini`

Use `alembic init alembic` command and then set `sqlalchemy.url` to use env var. Show the user to run:
```bash
uv run alembic init alembic
```
Then update `alembic/env.py` as shown below.

---

#### `alembic/env.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Alembic environment configuration."""

from logging.config import fileConfig

from alembic import context
from sqlalchemy import engine_from_config, pool

from {PKG}.db.models.base_model import Base
from {PKG}.settings import settings

# Import all models so Alembic can detect them for autogenerate
from {PKG}.db.models.user.user_model import Users  # noqa: F401
from {PKG}.db.models.enterprise.enterprise_model import Enterprise  # noqa: F401

config = context.config
config.set_main_option("sqlalchemy.url", settings.DATABASE_URL_SYNC)

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def run_migrations_offline() -> None:
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )
    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    connectable = engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    with connectable.connect() as connection:
        context.configure(connection=connection, target_metadata=target_metadata)
        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

---

Now generate the Python package under `{PKG}/`:

#### `{PKG}/__init__.py`
Empty file.

#### `{PKG}/settings.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Application settings loaded from environment variables."""

from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    # Application
    APP_NAME: str = "{PROJECT_NAME}"
    ENVIRONMENT: str = "dev"
    DEBUG: bool = True

    # Server
    HOST: str = "0.0.0.0"
    PORT: int = {PORT}
    RELOAD: bool = False

    # Database
    POSTGRES_DATABASE_HOST: str = "localhost"
    POSTGRES_DATABASE_USER: str = "postgres"
    POSTGRES_DATABASE_PASSWORD: str = "postgres"
    POSTGRES_DATABASE_NAME: str = "{PKG}_db"
    POSTGRES_DATABASE_PORT: int = 5432

    # JWT / Auth
    SECRET_KEY: str = ""
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30

    # Cognito
    COGNITO_USER_POOL_ID: str = ""
    COGNITO_ACCESS_KEY: str = ""
    COGNITO_SECRET_KEY: str = ""
    M2M_CLIENT_ID: str = ""

    # Redis
    REDIS_HOST: str = "localhost"
    REDIS_PORT: int = 6379
    REDIS_DB: int = 0
    REDIS_USER: str = "default"
    REDIS_PASSWORD: str | None = None
    REDIS_MAX_CONNECTIONS: int = 10

    # Logging
    LOG_LEVEL: str = "INFO"

    # Internal API
    INTERNAL_API_PASSWORD: str = ""

    @property
    def DATABASE_URL(self) -> str:
        return (
            f"postgresql+asyncpg://{self.POSTGRES_DATABASE_USER}:"
            f"{self.POSTGRES_DATABASE_PASSWORD}@"
            f"{self.POSTGRES_DATABASE_HOST}:"
            f"{self.POSTGRES_DATABASE_PORT}/"
            f"{self.POSTGRES_DATABASE_NAME}"
        )

    @property
    def DATABASE_URL_SYNC(self) -> str:
        return (
            f"postgresql+psycopg2://{self.POSTGRES_DATABASE_USER}:"
            f"{self.POSTGRES_DATABASE_PASSWORD}@"
            f"{self.POSTGRES_DATABASE_HOST}:"
            f"{self.POSTGRES_DATABASE_PORT}/"
            f"{self.POSTGRES_DATABASE_NAME}"
        )

    @property
    def REDIS_URL(self) -> str:
        auth = (
            f"{self.REDIS_USER}:{self.REDIS_PASSWORD}@" if self.REDIS_PASSWORD else ""
        )
        return f"redis://{auth}{self.REDIS_HOST}:{self.REDIS_PORT}/0"

    class Config:
        env_file = ".env"
        case_sensitive = True


settings = Settings()
```

---

#### `{PKG}/core/logging.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Centralized Loguru logging with trace ID support."""

import sys
import uuid
from pathlib import Path

from loguru import logger

from {PKG}.settings import settings

logger.remove()


class RequestContext:
    """Thread-local trace ID storage for distributed tracing."""

    _trace_id: str | None = None

    @classmethod
    def get_trace_id(cls) -> str:
        if cls._trace_id is None:
            cls._trace_id = str(uuid.uuid4())[:8]
        return cls._trace_id

    @classmethod
    def set_trace_id(cls, trace_id: str) -> None:
        cls._trace_id = trace_id

    @classmethod
    def clear(cls) -> None:
        cls._trace_id = None


logger.add(
    sys.stdout,
    format=(
        "<green>[{time:YYYY-MM-DD HH:mm:ss.SSS}]</green> <level>[{level: <8}]</level>"
        " <cyan>[{extra[trace_id]}]</cyan> <yellow>[{name}:{function}:{line}]</yellow>"
        " - <level>{message}</level>"
    ),
    level=settings.LOG_LEVEL,
    colorize=True,
    backtrace=True,
    diagnose=True,
)

if settings.ENVIRONMENT == "production":
    log_path = Path("logs")
    log_path.mkdir(exist_ok=True)
    logger.add(
        log_path / "app.log",
        rotation="500 MB",
        retention="10 days",
        compression="zip",
        format=(
            "{time:YYYY-MM-DD HH:mm:ss.SSS} | {level: <8} | "
            "{extra[trace_id]} | {name}:{function}:{line} - {message}"
        ),
        level=settings.LOG_LEVEL,
        backtrace=True,
        diagnose=True,
    )


def get_logger(name: str) -> "logger":
    """Return a logger bound with name and current trace ID."""
    if settings.ENVIRONMENT == "test":
        logger.disable(__name__)
    else:
        logger.level("INFO", color="<blue><bold>")
        logger.level("WARNING", color="<yellow><bold>")
        logger.level("ERROR", color="<red><bold>")
    return logger.bind(name=name, trace_id=RequestContext.get_trace_id())


def set_request_trace_id(trace_id: str) -> None:
    RequestContext.set_trace_id(trace_id)


def clear_request_context() -> None:
    RequestContext.clear()
```

---

#### `{PKG}/db/client.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Singleton async database client."""

from collections.abc import AsyncGenerator
from typing import Optional

from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncEngine, AsyncSession, create_async_engine
from sqlalchemy.orm import sessionmaker

from {PKG}.core.logging import get_logger
from {PKG}.settings import settings

logger = get_logger(__name__)


class DatabaseClient:
    """Singleton async database client."""

    _instance: Optional["DatabaseClient"] = None
    _engine: AsyncEngine | None = None
    _session_factory: sessionmaker[AsyncSession] | None = None

    def __new__(cls) -> "DatabaseClient":
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self) -> None:
        self._engine = None
        self._session_factory = None

    @property
    def engine(self) -> AsyncEngine:
        if self._engine is None:
            raise RuntimeError("Database engine not initialized")
        return self._engine

    @property
    def session_factory(self) -> sessionmaker:
        if self._session_factory is None:
            raise RuntimeError("Session factory not initialized")
        return self._session_factory

    async def init_db(self) -> None:
        try:
            self._engine = create_async_engine(
                settings.DATABASE_URL,
                pool_size=20,
                max_overflow=10,
                echo=False,
                future=True,
            )
            self._session_factory = sessionmaker(
                self._engine,
                class_=AsyncSession,
                expire_on_commit=False,
                autocommit=False,
                autoflush=False,
            )
            async with self.session_factory() as session:
                await session.execute(text("SELECT 1"))
        except Exception as e:
            logger.error(f"Failed to connect to database: {str(e)}")

    async def get_session(self) -> AsyncGenerator[AsyncSession, None]:
        async with self.session_factory() as session:
            try:
                yield session
                await session.commit()
            except Exception:
                await session.rollback()
            finally:
                await session.close()

    async def close(self) -> None:
        if self._engine is not None:
            await self._engine.dispose()
            self._engine = None
            self._session_factory = None


db_client = DatabaseClient()


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """FastAPI dependency for database sessions."""
    async for session in db_client.get_session():
        yield session
```

---

#### `{PKG}/caching/redis_client.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Singleton async Redis client."""

from typing import Any, Optional

from redis.asyncio import ConnectionPool, Redis
from redis.asyncio.client import Redis as RedisType

from {PKG}.settings import settings


class RedisClient:
    """Singleton async Redis client."""

    _instance: Optional["RedisClient"] = None
    _pool: ConnectionPool | None = None
    _client: RedisType | None = None

    def __new__(cls) -> "RedisClient":
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self) -> None:
        self._pool = None
        self._client = None

    @property
    def client(self) -> RedisType:
        if self._client is None:
            raise RuntimeError("Redis client not initialized")
        return self._client

    async def init_redis(self) -> None:
        self._pool = ConnectionPool.from_url(
            settings.REDIS_URL,
            max_connections=settings.REDIS_MAX_CONNECTIONS,
            decode_responses=True,
        )
        self._client = Redis(connection_pool=self._pool)
        await self._client.ping()

    async def get(self, key: str) -> Any:
        return await self.client.get(key)

    async def close(self) -> None:
        if self._client is not None:
            await self._client.close()
        if self._pool is not None:
            await self._pool.disconnect()
        self._client = None
        self._pool = None


redis_client = RedisClient()


async def get_redis() -> RedisType:
    """FastAPI dependency for Redis client."""
    return redis_client.client
```

---

#### `{PKG}/db/models/base_model.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""SQLAlchemy declarative base. All ORM models inherit directly from Base."""

from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    """Bare declarative base for all ORM models.

    Each model defines its own columns (id, uuid, timestamps, etc.)
    and its own to_dict() / update() methods.
    No shared columns or helpers are imposed here.
    """
    pass
```

---

#### `{PKG}/db/models/enterprise/enterprise_model.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Enterprise model."""

from datetime import UTC, datetime
from typing import Any, ClassVar
from uuid import uuid4

from sqlalchemy import Column, DateTime, Integer, String
from sqlalchemy.dialects.postgresql import UUID as PGUUID
from sqlalchemy.orm import relationship

from {PKG}.db.models.base_model import Base


class Enterprise(Base):
    __tablename__: ClassVar[str] = "enterprise"

    id = Column(Integer, primary_key=True, index=True)
    uuid = Column(PGUUID(as_uuid=True), default=uuid4, unique=True, nullable=False)
    created_at = Column(DateTime(timezone=True), default=lambda: datetime.now(UTC), nullable=False)
    updated_at = Column(
        DateTime(timezone=True),
        default=lambda: datetime.now(UTC),
        onupdate=lambda: datetime.now(UTC),
        nullable=False,
    )

    name = Column(String(255), nullable=False, unique=True)
    status = Column(String(20), nullable=False, default="ACTIVE")

    users = relationship("Users", back_populates="enterprise", lazy="selectin")

    def to_dict(self) -> dict[str, Any]:
        return {
            "id": self.id,
            "uuid": str(self.uuid),
            "name": self.name,
            "status": self.status,
            "created_at": self.created_at,
            "updated_at": self.updated_at,
        }

    def update(self, **kwargs: Any) -> None:
        for key, value in kwargs.items():
            if hasattr(self, key):
                setattr(self, key, value)
        self.updated_at = datetime.now(UTC)
```

---

#### `{PKG}/db/models/user/user_model.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Users model."""

from datetime import UTC, datetime
from typing import Any, ClassVar
from uuid import uuid4

from sqlalchemy import Boolean, Column, DateTime, ForeignKey, Integer, String
from sqlalchemy.dialects.postgresql import UUID as PGUUID
from sqlalchemy.orm import relationship

from {PKG}.db.models.base_model import Base


class Users(Base):
    __tablename__: ClassVar[str] = "users"

    id = Column(Integer, primary_key=True, index=True)
    uuid = Column(PGUUID(as_uuid=True), default=uuid4, unique=True, nullable=False)
    created_at = Column(DateTime(timezone=True), default=lambda: datetime.now(UTC), nullable=False)
    updated_at = Column(
        DateTime(timezone=True),
        default=lambda: datetime.now(UTC),
        onupdate=lambda: datetime.now(UTC),
        nullable=False,
    )

    email = Column(String(100), unique=True, index=True, nullable=False)
    first_name = Column(String(50), nullable=True)
    last_name = Column(String(50), nullable=True)
    status = Column(String(20), nullable=False, default="YET_TO_ACCEPT")
    cognito_user_id = Column(String(255), nullable=True, unique=True, index=True)
    is_invite_sent = Column(Boolean, nullable=True)

    enterprise_id = Column(Integer, ForeignKey("enterprise.id"), nullable=False)

    enterprise = relationship("Enterprise", back_populates="users", lazy="selectin")

    @property
    def full_name(self) -> str:
        return f"{self.first_name} {self.last_name}"

    def to_dict(self) -> dict[str, Any]:
        return {
            "id": self.id,
            "uuid": str(self.uuid),
            "email": self.email,
            "first_name": self.first_name,
            "last_name": self.last_name,
            "status": self.status,
            "enterprise_id": self.enterprise_id,
            "created_at": self.created_at,
            "updated_at": self.updated_at,
        }

    def update(self, **kwargs: Any) -> None:
        for key, value in kwargs.items():
            if hasattr(self, key):
                setattr(self, key, value)
        self.updated_at = datetime.now(UTC)
```

---

#### `{PKG}/db/models/__init__.py`

```python
from {PKG}.db.models.base_model import Base
from {PKG}.db.models.enterprise.enterprise_model import Enterprise
from {PKG}.db.models.user.user_model import Users

__all__ = ["Base", "Enterprise", "Users"]
```

---

#### `{PKG}/exceptions/base_exception.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Base exception for all custom domain errors."""


class BaseError(Exception):
    def __init__(self, message: str, status_code: int, detail: str = "") -> None:
        self.message = message
        self.status_code = status_code
        self.detail = detail or message
        super().__init__(self.message)

    def __str__(self) -> str:
        return self.message
```

---

#### `{PKG}/exceptions/user_exception.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""User-related exceptions."""

from fastapi import status

from {PKG}.constants.response_messages import UserMessages
from {PKG}.exceptions.base_exception import BaseError


class UserNotFoundError(BaseError):
    def __init__(self) -> None:
        super().__init__(UserMessages.USER_NOT_FOUND, status.HTTP_404_NOT_FOUND)


class UserNotAuthenticatedError(BaseError):
    def __init__(self) -> None:
        super().__init__(UserMessages.USER_NOT_AUTHENTICATED, status.HTTP_401_UNAUTHORIZED)


class UserPermissionError(BaseError):
    def __init__(self) -> None:
        super().__init__(UserMessages.USER_PERMISSION_ERROR, status.HTTP_403_FORBIDDEN)


class UserNotActiveError(BaseError):
    def __init__(self) -> None:
        super().__init__(UserMessages.USER_NOT_ACTIVE, status.HTTP_400_BAD_REQUEST)
```

---

#### `{PKG}/exceptions/authentication_exception.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Authentication-related exceptions."""

from fastapi import status

from {PKG}.constants.response_messages import AuthenticationMessages
from {PKG}.exceptions.base_exception import BaseError


class AuthTokenRequiredError(BaseError):
    def __init__(self) -> None:
        super().__init__(
            AuthenticationMessages.AUTH_TOKEN_REQUIRED, status.HTTP_401_UNAUTHORIZED
        )


class InvalidTokenError(BaseError):
    def __init__(self) -> None:
        super().__init__(
            AuthenticationMessages.INVALID_TOKEN, status.HTTP_401_UNAUTHORIZED
        )


class TokenExpiredError(BaseError):
    def __init__(self) -> None:
        super().__init__(
            AuthenticationMessages.TOKEN_EXPIRED, status.HTTP_401_UNAUTHORIZED
        )


class InvalidM2MClientIdError(BaseError):
    def __init__(self) -> None:
        super().__init__(
            AuthenticationMessages.INVALID_M2M_CLIENT_ID, status.HTTP_401_UNAUTHORIZED
        )
```

---

#### `{PKG}/constants/response_messages.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Centralized response/error message strings."""


class UserMessages:
    USER_NOT_FOUND = "User not found"
    USER_NOT_AUTHENTICATED = "User not authenticated"
    USER_PERMISSION_ERROR = "You are not authorized to perform this action"
    USER_NOT_ACTIVE = "User is not active"
    USER_FETCHED_SUCCESSFULLY = "User fetched successfully"
    USERS_FETCHED_SUCCESSFULLY = "Users fetched successfully"


class AuthenticationMessages:
    AUTH_TOKEN_REQUIRED = "Authorization token is required"
    INVALID_TOKEN = "Invalid token"
    TOKEN_EXPIRED = "Token is expired"
    INVALID_M2M_CLIENT_ID = "Invalid machine-to-machine client ID"
    LOGIN_SUCCESSFUL = "Login successful"


class GeneralMessages:
    OPERATION_SUCCESSFUL = "Operation completed successfully"
    INTERNAL_SERVER_ERROR = "Internal server error"
    NOT_FOUND = "Not found"
    UNAUTHORIZED = "Unauthorized"
```

---

#### `{PKG}/constants/routes.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Centralized route path constants."""

# Path parameter placeholders
USER_UUID = "{user_uuid}"

# Health
HEALTHZ_ROUTE = "/_healthz"

# Users (example domain)
GET_USERS_ROUTE = "/users"
GET_USER_ROUTE = f"/users/{USER_UUID}"
CREATE_USER_ROUTE = "/users"
UPDATE_USER_ROUTE = f"/users/{USER_UUID}"
DELETE_USER_ROUTE = f"/users/{USER_UUID}"
```

---

#### `{PKG}/constants/enums.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Application-wide enums."""

from enum import Enum


class UserStatus(str, Enum):
    ACTIVE = "ACTIVE"
    INACTIVE = "INACTIVE"
    SUSPENDED = "SUSPENDED"
    YET_TO_ACCEPT = "YET_TO_ACCEPT"


class Environment(str, Enum):
    DEV = "dev"
    STAGING = "staging"
    PRODUCTION = "production"
    TEST = "test"
```

---

#### `{PKG}/middleware/error_middleware.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Global error handling middleware."""

from collections.abc import Callable
from typing import Any

from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse
from jose import JWTError
from starlette.middleware.base import BaseHTTPMiddleware

from {PKG}.core.logging import get_logger
from {PKG}.exceptions.base_exception import BaseError

logger = get_logger(__name__)


class ErrorMiddleware(BaseHTTPMiddleware):
    def __init__(self, app: FastAPI) -> None:
        super().__init__(app)

    async def dispatch(self, request: Request, call_next: Callable[[Request], Any]) -> Any:
        try:
            return await call_next(request)
        except (BaseError, JWTError) as e:
            return self._handle_exception(e)
        except Exception as e:
            return self._handle_exception(e)

    def _handle_exception(self, exception: Exception) -> JSONResponse:
        if isinstance(exception, BaseError):
            return JSONResponse(
                status_code=exception.status_code,
                content={
                    "message": exception.message,
                    "payload": {},
                    "status": exception.status_code,
                    "detail": exception.detail,
                },
            )
        elif isinstance(exception, JWTError):
            logger.error(f"JWT error: {str(exception)}")
            return JSONResponse(
                status_code=status.HTTP_401_UNAUTHORIZED,
                content={
                    "message": "invalid token",
                    "payload": {},
                    "status": status.HTTP_401_UNAUTHORIZED,
                    "detail": "invalid token",
                },
            )
        else:
            logger.error(f"Unhandled error: {str(exception)}", exc_info=True)
            return JSONResponse(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                content={
                    "message": "Internal server error",
                    "payload": {},
                    "status": status.HTTP_500_INTERNAL_SERVER_ERROR,
                    "detail": str(exception),
                },
            )
```

---

#### `{PKG}/middleware/auth_middleware.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""JWT authentication middleware using AWS Cognito."""

import base64
import re
import time
from collections.abc import Callable
from typing import Any

import aiohttp
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from fastapi import FastAPI, Request, status
from jose import jwt as jose_jwt
from starlette.middleware.base import BaseHTTPMiddleware

from {PKG}.caching.redis_client import redis_client
from {PKG}.core.logging import get_logger
from {PKG}.db.client import db_client
from {PKG}.exceptions.authentication_exception import (
    AuthTokenRequiredError,
    InvalidM2MClientIdError,
    InvalidTokenError,
    TokenExpiredError,
)
from {PKG}.exceptions.base_exception import BaseError
from {PKG}.exceptions.user_exception import (
    UserNotActiveError,
    UserNotAuthenticatedError,
    UserNotFoundError,
)
from {PKG}.settings import settings

logger = get_logger(__name__)

# Paths that bypass authentication — update as needed
SKIP_AUTH_PATHS = [
    f"{API_PREFIX}/openapi.json",
    f"{API_PREFIX}/_healthz",
    f"{API_PREFIX}/docs",
    f"{API_PREFIX}/v1/signup",
]

SKIP_AUTH_PATTERNS = [
    r"^/docs/.*",
    r"^/static/.*",
    r"^/favicon\.ico$",
]


class AuthMiddleware(BaseHTTPMiddleware):
    """Validates Cognito JWT tokens and sets request.state.user."""

    def __init__(self, app: FastAPI) -> None:
        super().__init__(app)

    def _should_skip_auth(self, path: str) -> bool:
        if path in SKIP_AUTH_PATHS:
            return True
        return any(re.match(p, path) for p in SKIP_AUTH_PATTERNS)

    async def dispatch(self, request: Request, call_next: Callable[[Request], Any]) -> Any:
        if self._should_skip_auth(request.url.path):
            return await call_next(request)

        # Internal password bypass
        internal_pwd = request.headers.get("X-Internal-Password")
        if internal_pwd and internal_pwd == settings.INTERNAL_API_PASSWORD:
            request.state.user = {"user_id": 0, "is_internal": True}
            return await call_next(request)

        user_context = await self.validate_auth_token(request)
        if not user_context:
            raise UserNotFoundError()

        request.state.user = user_context
        return await call_next(request)

    def _jwk_to_pem(self, jwk: dict[str, Any]) -> str:
        n = int.from_bytes(base64.urlsafe_b64decode(jwk["n"] + "=="), byteorder="big")
        e = int.from_bytes(base64.urlsafe_b64decode(jwk["e"] + "=="), byteorder="big")
        public_key = rsa.RSAPublicNumbers(e, n).public_key()
        return public_key.public_bytes(
            encoding=serialization.Encoding.PEM,
            format=serialization.PublicFormat.SubjectPublicKeyInfo,
        ).decode("utf-8")

    async def get_public_key(self, kid: str) -> dict[str, str]:
        region = settings.S3_REGION if hasattr(settings, "S3_REGION") else "us-east-1"
        user_pool_id = settings.COGNITO_USER_POOL_ID

        cached_key = await redis_client.client.get(f"cognito_public_key_{kid}")
        if cached_key:
            return cached_key

        jwks_url = (
            f"https://cognito-idp.{region}.amazonaws.com/"
            f"{user_pool_id}/.well-known/jwks.json"
        )
        async with aiohttp.ClientSession() as session:
            async with session.get(jwks_url) as response:
                jwks_data = await response.json()

        public_keys = {}
        for key in jwks_data.get("keys", []):
            key_id = key.get("kid")
            if key_id:
                pem_key = self._jwk_to_pem(key)
                public_keys[key_id] = pem_key
                await redis_client.client.set(f"cognito_public_key_{key_id}", pem_key)

        return public_keys

    async def validate_auth_token(self, request: Request) -> dict:
        token = self._extract_token(request)
        if not token:
            raise AuthTokenRequiredError()

        cognito_payload = await self._validate_cognito_token(token)

        if cognito_payload.get("username"):
            return await self._get_user_from_db(cognito_payload)

        # M2M token
        client_id = cognito_payload.get("client_id")
        if client_id != settings.M2M_CLIENT_ID:
            raise InvalidM2MClientIdError()
        return {
            "user_id": None, "email": "m2m@system",
            "is_m2m": True, "client_id": client_id,
        }

    def _extract_token(self, request: Request) -> str | None:
        auth = request.headers.get("Authorization")
        if auth and auth.startswith("Bearer "):
            return auth[7:]
        return auth or None

    async def _validate_cognito_token(self, token: str) -> dict:
        region = settings.S3_REGION if hasattr(settings, "S3_REGION") else "us-east-1"
        user_pool_id = settings.COGNITO_USER_POOL_ID

        header = jose_jwt.get_unverified_header(token)
        kid = header.get("kid")
        if not kid:
            raise InvalidTokenError()

        public_keys = await self.get_public_key(kid)
        public_key = public_keys.get(kid) if isinstance(public_keys, dict) else public_keys
        if not public_key:
            raise InvalidTokenError()

        try:
            payload = jose_jwt.decode(
                token, public_key, algorithms=["RS256"],
                issuer=f"https://cognito-idp.{region}.amazonaws.com/{user_pool_id}",
            )
        except Exception as e:
            raise TokenExpiredError() from e

        if "exp" in payload and payload["exp"] < time.time():
            raise TokenExpiredError()
        return payload

    async def _get_user_from_db(self, cognito_payload: dict) -> dict:
        from {PKG}.db.services.user.user_db_service import UserDBService
        async for session in db_client.get_session():
            try:
                svc = UserDBService(session)
                username = cognito_payload.get("username")
                if not username:
                    raise InvalidTokenError()
                user = await svc.get_user_by_cognito_id(username)
                if not user:
                    raise UserNotFoundError()
                if user.status != "ACTIVE":
                    raise UserNotActiveError()
                return {
                    "user_id": user.id,
                    "user_uuid": str(user.uuid),
                    "email": user.email,
                    "enterprise_id": user.enterprise_id,
                }
            except BaseError as e:
                raise e
            except Exception as e:
                raise BaseError(
                    "Failed to retrieve user",
                    status.HTTP_401_UNAUTHORIZED,
                ) from e
            finally:
                await session.close()
        return {}


def get_current_user(request: Request) -> dict:
    """FastAPI dependency / helper to get user from request state."""
    user = getattr(request.state, "user", None)
    if not user:
        raise UserNotAuthenticatedError()
    return user
```

> **Note for the implementer:** Replace `{API_PREFIX}` in `SKIP_AUTH_PATHS` with the actual value at write time, e.g. `/api/myapp`.

---

#### `{PKG}/middleware/permission_middleware.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""RBAC permission middleware — checks endpoint ACL against user roles."""

import re
from collections.abc import Callable
from typing import Any

from fastapi import FastAPI, Request, status
from starlette.middleware.base import BaseHTTPMiddleware

from {PKG}.core.logging import get_logger
from {PKG}.exceptions.base_exception import BaseError
from {PKG}.exceptions.user_exception import UserNotAuthenticatedError, UserPermissionError
from {PKG}.middleware.auth_middleware import get_current_user

logger = get_logger(__name__)

# Paths that bypass permission checks — keep in sync with auth middleware
SKIP_PERMISSION_PATHS = [
    f"{API_PREFIX}/_healthz",
    f"{API_PREFIX}/docs",
    f"{API_PREFIX}/openapi.json",
    f"{API_PREFIX}/v1/signup",
]

SKIP_PERMISSION_PATTERNS = [
    r"^/docs/.*",
    r"^/static/.*",
]


class PermissionMiddleware(BaseHTTPMiddleware):
    """
    Checks RBAC permissions for each authenticated request.

    Flow:
    1. Skip public paths
    2. Get user from request state (set by AuthMiddleware)
    3. Skip for internal/M2M tokens
    4. Look up endpoint ACL (EndpointACL table, cached in Redis)
    5. Compare user permissions vs required permissions
    6. Allow or deny
    """

    def __init__(self, app: FastAPI) -> None:
        super().__init__(app)

    def _should_skip(self, path: str) -> bool:
        if path in SKIP_PERMISSION_PATHS:
            return True
        return any(re.match(p, path) for p in SKIP_PERMISSION_PATTERNS)

    def _extract_url_pattern(self, request: Request) -> str | None:
        current_path = request.url.path
        method = request.method
        app = request.scope.get("app")
        if not app:
            return None
        for route in app.routes:
            if not hasattr(route, "methods") or method not in getattr(route, "methods", set()):
                continue
            if hasattr(route, "path_regex") and route.path_regex.match(current_path):
                return route.path
        return current_path

    async def dispatch(self, request: Request, call_next: Callable[[Request], Any]) -> Any:
        if self._should_skip(request.url.path):
            return await call_next(request)

        try:
            user_ctx = get_current_user(request)
            if not user_ctx:
                raise UserNotAuthenticatedError()

            # Skip for internal/M2M
            if user_ctx.get("is_internal") or user_ctx.get("is_m2m"):
                return await call_next(request)

            # TODO: Implement ACL lookup from DB + Redis cache
            # For now, all authenticated requests pass through.
            # Replace this block with your actual ACL check logic.
            return await call_next(request)

        except BaseError as e:
            raise e
        except Exception as e:
            logger.error(f"Permission middleware error: {str(e)}", exc_info=True)
            raise BaseError(
                "Internal server error",
                status.HTTP_500_INTERNAL_SERVER_ERROR,
            ) from e
```

> **Note:** The permission middleware has a stub ACL check. Implement `_get_endpoint_acl` and `_get_user_permissions` as needed for your project's RBAC model.

---

#### `{PKG}/schemas/response/base_response.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Base Pydantic response schema."""

from typing import Any, Generic, TypeVar

from pydantic import BaseModel

T = TypeVar("T")


class BaseResponse(BaseModel, Generic[T]):
    status: int
    message: str
    payload: T


class EmptyPayload(BaseModel):
    pass
```

---

#### `{PKG}/schemas/response/user_response.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""User response schemas."""

from pydantic import BaseModel

from {PKG}.schemas.response.base_response import BaseResponse


class UserDetail(BaseModel):
    id: int
    uuid: str
    email: str
    first_name: str | None
    last_name: str | None
    status: str

    class Config:
        from_attributes = True


class UserResponse(BaseResponse[UserDetail]):
    pass


class UserListPayload(BaseModel):
    users: list[UserDetail]
    total: int


class UserListResponse(BaseResponse[UserListPayload]):
    pass
```

---

#### `{PKG}/schemas/request/user_request.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""User request schemas."""

from pydantic import BaseModel, EmailStr


class CreateUserRequest(BaseModel):
    email: EmailStr
    first_name: str
    last_name: str
    enterprise_id: int


class UpdateUserRequest(BaseModel):
    first_name: str | None = None
    last_name: str | None = None
```

---

#### `{PKG}/db/services/user/user_db_service.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""User database service (repository layer)."""

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from {PKG}.db.models.user.user_model import Users


class UserDBService:
    """Low-level DB operations for Users."""

    def __init__(self, db_session: AsyncSession) -> None:
        self.db = db_session

    async def get_user_by_id(self, user_id: int) -> Users | None:
        result = await self.db.execute(select(Users).where(Users.id == user_id))
        return result.scalar_one_or_none()

    async def get_user_by_cognito_id(self, cognito_user_id: str) -> Users | None:
        result = await self.db.execute(
            select(Users).where(Users.cognito_user_id == cognito_user_id)
        )
        return result.scalar_one_or_none()

    async def get_all_users(self) -> list[Users]:
        result = await self.db.execute(select(Users))
        return list(result.scalars().all())

    async def create_user(self, **kwargs: object) -> Users:
        user = Users(**kwargs)
        self.db.add(user)
        await self.db.flush()
        await self.db.refresh(user)
        return user
```

---

#### `{PKG}/services/user/user_service.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""User business logic service."""

from sqlalchemy.ext.asyncio import AsyncSession

from {PKG}.db.services.user.user_db_service import UserDBService
from {PKG}.exceptions.user_exception import UserNotFoundError


class UserService:
    """Business logic for user operations."""

    def __init__(self, db_session: AsyncSession) -> None:
        self.db_service = UserDBService(db_session)

    async def get_user(self, user_id: int) -> dict:
        user = await self.db_service.get_user_by_id(user_id)
        if not user:
            raise UserNotFoundError()
        return {
            "id": user.id,
            "uuid": str(user.uuid),
            "email": user.email,
            "first_name": user.first_name,
            "last_name": user.last_name,
            "status": user.status,
        }

    async def list_users(self) -> list[dict]:
        users = await self.db_service.get_all_users()
        return [
            {
                "id": u.id,
                "uuid": str(u.uuid),
                "email": u.email,
                "first_name": u.first_name,
                "last_name": u.last_name,
                "status": u.status,
            }
            for u in users
        ]
```

---

#### `{PKG}/controllers/user/user_controller.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""User controller — demonstrates the full controller → service → db flow."""

from fastapi import APIRouter, Depends, Request, status
from fastapi_utils.cbv import cbv
from sqlalchemy.ext.asyncio import AsyncSession

from {PKG}.constants.routes import GET_USER_ROUTE, GET_USERS_ROUTE
from {PKG}.db.client import get_db
from {PKG}.middleware.auth_middleware import get_current_user
from {PKG}.schemas.response.user_response import (
    UserDetail,
    UserListPayload,
    UserListResponse,
    UserResponse,
)
from {PKG}.services.user.user_service import UserService

user_router = APIRouter()


@cbv(user_router)
class UserController:
    """
    Example controller showing the full API flow:
    Route → Controller → Service → DB Service → Response Schema

    To add a new domain:
    1. Create constants/routes.py entries
    2. Create schemas/request/<domain>_request.py
    3. Create schemas/response/<domain>_response.py
    4. Create db/services/<domain>/<domain>_db_service.py
    5. Create services/<domain>/<domain>_service.py
    6. Create controllers/<domain>/<domain>_controller.py
    7. Register router in {PKG}/routers.py
    """

    @user_router.get(GET_USERS_ROUTE)
    async def list_users(
        self,
        request: Request,
        db: AsyncSession = Depends(get_db),
    ) -> UserListResponse:
        """List all users. Requires authentication."""
        _ = get_current_user(request)  # ensure authenticated
        svc = UserService(db_session=db)
        users = await svc.list_users()
        user_details = [UserDetail(**u) for u in users]
        return UserListResponse(
            status=status.HTTP_200_OK,
            message="Users fetched successfully",
            payload=UserListPayload(users=user_details, total=len(user_details)),
        )

    @user_router.get(GET_USER_ROUTE)
    async def get_user(
        self,
        user_uuid: str,
        request: Request,
        db: AsyncSession = Depends(get_db),
    ) -> UserResponse:
        """Get a single user by UUID."""
        _ = get_current_user(request)
        svc = UserService(db_session=db)
        user = await svc.get_user_by_uuid(user_uuid)
        return UserResponse(
            status=status.HTTP_200_OK,
            message="User fetched successfully",
            payload=UserDetail(**user),
        )
```

---

#### `{PKG}/controllers/common/health_controller.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Health check endpoint."""

from fastapi import APIRouter, Depends
from fastapi.responses import JSONResponse
from redis.asyncio.client import Redis as RedisType
from sqlalchemy.ext.asyncio import AsyncSession

from {PKG}.caching.redis_client import get_redis
from {PKG}.constants.routes import HEALTHZ_ROUTE
from {PKG}.db.client import get_db

healthz_router = APIRouter()


@healthz_router.get(HEALTHZ_ROUTE)
async def get_health(
    db: AsyncSession = Depends(get_db),
    redis: RedisType = Depends(get_redis),
) -> JSONResponse:
    """Returns 200 when the application and its dependencies are healthy."""
    health: dict = {"database": "unknown", "redis": "unknown"}
    try:
        from sqlalchemy import text
        await db.execute(text("SELECT 1"))
        health["database"] = "ok"
    except Exception:
        health["database"] = "error"

    try:
        await redis.ping()
        health["redis"] = "ok"
    except Exception:
        health["redis"] = "error"

    overall = "healthy" if all(v == "ok" for v in health.values()) else "degraded"
    return JSONResponse(
        {"message": "Application is healthy", "status": overall, "payload": health}
    )
```

---

#### `{PKG}/routers.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Central router aggregation."""

from fastapi import APIRouter

from {PKG}.controllers.user.user_controller import user_router

api_router = APIRouter()

api_router.include_router(user_router, tags=["Users"])
```

---

#### `{PKG}/application.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""FastAPI application factory."""

from typing import Any

from fastapi import FastAPI, Request, status
from fastapi.exceptions import RequestValidationError
from fastapi.openapi.utils import get_openapi
from fastapi.responses import JSONResponse

from {PKG}.caching.redis_client import redis_client
from {PKG}.controllers.common.health_controller import healthz_router
from {PKG}.core.logging import get_logger
from {PKG}.db.client import db_client
from {PKG}.exceptions.base_exception import BaseError
from {PKG}.middleware.auth_middleware import AuthMiddleware
from {PKG}.middleware.error_middleware import ErrorMiddleware
from {PKG}.middleware.permission_middleware import PermissionMiddleware
from {PKG}.routers import api_router
from {PKG}.settings import settings

logger = get_logger(__name__)


class {APP_CLASS}:
    """Main FastAPI application class."""

    @classmethod
    def _handle_validation_error(cls, request: Request, exc: RequestValidationError) -> JSONResponse:
        errors = exc.errors()
        formatted = [
            {"field": " -> ".join(str(loc) for loc in e["loc"]), "message": e["msg"], "type": e["type"]}
            for e in errors
        ]
        if len(formatted) == 1:
            msg = f"Validation error in field '{formatted[0]['field']}': {formatted[0]['message']}"
        else:
            msg = f"Validation errors in fields: {', '.join(e['field'] for e in formatted)}"
        return JSONResponse(
            status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
            content={"message": msg, "payload": {"validation_errors": formatted}, "status": 422},
        )

    @classmethod
    def _handle_base_error(cls, request: Request, exc: BaseError) -> JSONResponse:
        return JSONResponse(
            status_code=exc.status_code,
            content={"message": exc.message, "payload": {}, "status": exc.status_code, "detail": exc.detail},
        )

    @classmethod
    def get_app(cls) -> FastAPI:
        env = settings.ENVIRONMENT
        app = FastAPI(
            title="{APP_CLASS} API",
            description="{DESCRIPTION}",
            version="0.1.0",
            openapi_url="{API_PREFIX}/openapi.json" if env == "dev" else None,
            docs_url="{API_PREFIX}/docs" if env == "dev" else None,
        )

        # Exception handlers
        app.add_exception_handler(RequestValidationError, cls._handle_validation_error)
        app.add_exception_handler(BaseError, cls._handle_base_error)

        # Middleware (added bottom-to-top in execution order)
        app.add_middleware(PermissionMiddleware)
        app.add_middleware(AuthMiddleware)
        app.add_middleware(ErrorMiddleware)

        # Routes
        app.include_router(api_router, prefix="{API_PREFIX}/v1")
        app.include_router(healthz_router, prefix="{API_PREFIX}", tags=["Health"])

        # Startup / Shutdown
        @app.on_event("startup")
        async def startup() -> None:
            logger.info(f"Starting {settings.APP_NAME} in {settings.ENVIRONMENT}")
            await db_client.init_db()
            logger.info("Database initialized")
            await redis_client.init_redis()
            logger.info("Redis initialized")

        @app.on_event("shutdown")
        async def shutdown() -> None:
            logger.info(f"Shutting down {settings.APP_NAME}")
            await db_client.close()
            await redis_client.close()

        # Bearer token in Swagger
        def custom_openapi() -> dict[str, Any]:
            if app.openapi_schema:
                return app.openapi_schema
            schema = get_openapi(title=app.title, version=app.version, description=app.description, routes=app.routes)
            schema["components"]["securitySchemes"] = {
                "BearerAuth": {"type": "http", "scheme": "bearer", "bearerFormat": "JWT"}
            }
            schema["security"] = [{"BearerAuth": []}]
            app.openapi_schema = schema
            return schema

        app.openapi = custom_openapi
        return app
```

---

#### `tests/__init__.py`
Empty.

#### `tests/conftest.py`

```python
# Copyright (c) {YEAR} {AUTHOR}
"""Shared pytest fixtures."""

import pytest
import pytest_asyncio
from httpx import AsyncClient

from {PKG}.application import {APP_CLASS}


@pytest_asyncio.fixture
async def client() -> AsyncClient:
    app = {APP_CLASS}.get_app()
    async with AsyncClient(app=app, base_url="http://test") as c:
        yield c
```

---

### Step 4 — Create required `__init__.py` files

Create empty `__init__.py` in every package directory:
- `{PKG}/`
- `{PKG}/core/`
- `{PKG}/db/`
- `{PKG}/db/models/`
- `{PKG}/db/models/user/`
- `{PKG}/db/models/enterprise/`
- `{PKG}/db/services/`
- `{PKG}/db/services/user/`
- `{PKG}/caching/`
- `{PKG}/middleware/`
- `{PKG}/exceptions/`
- `{PKG}/constants/`
- `{PKG}/schemas/`
- `{PKG}/schemas/request/`
- `{PKG}/schemas/response/`
- `{PKG}/services/`
- `{PKG}/services/user/`
- `{PKG}/controllers/`
- `{PKG}/controllers/user/`
- `{PKG}/controllers/common/`
- `tests/`

---

### Step 5 — Initialize Alembic and create the first migration

Run:
```bash
uv run alembic init alembic
```

Then replace `alembic/env.py` with the template above. Then:
```bash
uv run alembic revision --autogenerate -m "create users and enterprise tables"
uv run alembic upgrade head
```

---

### Step 6 — Install dependencies and pre-commit

```bash
uv sync
uv run pre-commit install
```

---

### Step 7 — Print the complete folder tree

After generating, print the full folder tree so the user can verify everything was created correctly.

---

### Step 8 — Summarize what was created

Print a brief summary:
1. Files created
2. Next steps: copy `.env.example` → `.env`, fill in secrets, run `docker-compose up -d`, then `uv run python runserver.py`
3. How to add a new domain (follow the pattern in `UserController` docstring)
4. Mention that permission middleware has a TODO stub for the ACL implementation

---

## Important notes

- **Business logic**: DO NOT add any project-specific business logic. This is scaffolding only.
- **Cognito auth**: The auth middleware is wired for AWS Cognito. If the user's project uses a different auth provider, note it and adapt the `_validate_cognito_token` method — the structure stays the same.
- **Permission middleware**: The ACL check is stubbed with a TODO. The database tables for RBAC (EndpointACL, Permissions, Roles) are NOT created by this skill — they are business logic. Explain this to the user.
- **`{API_PREFIX}` substitution**: When writing `auth_middleware.py` and `permission_middleware.py`, hardcode the actual API prefix string (e.g. `/api/myapp`) in `SKIP_AUTH_PATHS` — do not leave `{API_PREFIX}` as a literal placeholder in the generated code.
- **uv lock**: After `uv sync`, a `uv.lock` will be generated automatically.
- **Alembic**: If the user says they don't want Alembic yet, skip Step 5 but still create the `alembic/env.py` template.
