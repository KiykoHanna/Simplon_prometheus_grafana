FROM python:3.11-slim-bookworm

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/
ENV UV_SYSTEM_PYTHON=1
WORKDIR /app

COPY pyproject.toml uv.lock ./

# Устанавливаем pip-tools (uv)
RUN uv sync --frozen

# Копируем весь код приложения
COPY . .

# Экспорт порта
EXPOSE 8080

# Команда запуска
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]