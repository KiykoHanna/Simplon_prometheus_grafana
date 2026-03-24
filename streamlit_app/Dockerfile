FROM python:3.11-slim-bookworm

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/
ENV UV_SYSTEM_PYTHON=1
WORKDIR /app

COPY pyproject.toml uv.lock ./

# Устанавливаем pip-tools (uv)
RUN uv sync --frozen

RUN mkdir -p /logs

# Копируем весь код приложения
COPY . .

# Экспорт порта
EXPOSE 8501

# Команда запуска
CMD ["uv", "run", "streamlit", "run", "app.py", "--server.enableCORS", "false", "--server.port", "8501", "--server.address", "0.0.0.0"]